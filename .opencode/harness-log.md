### 2026-12-11: Colores de agente y atajos confirmados

**Acción**: `OpenAgent` #B18CFF (lila) y `OpenCoder` #E06C75 (rojo) en el frontmatter de cada agente; `build` #61AFEF (azul) y `plan` #98C379 (verde) en `opencode.jsonc` bajo `agents`. Espejo sincronizado.

**Por qué**: el usuario pidió tonos que encajen con el theme `cursor` en modo oscuro y colores también para los dos agentes por defecto.

**Descubrimientos**: `GET /api/agent` expone el `color` resuelto de cada agente (`null` cuando no hay), así que sirve para verificar sin abrir el TUI. En V2 los atajos son `agent.cycle` = `shift+tab`, `agent.cycle.reverse` sin asignar y `agent.list` = `<leader>a`, con `leader` = `ctrl+x`. No hay colores asignados por orden: o los pones tú o quedan sin definir.

**Archivos**: `~/.opencode/agent/{openagent,opencoder}.md`, `~/.config/opencode/opencode.jsonc`, `global-config/opencode.jsonc`, `.opencode/agent/{openagent,opencoder}.md`.

**Validado**: `/api/agent` devuelve `#B18CFF`, `#E06C75`, `#61AFEF` y `#98C379`; el JSONC parsea.

**Pendiente**: comprobar en el TUI que el theme `cursor` pinta el color del frontmatter.

---

### 2026-12-11: `default_agent` con el ID real del agente

**Acción**: `default_agent` pasa de `openagent` a `OpenAgent` en `~/.config/opencode/opencode.jsonc` y en el espejo. Corregidos el campo y la tabla de agentes en `harness-inventory.md`.

**Por qué**: el usuario veía `Build` como agente por defecto. El ID lo fija el `name` del frontmatter (`OpenAgent`), no el nombre del archivo, y distingue mayúsculas: `openagent` no resuelve y OpenCode cae al built-in `build`.

**Descubrimientos**: `GET /api/agent?location[directory]=<dir>` devuelve los IDs reales que carga el servidor: `Build`, `Plan`, `General`, `Explore`, `OpenAgent`, `OpenCoder` y los 9 subagentes. Los IDs son planos: el `core/openagent` que figura en una entrada anterior de este log tampoco existe.

**Archivos**: `~/.config/opencode/opencode.jsonc`, `global-config/opencode.jsonc`, `~/.opencode/harness-inventory.md`, `~/harness-opencode/.opencode/harness-inventory.md`, `README.md`.

**Validado**: `GET /api/agent` lista `OpenAgent` como `primary`; el JSONC parsea; `diff -q` limpio entre vivo y espejo.

**Pendiente**: abrir sesión nueva y confirmar que arranca en OpenAgent.

---

### 2026-11-11: Chrome DevTools MCP retirado tras medirlo contra Playwright

**Acción**: se elimina el bloque `chrome-devtools` de `~/.config/opencode/opencode.jsonc` y el lanzador `bin/cdp-mcp.sh`. `playwright` queda activado con `--browser chromium` y el navegador `chrome-for-testing` 1254 instalado.

**Por qué**: el usuario pidió una prueba decisiva de si Playwright sirve para auditorías de rendimiento, SEO y accesibilidad, en local y online. Si no tenía nada que envidiar a DevTools, el MCP de DevTools se retiraba.

**Descubrimientos**: Lighthouse 13.6 con `CHROME_PATH` apuntando al Chromium de Playwright audita las cuatro categorías, incluidas rendimiento y Core Web Vitals, contra URL online y contra `https://ingeos.ddev.site` (certificado autofirmado, necesita `--ignore-certificate-errors`). El `lighthouse_audit` del MCP de DevTools excluye rendimiento por diseño, así que el CLI es estrictamente más completo. Playwright MCP 0.0.85 por defecto busca el canal `chrome` en `/opt/google/chrome/chrome` y falla en WSL; `--browser chromium` usa `chrome-for-testing` y funciona. `npx @playwright/mcp install-browser` avisa de requisitos de host pero deja el binario instalado. `ingeos.com` es un dominio en venta («this domain is for sale»): una auditoría previa contra esa URL medía una página de parking, no el sitio real. Dominio real de referencia: `pymatek.com`.

**Archivos**: `opencode.jsonc`, `global-config/opencode.jsonc`, `BROWSER-MCPS.md`, `bin/cdp-mcp.sh` (eliminados el script y su espejo).

**Validado**: config parseada (`mcp: claude-mem, codegraph, playwright`); `browser_navigate` y `browser_evaluate` contra `https://ingeos.ddev.site` devuelven título y `htmlLang`; Lighthouse online `pymatek.com` → rendimiento 53, accesibilidad 88, SEO 100, LCP 31,9 s; local `ingeos.ddev.site` → 98 / 97 / 50 / 96.

**Pendiente**: el proyecto ddev `ingeos` está arrancado y su base de datos está vacía (pantalla de instalación de WordPress), así que la auditoría local no mide el tema real.

---

### 2026-11-11: Chrome DevTools MCP operativo contra el Chrome de Windows

**Acción**: `chrome-devtools` sigue desactivado por defecto, pero deja de arrancarlo `npx` directamente: lo lanza `~/.config/opencode/bin/cdp-mcp.sh`. El script comprueba `http://127.0.0.1:9223/json/version`; si no responde, abre `chrome.exe` de Windows con `--remote-debugging-port=9223 --user-data-dir="C:\temp\chrome-debug"`, espera hasta 30 s y entonces ejecuta `chrome-devtools-mcp --browser-url`. Activar el MCP ya no exige abrir Chrome ni recordar banderas, solo poner `enabled: true`. `playwright` sigue desactivado, con el pin obsoleto `--executable-path` retirado y `-y` añadido al `npx`.

**Por qué**: Playwright usa el Chromium de Linux, con métricas de texto distintas de las de Windows; para juzgar maquetación hacen falta los píxeles reales. Además Playwright no puede leer la cascada CSS ni los datos de red, que es justo el diagnóstico que falta al maquetar Odoo. El lanzamiento manual por comando era la fricción que hacía el MCP inútil en la práctica: el script la elimina.

**Descubrimientos**: el interruptor de `chrome://inspect` no sirve desde WSL. Su servidor responde 404 a `/json/version`, por lo que `--browser-url` nunca descubre el navegador; la URL WebSocket sí está en `DevToolsActivePort` y un cliente CDP directo funciona (`Browser.getVersion` devuelve `Chrome/157.0.8103.39`), pero `chrome-devtools-mcp` 1.13.0 con `--userDataDir` apuntando al perfil de Windows se conecta y cae con `Target closed` a los pocos segundos. Chrome 157 acepta el upgrade sin `Origin` y lo rechaza con 403 si se envía. Chrome 136+ exige un `--user-data-dir` distinto del de por defecto para abrir el puerto de depuración. El perfil `C:\temp\chrome-debug` persiste, así que un login en Odoo se conserva entre sesiones.

