# Migración de Engram a claude-mem

Plan de retirada completa de Engram, copia de seguridad y configuración de claude-mem en este harness. Ejecutado el 2026-11-11; el resultado real está al final, en «Ejecución».

Aviso de orden: los pasos 1 y 2 se hacen con OpenCode cerrado. Ahora mismo hay tres procesos `engram mcp --tools=agent` vivos, hijos de OpenCode; mientras existan, la base sigue escribiendo.

## Estado verificado

| Elemento | Valor actual |
|---|---|
| Binario | `~/.local/bin/engram`, v3.6.2, 22 MB, estático |
| Store | `~/.engram/`, 40 MB (`engram.db` 26 MB + WAL 14 MB) |
| Procesos | 3 × `engram mcp --tools=agent` |
| Servicios | Sin systemd, sin cron, sin Docker |
| Shell | Sin alias, funciones ni variables `ENGRAM_*` |
| MCP | `engram` activo en `~/.config/opencode/opencode.jsonc` |
| Plugin | `~/.config/opencode/plugins/engram.ts`, 1303 líneas |
| Instrucción de agente | `~/.opencode/agent/openagent.md:59` |
| Espejo en repo | `global-config/opencode.jsonc`, `global-config/plugins/engram.ts`, `README.md`, `.opencode/harness-inventory.md`, `.opencode/harness-log.md` |
| Histórico | `~/.opencode/v2-migration/*` (gitignored, no se toca) |

`engram doctor` devuelve 1 error y 2 warnings (deriva de nombre de sesión manual en el proyecto `wp-oduca-theme`). No afecta a la copia, pero conviene guardar la salida como evidencia.

## Fase 0 — Preparación

1. Cierra OpenCode por completo.
2. Comprueba que no queda nada vivo:

```bash
pgrep -af engram || echo "sin procesos"
```

3. Si alguno sobrevive, mátalo por PID. No uses `pkill -f engram` a ciegas si tienes otras terminales abiertas.

## Fase 1 — Copia de seguridad

Se guardan tres cosas: el binario, el store completo y un export legible. El export sirve para inspeccionar; el store es lo que se restaura.

```bash
export BACKUP="$HOME/backups/engram-$(date +%F)"
mkdir -p "$BACKUP"

cp -a "$HOME/.engram" "$BACKUP/store"
cp "$HOME/.local/bin/engram" "$BACKUP/engram-3.6.2"

"$HOME/.local/bin/engram" export "$BACKUP/export-all.json" --all
"$HOME/.local/bin/engram" doctor > "$BACKUP/doctor.txt" 2>&1
"$HOME/.local/bin/engram" projects list > "$BACKUP/projects.txt" 2>&1
```

Verificación antes de borrar nada:

```bash
sqlite3 "$BACKUP/store/engram.db" 'PRAGMA integrity_check;'   # debe decir ok
sqlite3 "$BACKUP/store/engram.db" '.tables'                    # inventario de tablas
jq 'length' "$BACKUP/export-all.json" 2>/dev/null || wc -c "$BACKUP/export-all.json"
sha256sum "$BACKUP/store/engram.db" "$BACKUP/export-all.json" > "$BACKUP/SHA256SUMS"
du -sh "$BACKUP"
```

Criterio de éxito: `integrity_check` = `ok`, el export tiene contenido y el directorio pesa más de 26 MB. Si algo falla, se para aquí.

## Fase 2 — Desinstalación

### 2.1 Quitar el MCP

En `~/.config/opencode/opencode.jsonc`, elimina el bloque `"engram"` completo de `mcp`. Queda:

```jsonc
"mcp": {
  "codegraph": { "type": "local", "command": ["codegraph", "serve", "--mcp"], "enabled": false },
  "playwright": { "type": "local", "command": ["npx", "@playwright/mcp@latest", "--headless", "--ignore-https-errors"], "enabled": false }
}
```

### 2.2 Quitar el plugin

```bash
rm ~/.config/opencode/plugins/engram.ts
```

