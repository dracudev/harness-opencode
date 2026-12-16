# Harness OpenCode

Configuración, agentes, skills y plugins de mi entorno de OpenCode. Este repositorio es el espejo del harness vivo: `~/.opencode`, `~/.config/opencode` y `~/.agents/skills`.

Estado: 2026-12-14 · OpenCode 2.5.1.

## Estructura

```
harness-opencode/
├── .opencode/                     # Documentación de mantenimiento (~/.opencode)
│   ├── harness-inventory.md       # Inventario del harness
│   ├── harness-log.md             # Historial de cambios
│   └── harness-instructions.md    # Reglas de mantenimiento
├── global-config/                 # Espejo de ~/.config/opencode
│   ├── opencode.jsonc             # Config principal: providers, MCP, plugins
│   ├── opencode.json              # Plugin claude-mem y su MCP
│   ├── cli.json                   # TUI y permisos de sesión
│   ├── dcp.jsonc                  # Dynamic Context Pruning
│   ├── AGENTS.md                  # Instrucciones globales
│   ├── agents/                    # OpenAgent, OpenCoder y 9 subagentes
│   ├── skills/                    # Skills locales: context7, git-ingeos, impeccable, task-management
│   ├── config/agent-metadata.json
│   └── plugins/                   # dcp-tag-strip, rtk, oac-shim
├── global-skills/                 # Skills globales (~/.agents/skills)
└── MIGRACION-engram-claude-mem.md # Migración de memoria persistente
```

No se versionan: `global-config/plugins/claude-mem.js`, `global-config/service.json` (contiene el secreto del servidor remoto), `global-config/ponytail/`, `node_modules`, `package-lock.json` ni el binario de `.opencode/bin`.

## Contenido

**Agentes.** `OpenAgent` es el agente diario y el que se usa por defecto: analiza, propone un plan, espera confirmación, ejecuta (delegando si toca 4+ archivos) y valida antes de resumir. `OpenCoder` está pensado para features grandes: specs, ejecución incremental y gates de aprobación. El ID sale del `name` del frontmatter y distingue mayúsculas, así que `default_agent` debe escribirlo igual que el agente.

**Skills.** 44 instaladas, 42 visibles por el modelo: locales (4), globales (28), plugin `superpowers` (7) y plugin `ponytail` (5). Las globales cubren Odoo 16/17/19 (catálogo de API, de `unclecatvn/agent-skills`), las reglas oficiales de Odoo para cualquier versión (`odoo-20`, pack de `odoo/odoo` 20.0), frontend (`design-taste-frontend` 2.5.1, `modern-web-guidance`, `extract-design-system`), SEO (`seo-audit`, `schema`) y texto. `pols-slop` y `git-ingeos` llevan `opencode/autoinvoke: false`: solo se invocan a mano con `/pols-slop` y `/git-ingeos`. `pols-slop` queda como checklist de auditoría; la generación la dirige `design-taste-frontend`, con scripts de reparto, checker y gate en Chrome.

**Contexto.** No hay capa de contexto propia. El agente lee `AGENTS.md` y los archivos del proyecto. El antiguo `~/.opencode/context/` se eliminó por falta de uso.

**Documentos.** PDFs con `pdf2md` (pdf-inspector + RapidOCR local para escaneados). El resto de documentos (docx, pptx, xlsx, xls, msg, epub, html, zip) con `markitdown`, instalado con `uv tool install 'markitdown[pdf,docx,pptx,xlsx,xls,outlook]'`.

**Navegador.** Un solo MCP, `playwright`, desactivado por defecto y activado a demanda. Cubre navegación, formularios, scraping y capturas. `CHROME_PATH` se resuelve en `~/.zshrc` al Chrome for Testing de `agent-browser` (`~/.agent-browser/browsers/chrome-*/chrome`, la versión más alta con `sort -V`); lo usan los scripts de tasteskill y Lighthouse. Para auditorías de rendimiento, accesibilidad y SEO no hace falta MCP: Lighthouse con `CHROME_PATH` da las cuatro categorías. El MCP de Chrome DevTools se retiró tras medirlo; el motivo y la receta están en `harness-log.md`.

## Instalación

Requisitos: OpenCode >= 2, `rtk` en el PATH y Node 22+ para las skills que usan `npx` y scripts.

```bash
# Documentación y workspace
cp harness-opencode/.opencode/*.md ~/.opencode/

# Config global
cp harness-opencode/global-config/{opencode.jsonc,opencode.json,cli.json,dcp.jsonc,AGENTS.md} ~/.config/opencode/
cp -r harness-opencode/global-config/{agents,skills,config} ~/.config/opencode/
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