**Archivos**: `~/.config/opencode/bin/cdp-mcp.sh` (nuevo), `~/.config/opencode/opencode.jsonc`, `global-config/bin/cdp-mcp.sh`, `global-config/opencode.jsonc`, `BROWSER-MCPS.md` (nuevo), `README.md`, `.opencode/harness-inventory.md`.

**Validado**: `curl http://127.0.0.1:9223/json/version` devuelve `Chrome/157.0.8103.39`; el MCP conectado por el script responde `list_pages` con las pestañas abiertas; JSON de la config parseado; `diff -q` limpio entre el fichero vivo y el espejo.

**Pendiente**: probar el flujo de scraping con sesión de Odoo iniciada en el perfil de depuración.

---

### 2026-11-11: Engram fuera, claude-mem dentro

**Acción**: Copia completa de Engram (`~/backups/engram-2026-11-11/`: binario, snapshot consistente del store, export con 811 observaciones y 5.448 prompts, doctor y sumas SHA256), retirada del MCP y del plugin `engram.ts`, borrado de la instrucción de memoria en `agent/openagent.md` y eliminación de binario y `~/.engram`. Instalado claude-mem 15.17.0 con proveedor `openai-compatible` contra OpenCode Go (modelo `deepseek-v4.1-flash`), worker en `127.0.0.1:37700` y telemetría desactivada.

**Por qué**: Engram solo recuerda lo que el agente decide guardar y busca por palabra exacta. claude-mem captura cada herramienta, resume con un observer y expone tres herramientas con revelación progresiva, que es el menor coste de contexto de los tres sistemas comparados. El detalle del análisis queda en `MIGRACION-engram-claude-mem.md`.

**Descubrimientos**: `~/.local/share/opencode/auth.json` guardaba una clave de junio ya caducada; la viva está en `opencode.db`, tabla `credential`, con `integration_id='opencode-go'` y `active=1`. `claude-mem install` no acepta `--provider openai-compatible` por flag: hay que dejar la configuración escrita en `~/.claude-mem/settings.json` y ejecutar sin `--provider`. El instalador crea un `opencode.json` paralelo al `opencode.jsonc`; se unificó todo en el `.jsonc`.

**Archivos**: `~/.config/opencode/{opencode.jsonc,plugins/claude-mem.js}`, `~/.config/opencode/plugins/engram.ts` (borrado), `~/.opencode/agent/openagent.md`, `global-config/opencode.jsonc`, `global-config/plugins/engram.ts` (borrado), `README.md`, `.opencode/harness-inventory.md`, `~/.local/bin/engram` (borrado), `~/.engram` (borrado), `~/.claude-mem/`.

**Validado**: `integrity_check` del backup = ok; tres observaciones escritas en la primera sesión con Chroma conectado vía `uvx`; `claude-mem status` con worker activo y última interacción correcta; `rg -i engram` sin coincidencias en config ni agentes.

---


**Acción**: Instalado el pack oficial de `odoo/odoo` (rama `20.0`, carpeta `skills/`, commit `3a00e0b2160c3572853fa3f8b289ce7f1d7bb159`) como una sola skill `odoo-20`: `SKILL.md` propio como índice y el pack intacto bajo `references/` (`odoo-guidelines`, `odoo-web-guidelines`, `odoo-review`, `odoo-security`, `odoo-git`). 25 archivos, 160 KB, en `~/.agents/skills/` y en el espejo `~/harness-opencode/global-skills/`. El inventario pasa de 28 a 29 skills visibles y de 13 a 14 globales.

**Por qué**: son las reglas de casa del vendor (estructura de addon, ORM, vistas, ACL, seguridad, review y commits), no un catálogo de API, así que valen para 16, 17, 18, 19 y 20. Se instalaron primero como cinco skills sueltas y se unificaron el mismo día: OpenCode no activa skills por proyecto ni por versión (solo ofrece nombre y descripción, y el agente elige), así que cinco `odoo-*` parecidas invitaban a cargar la equivocada o dos. El contenido original no se tocó: al quedar al mismo nivel relativo, los enlaces `../odoo-guidelines/...` siguen resolviendo.

**Archivos**: `~/.agents/skills/odoo-20/`, `~/harness-opencode/global-skills/odoo-20/`, `~/.opencode/harness-inventory.md`, `~/.opencode/harness-log.md`, `~/harness-opencode/README.md`.

**Validado**: 0 enlaces relativos rotos entre los 25 `.md`; `diff -qr` limpio contra el espejo; OpenCode registra `odoo-20` y deja de listar las cinco sueltas sin reiniciar sesión.

**Pendiente**: actualización manual, no la cubre `skills-lock.json`. Las carpetas sueltas retiradas quedan en `/tmp/opencode/removed-skills-20261105/`, que es temporal.

---

### 2026-10-26: Skills globales de Odoo 17 y 16

**Acción**: Instaladas las skills `odoo-17` y `odoo-16` desde `unclecatvn/agent-skills` en `~/.agents/skills/` y copiadas al espejo `~/harness-opencode/global-skills/`. Cada una incluye `SKILL.md`, 18 guías y `api-highlights.md` (22 archivos). El inventario pasa de 26 a 28 skills visibles y de 11 a 13 globales.

**Por qué**: la skill `odoo-19` aplica reglas de 18/19 (`<list>`, `aggregator=`, `models.Index`, `models.Constraint`) que no existen o fallan en Odoo 17. El proyecto `mixer-v17` usa Odoo 17 y necesita la referencia correcta. La `odoo-16` queda disponible para proyectos antiguos.

**Archivos**: `~/.agents/skills/odoo-17/`, `~/.agents/skills/odoo-16/`, `~/harness-opencode/global-skills/odoo-17/`, `~/harness-opencode/global-skills/odoo-16/`, `~/.opencode/harness-inventory.md`, `~/.opencode/harness-log.md`, `~/harness-opencode/README.md`.

**Validado**: `diff -qr` contra el repositorio de origen sin diferencias; OpenCode detecta `odoo-17` y `odoo-16`; 22 archivos por skill, 552 KB y 540 KB.

---

### 2026-10-20 (tercera iteración): comandos fuera, reglas de commit y codegraph

**Acción**:
- Eliminado `~/.opencode/command/` completo (`commit.md`, `test.md`). No queda ningún slash command: duplicaban la skill `git-commit` y un pipeline pnpm que no aplica a Odoo, Laravel ni WordPress.
- `git-commit` reescrito (37 líneas): solo se ejecuta si el usuario lo pide en ese mensaje, mensaje `<type>(<scope>): <summary>` en inglés, imperativo, una línea (segunda solo si el porqué no se ve en el diff), sin emoji ni footers.
- `AGENTS.md` (3.993 chars): nueva sección `# Git` con la regla de no commitear ni pushear sin petición explícita, y línea de codegraph condicional dentro de `# Code`.
- `opencode.jsonc`: clave `plugin` → `plugins` (la primera está marcada `deprecated` en el schema de V2).
- Codegraph: eliminado el bloque `MANDATORY` de `coder-agent.md` y de `task-manager.md`. Ahora solo se usa si el proyecto tiene `.codegraph/` y el MCP está activo. El MCP sigue desactivado globalmente.
- Cache: borrado `~/.cache/opencode/packages/opencode-subagent-statusline@latest` (135 MB). Solo lo referenciaba `tui.json.v1-disabled`, que V2 no carga.

