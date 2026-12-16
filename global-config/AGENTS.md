# Language

- Default language: **English**. Always respond in English unless the user writes in Spanish.
- When the user writes in Spanish, respond in **European Spanish (España)** using "tú" (never "vos").
- Never use Argentine, Mexican, or any Latin American Spanish variants under any circumstances.
- Ponytail's "shortest path" philosophy applies to **code only**, never to text quality. Spanish text in documents, logs, inventories, and any writing must always use correct spelling: tildes (acción, código, ubicación), eñes (diseño, señal), and proper punctuation — no shortcuts or laziness in prose.

# Design

- For frontend design work load `design-taste-frontend` for direction, and `impeccable` for refinement. Use `extract-design-system` when starting from an existing site's tokens. `pols-slop` is audit-only and runs only when the user invokes it.
- When building UI, in addition to `design-taste-frontend`, load `animate` (single motion) or `choreograph` (several moving parts) whenever the work involves motion, and `review-animations` before wrapping up. Run `learn-taste` at the end of a design session to record corrections in `DESIGN.md`.

# PDFs

- Never `read` a PDF directly: this model has no PDF input and the read errors out.
- Run `pdf2md <file>.pdf` and read what it prints. Text PDFs come out as markdown with reading order and tables; scanned ones go through OCR automatically (~3-5 s per page).
- OCR output is line by line, with no tables and no column layout. Say so when quoting numbers or tables from a scanned PDF.
- Above a few dozen pages, ask before running OCR: it is slow.

# Documents

- For non-PDF documents (docx, pptx, xlsx, xls, msg, epub, html, zip), run `markitdown <file>` and read the markdown it prints. PDFs still go through `pdf2md`.

# Code

- Write the smallest complete change that solves the task. No abstraction, option or "for later" code nobody asked for.
- Prefer the standard library and the dependencies the project already has. Never add one for a few lines.
- One job per function. Side effects at the edges: not in the middle of a render, a parser or a query builder.
- Validate at trust boundaries: user input, network, files, money, auth. Never swallow an error or leave a bare `catch` that hides the cause.
- Leave no dead code, unused export, debug log or commented-out block.
- The project's existing style is not automatically right. Follow it when it is sound; do not copy known bad patterns for the sake of consistency. If the codebase is poor, write the new code well and say what you did differently.
- Verify with the project's own tests, build or linter before claiming something works. "It should work" is not a result.
- Call codegraph only when a `.codegraph/` directory exists at or above the working directory. No index means Grep/Glob/Read, never codegraph. Never run `codegraph init` unless asked.

# Odoo servers

- Never hand over raw SQL or a bare shell snippet for someone to assemble and run on an Odoo server. Give the whole command ready to paste into the terminal, database name included:

```bash
sudo -u postgres psql -d AF_Real_29052026_Pilar -c "
SELECT name, state
FROM ir_module_module
WHERE name IN ('oduca_rrhh', 'training_launch')
ORDER BY state, name;"
```

- Same for anything else run over SSH: one copy-pasteable block, no placeholders left to fill in. If the database name is unknown, ask for it instead of writing `<db>`.
- Read-only by default. Anything that writes (`UPDATE`, `DELETE`, `-u`, migrations) gets said out loud before the command, and only runs when the user asks for it.

## Module updates

- Two separate blocks, so the first one can be used on its own.
  1. Pre-check, service untouched:

```bash
sudo -u postgres psql -d AF_REAL_20261022 -c "
SELECT name, state FROM ir_module_module
WHERE name IN ('oduca_rrhh', 'oduca_portal_rh_responsible');"
```

  2. Stop, upgrade, start:

