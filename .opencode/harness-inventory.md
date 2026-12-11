# OpenCode — Inventario del harness

Estado: 2026-12-11 · OpenCode 2.5.1 · claude-mem 17.3.2 · espejo en `~/dev/harness-opencode` (tag `pre-cleanup-2026-10-20`).

## 1. Runtime

| Elemento | Ruta |
|---|---|
| Binario | `~/.opencode/bin/opencode` (v2.5.1, en PATH) |
| Config global | `~/.config/opencode/{opencode.jsonc,cli.json,dcp.jsonc,AGENTS.md}`  |
| Plugins locales | `~/.config/opencode/plugins/{claude-mem.js,dcp-tag-strip.ts,rtk.ts,oac-shim/}` |
| Workspace | `~/.opencode/` |

- `default_agent`: `OpenAgent`. El ID es el `name` del frontmatter y distingue mayúsculas: `openagent` no existe y cae a `Build`. Permisos de sesión: `autoaccept`.
- La aprobación de planes la impone el prompt del agente (fase Plan), no `permissions`.
- Binarios auxiliares: `rtk` 1.3.0 (`~/.local/bin/rtk`), `codegraph` 1.6.7 (`~/.codegraph/versions/v1.6.7`, symlink en `~/.local/bin`), `claude-mem` 17.3.2 con su MCP por `node` v24.11.0.
- Provider: `opencode-go` con `headerTimeout`/`chunkTimeout` desactivados.
- `dcp.jsonc`: compresión automática permitida, notificaciones en toast.

### Plugins

| Plugin | Función |
|---|---|
| `superpowers@v7.0.0` | Bootstrap de skills de proceso (7 skills activas). Pin deliberado: la 7.0.2 se probó y metía ruido en los skills |
| `@tarquinen/opencode-dcp@3.2.2` | Poda dinámica de contexto + `compress` (pin exacto, `autoUpdate:false`) |
| `@dietrichgebert/ponytail` | Disciplina de cambio mínimo (5 skills) |
| `claude-mem.js` | Captura automática de actividad y prompt; inyecta el índice de memoria al inicio |
| `dcp-tag-strip.ts` | Oculta tags `@N@` y bloques `<dcp-system-reminder>` del stream. Sigue haciendo falta: `opencode-go` usa chat completions y el fix de DCP 3.2.2 solo cubre `/responses` |
| `rtk.ts` | Reescribe comandos de shell con `rtk rewrite` |
| `oac-shim` | Compatibilidad V1→V2 (`task`→`subagent`, `todowrite`, `todoread`) |

## 2. Agentes

| Agente | Tamaño | Uso |
|---|---|---|
| `OpenAgent` | 2,5 KB | Agente universal por defecto: analizar → plan → ejecutar → validar |
| `OpenCoder` | 24 KB | Features grandes guiadas por specs con approval gates |

Subagentes (9): `coder-agent`, `reviewer`, `test-engineer`, `build-agent` (code) · `documentation`, `externalscout`, `task-manager` (core) · `devops-specialist`, `frontend-specialist` (development).

`config/agent-metadata.json` describe solo agentes con archivo real.

## 3. Skills (35 visibles)