**Por qué**: los comandos no se invocaron nunca en 498 sesiones y contradecían al agente. Codegraph estaba exigido como obligatorio con el MCP apagado, así que la instrucción no se podía cumplir; solo 1 de 20 proyectos tiene índice (`glitch-app`, 6 MB).

**Validado**: `opencode reload` OK; `opencode mcp list` (engram connected, codegraph/playwright disabled); con `plugins` siguen cargando superpowers, ponytail y dcp.

---

### 2026-10-20: Poda del harness — agentes, skills, contexto y disco

**Acción**:
- **Agentes**: `openagent.md` reescrito de 30,5 KB a 2,5 KB. Conserva el flujo analizar → plan (con confirmación explícita) → ejecutar → validar → resumen, la delegación, la regla de parar en fallo y los denies de seguridad. Elimina: ContextScout obligatorio, aprobación por `bash "*": "ask"`, tiers de prioridad, carga de contexto OAC, protocolo de session bundles y tablas de rutas duplicadas.
- **opencoder.md**: 30,5 KB → 24,2 KB. Elimina ContextScout, BatchExecutor, `critical_context_requirement` y la plantilla de spec externa. Conserva spec-driven development, stages 1-7, approval gates, `.tmp/sessions` y TaskManager.
- **Subagentes**: eliminados `core/contextscout.md` y `system-builder/context-organizer.md`; limpiadas todas las referencias a ContextScout y a `.opencode/context/` en los 9 restantes. `task-manager.md` usa ahora `AGENTS.md` como contexto.
- **Skills**: 42 → 26. Fuera `accessibility`, `best-practices`, `core-web-vitals`, `performance`, `seo`, `find-skills`. Del plugin superpowers se borraron 8 carpetas (`diagnosing-superpowers`, `receiving-code-review`, `verification-before-completion`, `using-git-worktrees`, `requesting-code-review`, `finishing-a-development-branch`, `writing-skills`, `test-driven-development`); `using-superpowers` y las 7 útiles se mantienen.
- **AGENTS.md**: la carga de `pols-slop` deja de ser obligatoria; queda una línea que remite a `pols-slop`/`design-taste-frontend`/`impeccable`/`extract-design-system`.
- **Contexto**: eliminado `~/.opencode/context/` completo (171 `.md`, 1,3 MB) y los comandos que lo gestionaban (`add-context`, `context`, `check-context-deps`, `clean`, `optimize`, `analyze-patterns`, `validate-repo`, `command/openagents`).
- **Metadata**: `config/agent-metadata.json` pasa de 28 entradas (15 fantasma) a las 10 reales.
- **Disco**: borrados `v2-migration/backup-20261014-130609` (2,8 GB), `rollback-v1` (112 MB) y `backup-2026-10-14`; borradas las tablas V1 de `opencode.db` (448 sesiones duplicadas en V2, 494 MB) + `VACUUM`: 1,33 GB → 615 MB. Eliminados `bin/opencode2`, `~/.opencode/plugins/` y `~/.config/opencode/skills/` (vacíos).

**Por qué**: el prompt fijo por petición era de ~16k tokens, de los que la mitad correspondían a maquinaria sin uso medido (TaskManager 0 invocaciones, ContextScout con 50% de respuestas vacías, 22 skills sin una sola carga). El repo del harness llevaba meses sin reflejar el estado real.

**Archivos**: `~/.opencode/agent/**`, `~/.opencode/{harness-inventory,harness-log,harness-instructions}.md`, `~/.opencode/command/`, `~/.config/opencode/AGENTS.md`, `~/.agents/skills/`, plugin superpowers (caché), `~/.local/share/opencode/opencode.db`.

**Recuperación**: todo el estado previo está en el tag `pre-cleanup-2026-10-20` del repo (`git show pre-cleanup-2026-10-20:ruta`). Las carpetas del plugin superpowers se restauran con `git -C <plugin> checkout -- skills/` o reinstalando el plugin.

**Referencia conservada**: `~/.opencode/standards/code-quality.md` (no se carga automáticamente; pendiente de reescribir sin el dogma JS funcional).

**Validado**: recuento de skills y agentes, arranque de OpenCode, sync del repo.

**Pendiente**: definir un contexto global de código (best practices, comentarios sin ruido, separación de dependencias) en `AGENTS.md` o en un documento corto de referencia.

---

### 2026-10-13: DCP — activar compresión automática en V2

**Acción**: `~/.config/opencode/dcp.jsonc` pasa de solo schema a definir `"compress": { "permission": "allow" }`.

**Por qué**: En OpenCode V2 la compresión automática de DCP se bloqueaba en silencio: con la clave `compress.permission` sin definir y `ask` no soportado en V2, no había poda automática de contexto (sensación de 26% de contexto frente al ~10% habitual en V1). DCP 3.2.0 ya es la release con soporte V2 y no hay versión estable más nueva.

**Archivos**: `~/.config/opencode/dcp.jsonc`, `~/harness-opencode/global-config/dcp.jsonc`.

**Validado**: herramienta `compress` operativa; pendiente de confirmar la poda automática en una sesión larga.

---

### 2026-10-13: Migración a OpenCode V2 (2.0.28)

**Acción**: Migrada la instalación de OpenCode de V1 (1.18.35) a V2 (2.0.28) y actualizado el espejo del harness con la configuración viva:
- `global-config/opencode.jsonc` → versión V2: `default_agent: "core/openagent"`, MCP `engram` activo y `codegraph`/`playwright` bajo demanda, `ponytail` vía npm (`@dietrichgebert/ponytail` en vez de ruta local) y `superpowers` fijado a `#v7.0.0`.
- `global-config/cli.json` (nuevo) sustituye a `tui.json` (eliminado); sin `opencode-subagent-statusline`.
- `global-config/plugins/`: `engram.ts` (adaptador V1/V2 de upstream + parche fail-open local), `rtk.ts` (port dual V1/V2) y `oac-shim/` (nuevo puente OAC con `task`/`todowrite`/`todoread`).
- Binario `engram` actualizado a v3.4.0 (perfil de agente: 19 herramientas).

**Por qué**: El ecosistema ya soporta V2 de forma nativa (superpowers ≥ v6.4.1, ponytail v5.2.0 dual, engram con adaptador fusionado) y el proyecto recomienda migrar. En V2 los agentes OAC se descubren con ID = ruta relativa y V2 traduce automáticamente el frontmatter V1 `permission:`; el despacho por nombre corto lo cubre `oac-shim`.

