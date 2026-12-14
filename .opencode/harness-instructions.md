# Harness OpenCode — Instrucciones de mantenimiento

**Propósito**: mantener sincronizado y documentado el harness completo de OpenCode.

## Reglas obligatorias

Todo cambio al harness debe cumplir estos tres pasos:

### 1. Documentar el cambio

- **Cambio estructural** (agentes, skills, MCP, plugins, contexto): actualizar `harness-inventory.md`.
- **Cambio operativo** (optimizaciones, fixes, movimientos): añadir entrada fechada en `harness-log.md`.

### 2. Copiar al repositorio

El repositorio espejo vive en `~/dev/harness-opencode/`. Copiar los archivos modificados a su destino:

| Origen | Destino en el repositorio |
|---|---|
| `~/.opencode/harness-*.md` | `.opencode/` |
| `~/.config/opencode/{opencode.jsonc,opencode.json,cli.json,dcp.jsonc,AGENTS.md}` | `global-config/` |
| `~/.config/opencode/agents/*` | `global-config/agents/` |
| `~/.config/opencode/skills/*` | `global-config/skills/` |
| `~/.config/opencode/config/agent-metadata.json` | `global-config/config/agent-metadata.json` |
| `~/.config/opencode/plugins/{dcp-tag-strip.ts,rtk.ts,oac-shim/}` | `global-config/plugins/` |
| `~/.agents/skills/*` (salvo `skills-lock.json`, que es solo del repo) | `global-skills/` |

No se versionan: `plugins/claude-mem.js`, `service.json` (secreto), `ponytail/`, `node_modules`, `package-lock.json` ni `.opencode/bin/`.

### 3. Commitear en el repositorio

Mensaje en inglés, imperativo, formato convencional (`<tipo>(<ámbito>): <resumen>`); un push solo cuando el usuario lo pida en ese mensaje.

## Estructura del harness

```
~/.config/opencode/                   # Configuración y agentes (activo)
  agents/                             # 11 ficheros planos: OpenAgent, OpenCoder y 9 subagentes
  skills/                             # Skills locales (context7, git-ingeos, impeccable, task-management)
  config/agent-metadata.json
  plugins/                            # claude-mem.js, dcp-tag-strip.ts, rtk.ts, oac-shim/
  opencode.jsonc, opencode.json       # Config principal y plugin claude-mem
  cli.json, dcp.jsonc, AGENTS.md, service.json

~/.opencode/                          # Workspace
  bin/opencode                        # Binario (v2.5.1)
  harness-inventory.md                # Inventario completo
  harness-log.md                      # Historial de cambios
  harness-instructions.md             # Este archivo

~/.agents/skills/                     # Skills globales (17)

~/dev/harness-opencode/               # Repositorio git (espejo sincronizado)
  .opencode/                          # Documentación de mantenimiento e historial
  global-config/                      # Espejo de ~/.config/opencode
  global-skills/                      # Espejo de ~/.agents/skills (+ skills-lock.json)
  README.md
```
