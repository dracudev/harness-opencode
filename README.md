# Harness OpenCode

Configuración, agentes, skills y plugins de mi entorno de OpenCode. Este repositorio es el espejo del harness vivo: `~/.opencode` y `~/.config/opencode`.

Estado: 2026-12-11 · OpenCode 2.5.1.

## Estructura

```
harness-opencode/
├── .opencode/                     # Workspace
│   ├── agent/
│   │   ├── openagent.md           # Agente universal (por defecto)
│   │   ├── opencoder.md           # Features grandes con specs y approval gates
│   │   └── subagents/             # 9 subagentes (code, core, development)
│   ├── skills/                    # Skills locales: context7, impeccable, task-management
│   ├── harness-inventory.md       # Inventario del harness
│   ├── harness-log.md             # Historial de cambios
│   └── harness-instructions.md    # Reglas de mantenimiento
├── global-config/
│   ├── opencode.jsonc             # Provider, MCP, plugins
│   ├── cli.json                   # TUI y permisos de sesión
│   ├── dcp.jsonc                  # Dynamic Context Pruning
│   ├── AGENTS.md                  # Instrucciones globales
│   └── plugins/                   # dcp-tag-strip, rtk, oac-shim
├── global-skills/                 # Skills globales (~/.agents/skills)
└── MIGRACION-engram-claude-mem.md # Migración de memoria persistente
```

## Contenido

**Agentes.** `OpenAgent` es el agente diario y el que se usa por defecto: analiza, propone un plan, espera confirmación, ejecuta (delegando si toca 4+ archivos) y valida antes de resumir. `OpenCoder` está pensado para features grandes: specs, ejecución incremental y gates de aprobación. El ID sale del `name` del frontmatter y distingue mayúsculas, así que `default_agent` debe escribirlo igual que el agente.

**Skills.** 35 visibles entre locales (3), globales (20), plugin `superpowers` (7) y plugin `ponytail` (5). Las globales cubren Odoo 16/17/19 (catálogo de API, de `unclecatvn/agent-skills`), las reglas oficiales de Odoo para cualquier versión (`odoo-20`, pack de `odoo/odoo` 20.0), frontend, SEO (`seo-audit`, `schema`), HyperFrames y texto. Las SEO se eligieron por valoración del repositorio de origen.

**Contexto.** No hay capa de contexto propia. El agente lee `AGENTS.md` y los archivos del proyecto. El antiguo `~/.opencode/context/` se eliminó por falta de uso.

**Navegador.** Un solo MCP, `playwright`, desactivado por defecto y activado a demanda. Cubre navegación, formularios, scraping y capturas. Para auditorías de rendimiento, accesibilidad y SEO no hace falta MCP: Lighthouse con `CHROME_PATH` apuntando a su Chromium da las cuatro categorías. El MCP de Chrome DevTools se retiró tras medirlo; el motivo y la receta están en `harness-log.md`.

## Instalación

Requisitos: OpenCode >= 2 y `rtk` en el PATH.

```bash
# Workspace
cp -r harness-opencode/.opencode ~/.opencode

# Config global
cp harness-opencode/global-config/{opencode.jsonc,cli.json,dcp.jsonc,AGENTS.md} ~/.config/opencode/
cp -r harness-opencode/global-config/plugins/* ~/.config/opencode/plugins/

# Skills globales
cp -r harness-opencode/global-skills/. ~/.agents/skills/
```

Los plugins npm (`superpowers`, `opencode-dcp`, `ponytail`) los instala OpenCode a partir de `opencode.jsonc`; hace falta reiniciar tras cambiar la configuración.

La memoria la pone claude-mem, que no va versionada en este repositorio. Se instala con `npx claude-mem install --ide opencode` y toma su configuración de `~/.claude-mem/settings.json` (proveedor `openai-compatible` contra OpenCode Go).

## Mantenimiento

Las reglas están en `.opencode/harness-instructions.md`: documentar el cambio, copiarlo al repositorio y commitear.

## Recuperación

El estado previo a la poda de octubre de 2026 está en el tag `pre-cleanup-2026-10-20`:

```bash
git show pre-cleanup-2026-10-20:.opencode/context/navigation.md
git checkout pre-cleanup-2026-10-20 -- .opencode/context
```