| Fuente | Skills |
|---|---|
| `~/.opencode/skills` (3) | `context7`, `impeccable`, `task-management` |
| `~/.agents/skills` (20) | `odoo-19`, `odoo-17`, `odoo-16`, `odoo-20`, `odoo-task`, `humanizer`, `git-commit`, `caveman`, `megacave`, `ultracave`, `pols-slop`, `design-taste-frontend`, `extract-design-system`, `seo-audit`, `schema`, `web-quality-audit`, `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use` |
| superpowers (7) | `brainstorming`, `systematic-debugging`, `writing-plans`, `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `using-superpowers` |
| ponytail (5) | `ponytail`, `ponytail-audit`, `ponytail-review`, `ponytail-gain`, `ponytail-help` |

Criterio de poda: se conserva lo usado al menos una vez más el pack de estilado y las skills SEO mejor valoradas en GitHub (`coreyhaines31/marketingskills`, 55,7k★; `addyosmani/web-quality-skills`, 3k★).

### `odoo-20`: reglas oficiales de Odoo

Una sola skill con el pack oficial de `odoo/odoo`, rama `20.0`, carpeta `skills/` (commit `8de444e76fdf07273663d463a5552efa66429d2f`). El contenido es independiente de la versión: describe criterio y proceso, no API, así que vale también en 16, 17, 18 y 19.

Estructura: `SKILL.md` como índice y el pack original intacto bajo `references/` (28 archivos, 220 KB). Los seis `SKILL.md` anidados no se registran como skills sueltas: OpenCode solo descubre `skills/*/SKILL.md`, un nivel.

| Sección | Contenido |
|---|---|
| `references/odoo-guidelines/` | Reglas de casa para todo addon fuera de `static/` |
| `references/odoo-web-guidelines/` | JS, plantillas OWL y SCSS bajo `static/` |
| `references/odoo-security/` | Auditoría de `sudo`, SQL, dominios, rutas, XSS y ACL |
| `references/odoo-review/` | Review en dos pasadas; asume checkout local del repo revisado |
| `references/odoo-git/` | Commits y PR sobre repositorios de Odoo; no aplica a addons de cliente |
| `references/odoo-stable-policy/` | Qué se puede cambiar en una versión publicada (17.0, 19.0, saas-*): solo bugfixes |

`references/UPSTREAM.md` es el README original del pack. No está en `skills-lock.json`: se copió a mano, así que actualizarla es manual (el procedimiento está en el propio `SKILL.md`).

`schema` se llamaba `schema-markup` hasta la 2.0.5: upstream renombró la carpeta y el `SKILL.md`; el contenido es el mismo pack de `coreyhaines31/marketingskills`.

Ninguna skill se activa sola por tipo de proyecto ni por versión: OpenCode da al agente la lista de nombres y descripciones y él elige. Por eso conviene una sola skill para todo Odoo en lugar de cinco.

Las `odoo-16/17/19` siguen siendo el catálogo de API por versión; el agente combina `odoo-20` (reglas) con la del catálogo que toque.

## 4. Comandos

Ninguno. El directorio `command/` se eliminó en octubre de 2026: no había una sola invocación y duplicaba la skill `git-commit`.

## 5. MCP

| Servidor | Estado |
|---|---|
| `claude-mem` | Activo (memoria persistente; worker en `127.0.0.1:37700`, datos en `~/.claude-mem`) |
| `codegraph` | Activo (1.6.7), con ruta absoluta: OpenCode no hereda `~/.local/bin` al lanzar el MCP. `codegraph upgrade` reescribe el bloque `mcp` como `mcp.servers` y lo rompe; revisar la config tras cada upgrade. Solo se usa si el proyecto tiene `.codegraph/` |
| `playwright` | Desactivado. Se activa a demanda para navegación, formularios, scraping y capturas. Usa `--browser chromium` con Chrome for Testing 1254 propio, sin depender de un Chrome del sistema |

## 6. Contexto

No hay capa de contexto propia. El agente lee `AGENTS.md` y los archivos del proyecto. El antiguo `~/.opencode/context/` (171 archivos) se eliminó en octubre de 2026: nunca se usó y buena parte prescribía estándares de otro stack.

Las reglas de código, documentación, comentarios y git viven en `AGENTS.md`.

## 7. Disco

| Ruta | Tamaño |
|---|---|
| `~/.local/share/opencode/opencode.db` | 615 MB (solo sesiones V2) |
| `~/.local/share/opencode/snapshot` | 983 MB |
| `~/.local/share/opencode/storage` | 35 MB |
| `~/.opencode/v2-migration` | 192 KB (solo notas) |
| `~/.claude-mem` | 6,3 MB (memoria; crece con las observaciones) |
| Caché de paquetes | 734 MB (`npm/` 539 MB, `packages/` 178 MB heredado de V1) |

## 8. Mantenimiento

Ver `harness-instructions.md`.