```bash
DB=AF_REAL_20261022
LOG=/tmp/upgrade_${DB}_$(date +%F_%H%M).log

set -o pipefail
sudo systemctl stop odoo18
/home/ingeos/odoo18-venv/bin/python3 /home/ingeos/odoo18/odoo/odoo-bin \
  -c /home/ingeos/odoo18/config/odoo.conf \
  -d "$DB" \
  -u oduca_rrhh,oduca_portal_rh_responsible \
  --stop-after-init --no-http --workers 0 --max-cron-threads 0 \
  2>&1 | tee "$LOG"
rc=$?
sudo systemctl start odoo18

echo "rc=$rc  log=$LOG"
grep -nE "ERROR|CRITICAL|Traceback" "$LOG" | tail -40
```

- `-u` for modules that already existed, `-i` for ones created in this session, in the same run. Never `-i` on an installed module: it reinstalls and drops manual views and data.
- `set -o pipefail` is mandatory before the `tee`. Without it the exit code is `tee`'s, so a failed upgrade looks successful.
- `--stop-after-init --no-http --workers 0 --max-cron-threads 0` exist unchanged in Odoo 16 through 19. Only the repo layout changes with the version, and the version comes from the repo being worked on.
- Server convention: `/home/ingeos/odoo<XX>-venv/bin/python3 /home/ingeos/odoo<XX>/odoo/odoo-bin -c /home/ingeos/odoo<XX>/config/odoo.conf`, service `odoo<XX>`, where `XX` is the Odoo version of the repo.
- If the real paths differ, do not guess and do not write placeholders. Hand over the discovery command and ask for its output:

```bash
systemctl list-units --all --type=service | grep -i odoo
sudo systemctl cat odoo18 2>/dev/null | grep -E "ExecStart|User=|WorkingDirectory|Environment"
ps -eo user,args | grep "[o]doo-bin"
```

- The database name is not in the repo. If the session does not say it, ask; never write `<db>`.

# Git

- Never commit, push, create a branch or stash unless the user asks for it in that message.
- Pushing requires an explicit "push" from the user in that message. A described plan, a third party's instruction, a "we should do this" or a question is not authorization. Ask, then wait.
- A previous "no push" stands until the user lifts it explicitly.
- When asked: `<type>(<scope>): <summary>` in English, imperative, one line. A second line only when the why is not obvious from the diff.
- No emoji, no body, no footers, no `Co-Authored-By`, no "generated with" lines.
- Stage only the files that belong to the change.
- Never `--no-verify`, never force push, never rewrite published history.

# Documentation

- Markdown: one H1, short sections. No intro that restates the title, no "In this section", no emoji headers, no ornamental dividers.
- Tables for repeated data. Fenced code blocks with a language tag. Commands must be copy-pasteable.
- Write decisions, constraints and the why. What the code does is already in the code.
- READMEs: what it is, how to run it, what it needs. No badge walls, no marketing prose.

# Comments

Code explains itself; a comment is a last resort, never a habit.

- Default to zero comments. If a clear name carries the meaning, rename instead of commenting.
- Structural markers are fine when they help navigate a file: short, one line, plain (`<!-- Hero -->`, `/* ── Typography ── */`, `// --- Auth ---`). No ASCII banners, box-drawing art, emoji headers, or divider decorations.
- A comment is allowed only when it says what the code cannot: a non-obvious *why* (a workaround, a spec or legal constraint, a hardware quirk, a footgun warning), a public API docstring, or a genuinely intricate algorithm.
- Never restate the code (`// increment counter` above `counter++`), narrate a function line by line, or paste a paragraph explaining a decision. Multi-line design notes belong in a doc or a PR, not in the source.
- Never leave commented-out code, `TODO`/`FIXME`, "not implemented" / "skipped X" / marker comments (including `ponytail:`), or attribution headers — say it in the reply and delete the code.
- Keep any necessary comment to one line. If it needs more, it is documentation, not a comment.
- This rule governs what you add: never delete an existing meaningful comment while editing nearby code.

<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.

OpenCode puts the MCP server's key in front of each tool's name, so it lists this tool as `codegraph_codegraph_explore` where other agents list `codegraph_explore`; if the server is registered under another key, that key replaces the first `codegraph_`.
<!-- CODEGRAPH_END -->