Se puede recuperar en cualquier momento desde el repo: `git show HEAD:global-config/plugins/engram.ts`.

### 2.3 Quitar la instrucción inyectada

En `~/.opencode/agent/openagent.md`, borra la línea 59:

> Engram is active. Save decisions, bugfixes, conventions and non-obvious discoveries as they happen. Search memory before starting work that may have prior context. Close the session with `mem_session_summary`.

claude-mem trae su propia inyección de instrucciones de memoria; no hay que sustituirla a mano.

### 2.4 Limpiar el espejo del repo

| Archivo | Acción |
|---|---|
| `global-config/plugins/engram.ts` | Borrar |
| `global-config/opencode.jsonc` | Borrar el bloque MCP `engram` |
| `global-config/AGENTS.md` | Sin cambios (no menciona Engram) |
| `README.md` | Quitar Engram de requisitos, de la descripción de `plugins/` y de la estructura |
| `.opencode/harness-inventory.md` | Actualizar las tres referencias: plugins locales, tabla de plugins y tabla de MCP |
| `.opencode/harness-log.md` | Añadir entrada fechada; no reescribir entradas antiguas |
| `.opencode/agent/openagent.md` | Borrar la misma línea 59 |

### 2.5 Borrar binario y store

```bash
rm ~/.local/bin/engram
rm -rf ~/.engram
```

No hay nada más que limpiar: no hay unidades systemd, ni cron, ni contenedores, ni caché de Go (`~/go/bin/engram` no existe).

### 2.6 Verificación

```bash
rg -i "engram" ~/.config/opencode ~/.opencode/agent ~/.agents || echo "sin referencias"
opencode mcp list
```

Resultado esperado: cero coincidencias fuera de `~/.opencode/v2-migration/` y del historial, y ningún MCP `engram` en la lista.

`~/.opencode/v2-migration/` contiene `engram-plugin.backup.ts`, `engram-plugin-patch.md` y notas de octubre. Es archivo histórico de la migración V1→V2, está gitignored y no se carga en ninguna parte. Se deja tal cual; si molesta, se mueve a `~/backups/` sin más.

## Fase 3 — Instalar claude-mem

### 3.1 Requisitos

| Requisito | Comprobación |
|---|---|
| OpenCode ≥ 1.3.4 (2.x soportado) | `opencode --version` |
| Node ≥ 20 | `node -v` |
| Python 3.8+ y `chromadb` (opcional) | `python3 -V`, `python3 -c "import chromadb"` |
| Endpoint de modelo | Paso 3.2 |

Sin Chroma funciona igual, pero la búsqueda cae a FTS5 y pierdes la parte semántica.

### 3.2 Configurar el proveedor antes de instalar

El instalador **no tiene flujo interactivo para `openai-compatible`**: si no encuentra la configuración ya escrita, aborta con "The openai-compatible provider cannot be set up interactively". Por eso se escribe primero.

Crea `~/.claude-mem/settings.json`:

```json
{
  "CLAUDE_MEM_PROVIDER": "openai-compatible",
  "CLAUDE_MEM_OPENAI_COMPAT_PRESET": "opencode-go",
  "CLAUDE_MEM_OPENAI_COMPAT_MODEL": "deepseek-v4.1-flash",
  "CLAUDE_MEM_OPENAI_COMPAT_API_KEY": "sk-TU_CLAVE"
}
```

El preset `opencode-go` ya existe en claude-mem y aporta dos cosas: la URL base `https://opencode.ai/zen/go/v1` y la cabecera `x-opencode-session`, que Go exige o devuelve 400. Su modelo por defecto es `kimi-k3`, que no está en tu catálogo; por eso se fija `deepseek-v4.1-flash`.

Para rellenar la clave sin imprimirla en el historial:

```bash
python3 - <<'PY'
import json, os, pathlib
auth = json.load(open(os.path.expanduser("~/.local/share/opencode/auth.json")))
key = auth["opencode-go"]["key"]
p = pathlib.Path(os.path.expanduser("~/.claude-mem/settings.json"))
p.parent.mkdir(parents=True, exist_ok=True)
data = json.loads(p.read_text()) if p.exists() else {}
data.update({
    "CLAUDE_MEM_PROVIDER": "openai-compatible",
    "CLAUDE_MEM_OPENAI_COMPAT_PRESET": "opencode-go",
    "CLAUDE_MEM_OPENAI_COMPAT_MODEL": "deepseek-v4.1-flash",
    "CLAUDE_MEM_OPENAI_COMPAT_API_KEY": key,
})
p.write_text(json.dumps(data, indent=2))
p.chmod(0o600)
print("settings.json escrito, clave de", len(key), "caracteres")
PY
```

Si el instalador machaca o enmascara la clave al fusionar, el plan B es `~/.claude-mem/.env`, que el worker parsea como entorno:

```bash
printf 'CLAUDE_MEM_OPENAI_COMPAT_API_KEY=%s\n' "$(python3 -c "import json,os;print(json.load(open(os.path.expanduser('~/.local/share/opencode/auth.json')))['opencode-go']['key'])")" >> ~/.claude-mem/.env
chmod 600 ~/.claude-mem/.env
```

### 3.3 Probar el endpoint

```bash
KEY=$(python3 -c "import json,os;print(json.load(open(os.path.expanduser('~/.local/share/opencode/auth.json')))['opencode-go']['key'])")
curl -s https://opencode.ai/zen/go/v1/chat/completions \
  -H "Authorization: Bearer $KEY" \
  -H "x-opencode-session: claude-mem-setup" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"ping"}],"max_tokens":5}'
```

Debe devolver `choices`. Si devuelve 400, prueba a quitar la cabecera para confirmar que es ella; si devuelve 404, cambia la base a `https://opencode.ai/inference/go/openai/v1` y repite. No sigas hasta ver un completion.

### 3.4 Instalar

```bash
npx claude-mem install --ide opencode --provider openai-compatible --runtime worker
```

Qué hace: copia el plugin de integración a `~/.config/opencode/plugins/`, registra el servidor MCP, arranca el worker y puede añadir un bloque en `AGENTS.md`. Con `--provider openai-compatible` no pide cuenta ni tarjeta; si aun así abre el navegador, ciérralo y continúa.

Después, reinicia OpenCode.

### 3.5 Apagar telemetría

```bash
npx claude-mem telemetry disable
```

Viene activada por defecto.

### 3.6 Verificar

```bash
npx claude-mem status
```

Comprueba: worker activo, proveedor `openai-compatible`, modelo `deepseek-v4.1-flash`, y que el visor responde en la URL que imprima. Abre el visor y confirma que existe la base `~/.claude-mem/claude-mem.db`.

## Fase 4 — Convivir con DCP y Ponytail

- Un solo sistema de memoria. Engram ya no está; no instales otro a la vez.
- DCP sigue con `compress.permission: allow`. claude-mem invalida su caché de contexto al compactar, así que no se duplica el contexto tras una compresión.
- Ponytail no interactúa: solo reinyecta su propia instrucción de comportamiento.
- Si claude-mem añade un bloque a `AGENTS.md`, revísalo: no debe repetir reglas que ya están en el archivo.

## Fase 5 — Validación

| Señal | Cómo se comprueba | Esperado |
|---|---|---|
| Captura automática | Usar una herramienta y abrir el visor | Aparece una observación sin pedirla |
| Inyección al arrancar | Cerrar y abrir sesión en el mismo proyecto | Índice de memoria al inicio, sin error |
| Recuerdo entre sesiones | Preguntar por algo de la sesión anterior | Devuelve la observación correcta |
| Búsqueda por paráfrasis | Buscar con palabras distintas a las usadas | Encuentra igualmente |
| Salud del worker | `npx claude-mem status` | Sin errores 400/401 repetidos |
| Coste | Consumo del plan Go | Del orden de céntimos por sesión |

Métrica de decisión: en una semana, contar cuántas veces recuperó algo que no habrías recordado. Menos de tres, se vuelve a Engram.

## Fase 6 — Rollback

Con la copia de la fase 1:

```bash
cp ~/backups/engram-AAAA-MM-DD/engram-3.6.2 ~/.local/bin/engram
chmod +x ~/.local/bin/engram
cp -a ~/backups/engram-AAAA-MM-DD/store ~/.engram

# Config y plugin desde el repo
git -C ~/dev/harness-opencode show 'HEAD^:global-config/plugins/engram.ts' > ~/.config/opencode/plugins/engram.ts
# y restaurar el bloque mcp "engram" en opencode.jsonc
```

Desinstalar claude-mem antes, para no tener dos sistemas inyectando:

```bash
npx claude-mem uninstall --ide opencode
```

Conserva `~/backups/engram-*` al menos 30 días.

## Riesgos

1. El observer escribe con `deepseek-v4.1-flash`. La calidad de sus resúmenes no está medida; si son flojos, la memoria será floja aunque todo funcione.
2. El preset `opencode-go` apunta a `https://opencode.ai/zen/go/v1`, distinto de la URL de models.dev (`/inference/go/openai/v1`). El paso 3.3 existe para detectarlo antes de instalar.
3. El tráfico del observer consume la misma cuota de Go que tu agente.
4. Sin Python/Chroma pierdes búsqueda semántica sin aviso claro.
5. La clave queda en claro en `settings.json` o `.env`. Ambos con permisos 600.
6. `README.md` e `harness-instructions.md` dicen `~/harness-opencode/`; la ruta real es `~/dev/harness-opencode/`. Corregirlo al documentar el repo.

## Orden de ejecución

1. Cerrar OpenCode y comprobar procesos.
2. Copiar binario, store, export, doctor y proyectos.
3. Verificar integridad y tamaño.
4. Quitar MCP, plugin e instrucción del agente.
5. Limpiar el espejo del repo.
6. Borrar binario y `~/.engram`.
7. Verificar que no quedan referencias.
8. Escribir `settings.json` y probar el endpoint con curl.
9. Instalar claude-mem con `--ide opencode`.
10. Apagar telemetría y comprobar estado.
11. Reiniciar OpenCode y validar la primera observación.

## Ejecución

Fecha real: 2026-11-11.

| Paso | Resultado |
|---|---|
| Backup | `~/backups/engram-2026-11-11/`, 53 MB: store 26 MB, export 5,9 MB (811 observaciones, 503 sesiones, 873 relaciones, 5.448 prompts), binario, doctor y SHA256 |
| Store | Borrado tras comprobar que no quedaban procesos `engram mcp` |
| claude-mem | 15.17.0, worker en `127.0.0.1:37700`, telemetría desactivada |

Desviaciones respecto al plan:

1. No hay `sqlite3` en el sistema. El snapshot consistente se hizo con la API `sqlite3.backup()` de Python.
2. `~/.local/share/opencode/auth.json` guardaba una clave de junio ya caducada. La viva está en `opencode.db`, tabla `credential`, con `integration_id='opencode-go'` y `active=1`, prefijo `oc_sk_`. Cualquier herramienta que lea `auth.json` falla con `api_key_expired`.
3. `claude-mem install --provider openai-compatible` se rechaza: el flag solo admite `claude`, `codex`, `gemini`, `openrouter` y `host`. Con la configuración ya escrita en `settings.json`, instalar sin `--provider` la detecta y no pide cuenta.
4. El instalador crea un `opencode.json` nuevo en vez de tocar el `opencode.jsonc`. El MCP se movió al `.jsonc` y el duplicado se descartó (copia en el backup).
5. Chroma no se instala globalmente: el worker lanza `uvx chroma-mcp` con las dependencias fijadas.
6. En una instalación no interactiva el worker no arranca solo: `npx claude-mem start`.

Validación inicial: tres observaciones escritas durante la propia sesión de instalación, `status` correcto, peticiones aceptadas por el preset `opencode-go` y unas 1.700 tokens de salida para esas tres observaciones.

Pendiente: reiniciar OpenCode para que la inyección de contexto empiece en la siguiente sesión del proyecto.