**Archivos**:
- `~/harness-opencode/global-config/{opencode.jsonc,cli.json,plugins/*}`
- `~/.config/opencode/*` (config viva)
- `~/.opencode/harness-inventory.md` + espejo
- `~/.opencode/harness-log.md` + espejo
- `~/.opencode/v2-migration/{README.md,engram-plugin-patch.md,rollback-v1/}` (registro de migración)

**Validado**: `opencode --version` = 2.0.28; `opencode plugin list` = 6 plugins cargados; `opencode mcp list` = engram conectado; escrituras de memoria engram verificadas (`mem_save`, `mem_save_prompt`, `mem_capture_passive`). El estado previo (V1) queda preservado en la rama `v1` del repositorio.

---

### 2026-10-13: Auditoría de deriva + migración de odoo-task y schema-markup

**Acción**: Auditoría completa de los tres árboles vivos (`~/.opencode`, `~/.config/opencode`, `~/.agents/skills`) contra sus espejos en `harness-opencode`. Deriva detectada y corregida: (1) migrado el skill `odoo-task` a `global-skills/` (faltaba por completo); (2) migrada la estructura anidada de `schema-markup` (`global-skills/.agents/skills/schema-markup/` + symlink `global-skills/.claude/skills/schema-markup`); (3) documentado `v2-migration/` en el inventario; (4) corregido el README (conteo de skills, ruta anidada de schema-markup, skills de superpowers mal listadas, comando `cp` del Paso 3).

**Por qué**: El repo `harness-opencode` debe reflejar la configuración viva. Faltaban una skill propia (`odoo-task`) y la instalación anidada de `schema-markup`; el README y el conteo de skills estaban desactualizados.

**Archivos**:
- `~/harness-opencode/global-skills/odoo-task/` (nuevo)
- `~/harness-opencode/global-skills/.agents/skills/schema-markup/` (nuevo)
- `~/harness-opencode/global-skills/.claude/skills/schema-markup` (symlink nuevo)
- `~/.opencode/harness-inventory.md` + espejo (fila odoo-task, nota `v2-migration/`, skills 25→26)
- `~/harness-opencode/README.md` (conteo, estructura, Paso 3)
- `~/.opencode/harness-log.md` + espejo

**Validado**: `diff -rq` vivo↔repo limpio; `grep odoo-task` presente en repo; symlink preservado.

---

### 2026-10-13: Eliminado skill ponytail-debt (obsoleto)

**Acción**: Eliminado el skill/command `ponytail-debt` (ledger de marcadores `ponytail:` en código) de todo el harness ponytail. Tras la nueva disciplina de comentarios — que prohíbe los marcadores `ponytail:` en el código — el feature quedaba sin fuente de datos.

**Por qué**: El marcador `ponytail:` ya no se escribe, así que el skill de deuda no tenía nada que recolectar. Los shortcuts diferidos ahora se declaran en la respuesta, no en el archivo.

**Archivos**:
- `~/.config/opencode/ponytail/skills/ponytail-debt/SKILL.md` (eliminado)
- `~/.config/opencode/ponytail/.openclaw/skills/ponytail-debt/` (eliminado)
- `~/.config/opencode/ponytail/.opencode/command/ponytail-debt.md` (eliminado)
- `~/.config/opencode/ponytail/commands/ponytail-debt.toml` (eliminado)
- ~19 archivos con referencias purgadas (skills `help`/`gain`, `.openclaw` regenerado via `scripts/build-openclaw-skills.js`, `plugin.yaml`, `__init__.py`, `pi-extension/index.js`, tests, `README.*`, `docs/agent-portability.md`, `after-install.md`)
- `~/harness-opencode/global-config/ponytail/` (espejo sincronizado)
- `~/.opencode/harness-inventory.md` + `~/harness-opencode/.opencode/harness-inventory.md` (quitada fila del skill; 6→5 skills)

**Validado**: `grep -r "ponytail-debt\|debt ledger"` → 0 coincidencias. `pi-extension` → 23/23 tests OK. Raíz `node --test tests/*.test.js` → 78/79 (único fallo `csv` pre-existente, por pandas no instalado; ajeno al cambio).

---

### 2026-10-13: Disciplina de comentarios anti-slop + depuración de MCPs

**Acción**: (1) Añadida sección `# Comments` en `AGENTS.md` global: el código se explica solo, cero comentarios por defecto; solo marcadores estructurales de una línea o un *porqué* no obvio. (2) Reglas del plugin ponytail reformuladas en consecuencia: los marcadores `ponytail:` en código se sustituyen por la mención del techo + ruta de mejora en la respuesta. (3) MCPs: eliminado `open-design` (y `od-mcp-wrapper.sh`), `codegraph` → `enabled: false`, `playwright` headless con `--ignore-https-errors` + `--executable-path`.

**Por qué**: Eliminar el ruido de comentarios generados por IA. La disciplina de comentarios es una regla siempre-activa, así que vive en `AGENTS.md` (instrucción global) y no en un skill por palabra clave; además, el plugin ponytail la propaga al system prompt en cada turno vía `experimental.chat.system.transform`.

**Archivos**:
- `~/.config/opencode/AGENTS.md` (sección `# Comments`)
- `~/.config/opencode/opencode.jsonc` (MCPs: fuera open-design, codegraph off, playwright flags)
- `~/.config/opencode/ponytail/` (`skills/ponytail/SKILL.md`, `hooks/ponytail-instructions.js`, `.opencode/command/ponytail.md`, `AGENTS.md` + 7 copias de plataforma, `pi-extension/test/helpers.test.js`)
- `~/harness-opencode/global-config/` (`AGENTS.md`, `opencode.jsonc`, `ponytail/`; borrado `od-mcp-wrapper.sh`)
- `~/.opencode/harness-inventory.md` + `~/harness-opencode/.opencode/harness-inventory.md` (bloque de config + subsección de instrucciones globales + conteo MCP 4→3)

---

### 2026-09-09: Eliminado model pin deepseek-v4-flash de 11 subagentes

**Acción**: Eliminada línea `model: opencode-go/deepseek-v4-flash` de 11 subagentes para que hereden el modelo por defecto del runtime (sin pin). Validado: `grep -r "deepseek\|model:" ~/.opencode/agent` sin resultados (solo historial en `harness-log.md` + `node_modules`).

**Por qué**: Evitar pin a modelo específico; simplifica mantenimiento y permite cambiar default en un solo lugar. Subagentes sin override usan el default de OpenCode.

**Archivos**:
- `.opencode/agent/subagents/core/contextscout.md`
- `.opencode/agent/subagents/core/externalscout.md`
- `.opencode/agent/subagents/core/documentation.md`
- `.opencode/agent/subagents/core/task-manager.md`
- `.opencode/agent/subagents/system-builder/context-organizer.md`
- `.opencode/agent/subagents/code/build-agent.md`
- `.opencode/agent/subagents/code/coder-agent.md`
- `.opencode/agent/subagents/code/test-engineer.md`
- `.opencode/agent/subagents/code/reviewer.md`
- `.opencode/agent/subagents/development/frontend-specialist.md`
- `.opencode/agent/subagents/development/devops-specialist.md`
- `.opencode/harness-log.md` (esta entrada)
- `~/harness-opencode/.opencode/agent/subagents/*` + `~/harness-opencode/.opencode/harness-log.md` (copia sincronizada al repo)

---

### 2026-09-04: Instalado Playwright MCP + open-design y playwright como disabled por defecto

**Acción**: Instalado `playwright MCP` (https://github.com/microsoft/playwright-mcp — 36.8k ⭐) para OpenCode. Configurado en `~/.config/opencode/opencode.jsonc` como MCP local headless.

**Por qué headless**: Necesario para que el agente pueda testear webs en el futuro sin necesidad de display (servidor/headless). Usa accessibility tree, no screenshots — ligero y LLM-friendly.

**Por qué disabled por defecto**: Tanto `open-design` como `playwright` se configuran con `enabled: false`. Evitan carga de schemas/tools y arranque de browser en cada sesión si no se necesitan. Se activan bajo demanda (`enabled: true` o habilitación temporal por sesión). Respuesta a petición del usuario.

**Config final**:

```jsonc
"open-design": { "command": ["/home/dracudev/.local/bin/od-mcp-wrapper.sh"], "enabled": false, "type": "local" },
"playwright": { "command": ["npx", "@playwright/mcp@latest", "--headless"], "enabled": false, "type": "local" }
```

- `playwright` usa `npx @playwright/mcp@latest --headless` (chromium por defecto, flags adicionales disponibles: `--browser`, `--isolated`, `--caps=vision,pdf`, `--viewport-size`, etc.)
- `open-design` ya existía pero estaba `enabled: true` — ahora `false` por defecto
- `engram` y `codegraph` permanecen `enabled: true` (core del harness)

**Activación bajo demanda**:

```bash
# habilitar temporalmente (sesión)
# editar opencode.jsonc: enabled true → restart opencode

# o verificar disponibilidad
npx @playwright/mcp@latest --help
npx playwright install chromium  # si faltan browsers
```

**Archivos**:
- `~/.config/opencode/opencode.jsonc` (añadido playwright, open-design → false)
- `~/.opencode/harness-inventory.md` (secciones 1, 6, 10, 11 — actualizado a 4 MCPs, 2 bajo demanda)
- `~/harness-opencode/global-config/opencode.jsonc` (sincronizado)
- `~/harness-opencode/.opencode/harness-inventory.md` (sincronizado)
- `~/harness-opencode/.opencode/harness-log.md` (esta entrada)

---

### 2026-07-25: Añadido pols-slop como capa preventiva de diseño

**Acción**: Instalado `pols-slop` (https://pols.dev/slop.md) como skill auto-cargado. Añadida regla en `AGENTS.md` para cargarlo automáticamente en cualquier tarea de frontend.

**Por qué**: A diferencia de impeccable (que requiere invocación manual), pols-slop previene slop antes de que se genere. ~100 patrones documentados: fonts, colores, layouts, composición, sombras, animaciones. Más exhaustivo que los 58 detectores de impeccable en reglas preventivas.

**Stack de diseño final**: 3 capas complementarias:
1. `pols-slop` (🔁 auto) — prevención: nunca generes slop
2. `impeccable` (📋 bajo demanda) — construcción: shape, polish, critique, live
3. `design-taste-frontend` (📋 manual) — arquitectura: dials, GSAP skeletons, RSC

**Archivos**:
- `~/.agents/skills/pols-slop/SKILL.md` (87 KB, 1599 líneas)
- `~/.config/opencode/AGENTS.md` (actualizado: regla auto-load + regla ortografía español)
- `~/.opencode/harness-inventory.md` (actualizado)
- `~/harness-opencode/global-config/AGENTS.md` (nuevo en repo)

---

### 2026-07-24: Reemplazado frontend-design por impeccable

**Acción**: Eliminado `frontend-design` (42 líneas, Anthropic skill) y reemplazado por `impeccable` 3.3.1 (skill + CLI). Instalado via `npx impeccable install --providers=opencode --scope=global` y `npm i -g impeccable`.

**Por qué**: 
- `frontend-design` era una directriz simple de 42 líneas ("se creativo, evita Inter"). Impeccable es su evolución directa: 23 comandos, modos (Persuade/Operate/Read/Experience), contexto persistente (PRODUCT.md + DESIGN.md).
- El CLI detector (`npx impeccable detect`) aporta 58 reglas deterministas que detectan AI-slop en HTML/CSS SIN consumir tokens de LLM. Ninguna skill existente tenia esta capacidad.
- `design-taste-frontend` se mantiene: no se solapan. design-taste-frontend = reglas duras + arquitectura + GSAP skeletons. impeccable = proceso + detección.

**Skills de diseño post-cambio**: 2 skills complementarios — `impeccable` (proceso + detección) + `design-taste-frontend` (reglas + arquitectura).

**Archivos**: 
- `~/.agents/skills/frontend-design/` (eliminado)
- `~/.opencode/skills/impeccable/` (nuevo skill)
- `~/.nvm/versions/node/v24.11.0/bin/impeccable` (CLI global)
- `harness-opencode/global-skills/frontend-design/` (eliminado del repo)
- `harness-opencode/.opencode/skills/impeccable/` (agregado al repo)
- `harness-inventory.md` (secciones 5 y 14)
- `harness-log.md` (esta entrada)

---

# Harness Log

Registro de cambios al harness de OpenCode. Cada entrada documenta que se modifico, por que, y que archivos se afectaron.

---

### 2026-07-23: Headroom y Graphify: evaluados y descartados

**Headroom** ([headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom), 61.6k estrellas): Compresión de contexto via ML (torch + CUDA). Descartado por 5.8GB de disco para una mediana de compresión real del 4.8% en workloads de código. Overhead 52ms por request.

**Graphify** ([Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify), 94.5k estrellas): Knowledge graphs de código + docs on-demand via tree-sitter AST. Descartado porque CodeGraph ya cubre navegacion de código en vivo (call tracing). Graphify es snapshot arquitectonico -- útil para onboardear equipos, no para uso diario de agente.

---

### 2026-07-23: RTK instalado y configurado

**Que**: Instalado `rtk` 0.43.0 via script oficial. Inicializado con `rtk init -g --opencode`.
**Por qué**: Compresión de bash tool outputs sin las desventajas de Headroom (5.8GB, 52ms). RTK: 9.7MB, <10ms, Rust binary, zero deps. Plugin TS nativo OpenCode.
**Dónde**: `~/.local/bin/rtk`, plugin `~/.config/opencode/plugins/rtk.ts`.
**Modo**: Always-on. Plugin `tool.execute.before` intercepta bash commands y reescribe via `rtk rewrite`. Tee mode guarda output completo en fallos. Cero conflictos con Engram y Ponytail.
**Archivos**: `~/.local/bin/rtk`, `~/.config/opencode/plugins/rtk.ts`, `harness-inventory.md` (secciones 13, 14), `harness-log.md`.

---

## 2026-07-23

### Integrado plugin ponytail

**Acción**: Agregado `ponytail` como plugin OpenCode activo. Clonado via git a `~/.config/opencode/ponytail/`, registrado en `opencode.jsonc` como `./ponytail/.opencode/plugins/ponytail.mjs`.

**Qué hace**: Inyecta la ruleset "lazy senior dev" en cada sesion automáticamente (nivel `full`). Escalera YAGNI de 7 niveles antes de escribir código. Metricas comprobadas: -54% LOC, -22% tokens, -20% costo, -27% tiempo, 100% seguridad.

**Skills incluidos**: ponytail (cambio de nivel), ponytail-review (auditoria de diff), ponytail-audit (auditoria completa), ponytail-debt (tracking shortcuts), ponytail-gain (scoreboard), ponytail-help.

**Descubrimiento**: La reinyeccion en cada turno de ponytail SI es intencional (a diferencia de Engram) -- es refuerzo de comportamiento, no instrucciones procedurales que el modelo no "olvida". No se optimizo.

**Archivos**: `~/.config/opencode/opencode.jsonc`, `~/.config/opencode/ponytail/`, `harness-inventory.md`

---

### Skills consolidados en `~/.agents/skills/`

**Acción**: Movidos `frontend-design`, `caveman` y `humanizer` desde `~/.claude/skills/` a `~/.agents/skills/`. Directorio `~/.claude/skills/` eliminado.

**Motivo**: Skills estaban dispersos en 3 ubicaciónes. OpenCode escanea todas automáticamente, pero tener un solo directorio global facilita mantenimiento. El usuario no usa Claude.

**Archivos**:
- `~/.agents/skills/frontend-design/SKILL.md` (movido)
- `~/.agents/skills/caveman/SKILL.md` (movido)
- `~/.agents/skills/humanizer/SKILL.md` (movido desde `.disabled/`)
- `~/.claude/skills/` (eliminado)

---

### Eliminado `odoo-development`

**Acción**: Eliminado `~/.agents/skills/odoo-development/` (153 líneas).

**Motivo**: Skill obsoleto. Usa `@api.multi` (deprecado desde Odoo 13). Contenido genérico sin referencias concretas. Redundante frente a `odoo-19` que tiene 18 guías especializadas versión-específicas.

**Archivos**:
- `~/.agents/skills/odoo-development/SKILL.md` (eliminado)

---

### Optimizado plugin Engram: inyeccion de instrucciones una vez por sesion

**Acción**: Modificado `~/.config/opencode/plugins/engram.ts` para que las instrucciones de memoria (~120 líneas) se inyecten en el system prompt solo UNA vez por sesion, en lugar de cada mensaje.

**Motivo**: El hook `experimental.chat.system.transform` se ejecutaba en cada turno de chat, duplicando ~120 líneas de instrucciones. Como el system prompt persiste entre turnos, la reinyeccion era innecesaria. En sesiones de 5+ turnos, esto representaba ~15-20% del context window.

**Cambios en `engram.ts`** (3 ediciones):
1. Agregado flag `memoryInstructionsInjected = false` a nivel de modulo
2. `experimental.chat.system.transform`: solo inyecta si el flag es false; lo pone a true
3. `experimental.session.compacting`: resetea el flag a false para que el nuevo agente post-compaccion reciba instrucciones frescas

**Impacto**: Cero perdida de funcionalidad. Las instrucciones siguen llegando al agente cuando las necesita (inicio de sesion y post-compaccion).

---

### Documentada estructura externa del harness

**Acción**: Agregadas secciones 12 y 13 a `harness-inventory.md` documentando componentes fuera de `.opencode/`.

**Directorios documentados**:
- `~/.local/share/opencode/` (opencode.db, storage, tool-output, logs, snapshots)
- `~/.codegraph/current/` (instalación codegraph v0.9.8)
- `~/.engram/` (SQLite de memoria)
- `~/.cache/opencode/packages/` (plugins cacheados)
- `~/.opencode/node_modules/` (dependencias del workspace OAC)

**Plugins cacheados descubiertos**:
- `opencode-plugin-openspec@latest` -- integrado via `.opencode/node_modules/`
- `opencode-subagent-statusline@latest` -- no declarado en config

---

### Modificado OpenAgent: eliminado `question: "allow"`

**Acción**: Removida la línea `question: "allow"` del frontmatter de permisos en OpenAgent.

**Motivo**: El upstream (OpenAgentsControl) incluye `question: "allow"` en los permisos. La versión local lo omite. No hay `question` tool en el runtime actual de OpenCode, por lo que este permiso es irrelevante.

**Archivos**:
- `.opencode/agent/core/openagent.md` (líneas 6-18 de frontmatter)

---

### Modificado OpenCoder: 7 personalizaciones mayores sobre upstream

**Acción**: OpenCoder local diverge significativamente del upstream (OpenAgentsControl). El upstream tiene un workflow de 6 etapas (Discover->Propose->InitSession->Plan->Execute->ValidateAndHandoff). La versión local agrega 7 bloques:

**Cambios (por orden en el archivo)**:

1. **Codegraph inicializacion** (Stage 1): Paso MANDATORY. Checkea `.codegraph/codegraph.db`, ejecuta `codegraph init` si no existe, agrega `.codegraph/` a `.gitignore`. El upstream no menciona Codegraph en absoluto.

2. **Integracion completa de OpenSpec** (Stages 1-7):
   - **Stage 1**: `openspec init` si no existe directorio `openspec/`, lectura de `openspec/project.md` y specs existentes
   - **Stage 2 (Propose)**: Incluye `**OpenSpec**: {path}` en propuesta, texto en espanol
   - **Stage 3 (CreateSpec)**: NUEVA etapa. Escribe `openspec/specs/YYYY-MM-DD-<slug>.md` en formato 13 secciones, presenta spec al usuario, espera aprobacion explicita. No existe en upstream.
   - **Stage 4 (InitSession)**: Agrega seccion `## OpenSpec` a context.md, agrega `.tmp/` a `.gitignore`
   - **Stage 5 (Plan)**: `**OpenSpec Integration (MANDATORY)**` -- checkea/crea/actualiza spec antes de planificar
   - **Stage 7 (ValidateAndHandoff)**: `**OpenSpec Update** (MANDATORY)` -- actualiza spec con implementacion final

3. **`<user_rules>` block** (líneas 569-583): No existe en upstream.
   - `language_split`: openspec/espanol, sesiones/inglés, código/inglés
   - `no_automatic_commits`: nunca git commit/add/push sin trigger explicito

4. **Propuestas en espanol**: `"**Esperando tu aprobacion antes de continuar.**"` y `"**Aprobas esta especificacion...**"`. Upstream usa inglés.

5. **Stage numbering shift**: 7 stages vs 6 (el extra es Stage 3 CreateSpec).

6. **Stage 1 extra steps**: Inicializacion de `.tmp/` gitignore (ademas de Codegraph y OpenSpec).

7. **`<project_tools>` section** (líneas 585-638): Bloque nuevo al final del archivo con sub-bloques `<codegraph>` y `<openspec>` documentando uso obligatorio de ambas herramientas. No existe en upstream.

**Archivos**:
- `.opencode/agent/core/opencoder.md` (638 líneas vs ~420 líneas upstream)

---

### Modificado CoderAgent: restricciones heredadas de OpenCoder

**Acción**: CoderAgent local diverge del upstream en 5 puntos:

1. **Frontmatter**: Agregado `model: deepseek-v4-flash` (upstream no específica modelo)

2. **Constraints INHERITED FROM OPENCODER** (líneas 44-48):
   ```
   - openspec_mandatory: solo ejecutar subtareas con proposal.md aprobado
   - language_split: código/identificadores en INGLÉS, openspec en ESPAÑOL
   - no_automatic_commits: NUNCA git commit/add/push sin instruccion explicita
   - no_pwd_path_assumption: paths relativos al project root
   ```
   El upstream NO tiene este bloque de constraints heredadas.

3. **Seccion OpenSpec agregada** (líneas 99-117): `"🗂️ OpenSpec — Planning Source of Truth"`. Instruye al CoderAgent a verificar `openspec/changes/` antes de implementar. No existe en upstream.

4. **Seccion Codegraph agregada** (líneas 120-138): `"🔍 Codegraph — Structural Understanding"`. Instruye uso de `codegraph_impact` antes de editar archivos. No existe en upstream.

5. **Path de subtareas**: Local usa `.tmp/sessions/{session-name}/plans/{feature}/`, upstream usa `.tmp/tasks/{feature}/`

**Archivos**:
- `.opencode/agent/subagents/code/coder-agent.md` (302 líneas vs ~250 líneas upstream)

---

### Modificado BuildAgent y CodeReviewer: solo modelo

**Acción**: Ambos subagentes tienen una única diferencia con upstream: `model: opencode-go/deepseek-v4-flash` en el frontmatter. El contenido es identico.

**Archivos**:
- `.opencode/agent/subagents/code/build-agent.md`
- `.opencode/agent/subagents/code/reviewer.md`

---

### 2026-07-23: Repositorio harness-opencode creado

**Acción**: Creacion del repositorio `~/harness-opencode/` con copia completa del harness para versionado git.

**Estructura**:
- `.opencode/` - Harness workspace (agentes, contexto, skills, comandos, tool, config, docs)
- `global-config/` - Config global (opencode.jsonc, dcp.jsonc, tui.json, plugins/engram.ts)
- `global-skills/` - 18 skills globales de `~/.agents/skills/`
- `README.md` - Documentación del repo con guía de instalación
- `.gitignore` - Excluye node_modules y lock files

**Archivos**: `~/harness-opencode/*` (263 archivos staged)

---

### 2026-07-23: Agregado harness-instructions.md

**Acción**: Creado `~/.opencode/harness-instructions.md` con reglas obligatorias de mantenimiento del harness:
1. Documentar cambios en inventario/log
2. Copiar archivos modificados al repo `~/harness-opencode/`
3. Commitear en el repo

**Archivos**: `.opencode/harness-instructions.md`

---

### 2026-07-23: Corregido formato de modelo en 4 subagentes

**Acción**: `model: deepseek-v4-flash` cambiado a `model: opencode-go/deepseek-v4-flash`. OpenCode requiere formato `provider/model-id` (provider = `opencode-go`).

**Descubrimiento**: El formato `deepseek-v4-flash` sin prefijo de provider causaba "model not available" aunque el modelo existe. Todos los modelos en OpenCode usan formato `provider/model-id`.

**Archivos**: `code/coder-agent.md`, `code/build-agent.md`, `code/reviewer.md`, `code/test-engineer.md`

---

### OpenSpec: activo en workflow pero no como plugin cargado

**Verificacion**:
- CLI instalado globalmente: `@fission-ai/openspec@1.3.1` (en `/home/dracudev/.nvm/versions/node/v24.11.0/bin/openspec`)
- Template de referencia: `.opencode/context/core/workflows/openspec-change-template.md` (13 secciones en espanol)
- Plugin `opencode-plugin-openspec@latest` cacheado en `~/.cache/opencode/packages/` pero NO listado en `opencode.jsonc` plugins array
- La integracion es puramente via prompt engineering: OpenCoder ejecuta `openspec init` y escribe specs manualmente (flat files en `openspec/specs/YYYY-MM-DD-<slug>.md`), NO usa el formato `openspec/changes/<slug>/` del plugin
- Estado: **Activo funcionalmente** -- cualquier tarea delegada a OpenCoder seguira el workflow OpenSpec

---

### Categorias de subagentes faltantes

**Upstream tiene 7 categorias** de subagentes: `code/`, `core/`, `development/`, `planning/`, `system-builder/`, `test/`, `utils/`.
**Local tiene solo 4**: `code/`, `core/`, `development/`, `system-builder/`.
**Faltantes**: `planning/`, `test/`, `utils/`.

Nota: `test-engineer.md` local esta en `code/` en lugar de `test/`.
---

## 2026-11-06 — Actualización general del harness (plugins, binarios y skills)

**Plugins**: `superpowers` 7.0.0→7.0.2, `ponytail` 5.2.0→5.3.3 (pin en `opencode.jsonc`). DCP 3.2.0 ya era la última.

**Binarios**: `rtk` 0.43.0→1.1.0 (`rewrite` verificado); `codegraph` 0.9.8→1.6.2 (`serve --mcp` sigue válido); `engram` 3.6.2 descargado a `~/.local/bin/engram-3.6.2` pero NO activado: cambia el perfil agent (19→23 tools) y trae `migrate-copy`, el store no se toca sin backup de `~/.engram` en reposo.

**Skills** (`~/.agents/skills`): `seo-audit`, `git-commit`, `web-quality-audit`, `odoo-19`, `caveman` (v4 + `ultracave` + `megacave` nuevos) e HyperFrames ×4 → v0.9.17. `schema-markup` actualizado al contenido de `schema` v2.0.2 conservando el nombre local. `humanizer` por `git pull` (0ef9fe5). `task-management`: convergido con upstream (ESM + `router.sh`); su `router.sh status` falla igual antes que después (`ts-node@10` incompatible con node 24, pendiente ajeno a esta actualización). `context7`: intacto a propósito (docs locales sin refs a ContextScout). Sin cambios: `extract-design-system`, `odoo-16`, `odoo-17`, `odoo-20` (ya al día).

**Aplazados para no romper**: `design-taste-frontend` (upstream es un merge de rama portfolio, local monolítico de 1206 líneas), `impeccable` 4.8.0 (reescritura con hooks/doctor), quitar el SDK V1 (`engram.ts` importa tipos de `@opencode-ai/plugin`).

**Limpieza**: duplicados de HyperFrames en `~/.claude/skills` eliminados (no se usa Claude), symlinks de `~/.config/opencode/skills` re-apuntados a `~/.agents/skills`, lock v1 huérfano borrado, refs del lock a v0.9.17. `opencode.db` y `snapshot` intactos. Backup previo en `/tmp/opencode/harness-backup-2026-11-06.tar.gz`. El espejo `~/harness-opencode` no existe: pasos 2-3 de `harness-instructions.md` omitidos.

---

## 2026-11-06 — Superpowers eliminado

Pin quitado de `opencode.jsonc` y cachés (`npm/git-superpowers-*`, `packages/superpowers@*`) borradas. Motivo: `executing-plans` generaba commits por paso y plantillas en inglés que el `AGENTS.md` no lograba contener; el usuario prefiere el flujo anterior (openagent + opencoder). Revertidas también las 2 líneas añadidas a `AGENTS.md` (idioma de plantillas y puerta del flujo de diseño). Nota: en 7.0.0 los skills sí cargaban (brainstorming/writing-plans/executing-plans visibles); el ruido vino del flujo, no de un fallo de carga.

---

## 2026-11-06 — Superpowers restaurado en v7.0.0

El usuario confirma que con la 7.0.0 los skills (brainstorming, writing-plans, executing-plans) funcionaban sin el ruido de la 7.0.2. Pin restaurado fijado a `#v7.0.0`. Se descarga al recargar sesión.

---

## 2026-12-11 — Actualización de plugins, binarios y skills

**OpenCode**: 2.5.1, última estable. Sin cambios.

**Plugins**: DCP 3.2.0→3.2.2, con pin exacto. `superpowers` sigue en v7.0.0: la 7.0.2 ya se probó y metía ruido en los skills. `ponytail` 5.3.3, al día.

**DCP 3.2.2 y el tag-strip**: la release limpia `@N@` y `<dcp-system-reminder>` solo en respuestas de la API `/responses`. `opencode-go` usa `@ai-sdk/openai-compatible` (`/v1/chat/completions`), así que el fix no aplica. Probado con un mock local en `:9931`: con `dcp-tag-strip.ts` la respuesta sale limpia; sin él, el tag y el reminder llegan al stream. El plugin se queda.

**claude-mem**: 17.3.2 instalada; 17.3.5 publicada. La aplicará el auto-update (17.3.3 arregla un cuelgue del worker con prompts largos; 17.3.4 y 17.3.5 son fixes de Windows). No se fuerza.

**Binarios**: `codegraph` 1.6.2→1.6.7. `codegraph upgrade` reescribe el bloque `mcp` como `mcp.servers`, que no registra el servidor: se restauró a `mcp.codegraph`, con ruta absoluta porque OpenCode no hereda `~/.local/bin` al lanzar el MCP. `opencode mcp list` confirma `connected`. `rtk` 1.1.0→1.3.0, sabor `rtk` (el binario instalado coincidía con ese asset), checksum contra `checksums.txt`.

**Skills**: `odoo-20` resincronizada al commit `8de444e` (28 archivos, 220 KB): review, security y git reescritos; `odoo-stable-policy` nueva y `guidelines/stable.md` desaparece. `humanizer` 3.1.0→4.0.0 por `git pull`. `seo-audit` 2.2.2→2.3.1. `schema-markup` 2.0.2→`schema` 2.0.5: upstream renombró carpeta y `name`, y ya no queda ninguna referencia al nombre viejo. HyperFrames ×4 al `main` del 8 de diciembre. `odoo-16/17/19` idénticas a `unclecatvn/agent-skills`; `web-quality-audit` 2.0, al día.

**Docs**: inventario y README al día (2.5.1, claude-mem 17.3.2, 35 skills). Espejo `global-skills/` sincronizado completo. Commit `46135f1` publicado en `dracudev/harness-opencode`.

---

## 2026-12-14 — Actualizar taste-skill y añadir modern-web-guidance

**design-taste-frontend** 2.5.0/2.x-experimental (julio, solo `SKILL.md`) → tasteskill 2.5.1 (`Leonxlnx/taste-skill`, commit `main` del 14-12). Ahora es carpeta: `SKILL.md` + `scripts/`, `assets/`, `library/`, `references/` (40 MB). Aporta reparto de paletas/fuentes/layouts, moments obligatorios, fotos e iconos reales y checker + gate en Chrome.

**modern-web-guidance** nueva (`GoogleChrome/modern-web-guidance`, `skills/modern-web-guidance`, 2,7 MB): SKILL + guías + CLI vía `npx -y modern-web-guidance@latest`. Probado `search "animate a dialog backdrop"` y devuelve resultados.

**pols-slop**: `metadata.opencode/autoinvoke: false` y descripción de auditoría final; ya no se carga al generar UI. Sigue invocable con `/pols-slop`.

**CHROME_PATH**: los scripts de taste-skill usan Chrome vía CDP. No hay Chrome en PATH, así que `~/.zshrc` exporta la ruta dinámica al Chrome for Testing de `agent-browser` (`~/.agent-browser/browsers/chrome-*/chrome`, la versión más alta con `sort -V`).

---

## 2026-12-14 — markitdown para documentos no-PDF

**markitdown**: instalado con `uv tool install 'markitdown[pdf,docx,pptx,xlsx,xls,outlook]'` en `~/.local/bin/markitdown` (venv propio de uv tool; sin extras de Azure, audio ni YouTube). Convierte docx, pptx, xlsx, xls, msg, epub, html y zip a markdown. Los PDF siguen yendo por `pdf2md` (pdf-inspector + RapidOCR local); markitdown no hace OCR local.

**AGENTS.md**: nueva sección `# Documents` con el uso de `markitdown` para no-PDF; en `# Design` se ajusta la línea para dejar `pols-slop` como auditoría solo bajo `/pols-slop`.

---

## 2026-12-14 — Sincronizar el espejo con el estado real del harness

**Estructura**: en V2 los agentes, las skills locales y `agent-metadata.json` viven en `~/.config/opencode/`, no en `~/.opencode/`. Movidos en el repo de `.opencode/{agent,skills,config}` a `global-config/{agents,skills,config}`; eliminados los restos obsoletos `.opencode/tool/env/` y `global-config/tui.json.v1-disabled`. Añadida la skill local `git-ingeos` (autoinvoke: false).

**Config**: actualizados `opencode.jsonc` (V2 `mcp.servers`, provider local `llamacpp`, `disabled: true` en playwright, ponytail 5.3.3), `opencode.json` (plugin claude-mem y su MCP), `cli.json` (sidebar y thinking ocultos, `image_preview` desactivado), `package.json` y `plugins/dcp-tag-strip.ts` (oculta también bloques `<dcp-system-reminder>`).

**Skills globales**: eliminadas del repo `hyperframes`, `hyperframes-cli`, `hyperframes-registry` y `media-use`; ya no están en `~/.agents/skills` (HyperFrames vive solo en OpenMontage). Las 17 restantes coinciden con el harness vivo.

**Docs**: inventario, README e instrucciones actualizados al layout real, binarios (`markitdown`, `pdf2md`, `CHROME_PATH`, claude-mem 17.4.1), tamaños de disco y recuento de skills (33 instaladas, 31 visibles). Añadido `service.json` a `.gitignore`.

