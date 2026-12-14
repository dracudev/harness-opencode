---
name: git-ingeos
description: Commits y PRs con la convención de Ingeos sobre repos Odoo. Úsala cuando haya que commitear, preparar la rama de una tarea, abrir una PR o revisar el formato [TAREA] [TAG] modulo en un repo de Ingeos. Por defecto solo hace el commit; el ciclo de rama y PR solo si el usuario lo pide.
metadata:
  opencode/autoinvoke: false
---

# Git Ingeos

Manual de referencia: `/home/dracudev/dev/ingeos/docs/INGEOS-BUENAS-PRACTICAS-GIT.md`. Léelo solo si algo no encaja con esta skill; esta skill manda en el día a día.

## Dos modos

- **commit** (por defecto): prepara los archivos y crea un commit con el formato.
- **ciclo**: rama de tarea, push y PR. Solo si el usuario lo pide ("con rama", "y PR", "ciclo completo", "súbelo"). Si no está claro, una sola pregunta con dos opciones.

Nunca crees ramas de entorno (`_REAL`, `_CONS`, `_TEST`) ni toques `main`/`master` sin que te lo pidan.

## Paso 0 · Reconocer el repo

```sh
git rev-parse --show-toplevel
git branch --show-current
git status --short
git branch -r | sed 's#^ *origin/##'
```

- Si `rev-parse` falla, el directorio no es repo: busca el `.git` hacia arriba. Es normal que un módulo viva dentro de un directorio de despliegue que no es git; el repo es el del addon, no el de arriba.
- Topología de la guía: ¿existen `<version>_REAL`, `<version>_CONS`, `<version>_TEST`?
  - Sí: base `_REAL`, y los PRs van `CONS` → `TEST` → `REAL`, siempre desde la misma rama de tarea.
  - No: **modo simple**. La base es la rama de versión (`17.0`) o `main`/`master`, y el ciclo se colapsa en un PR. Dilo en el reporte; no simules tres entornos.
- Si `git rev-parse --is-shallow-repository` devuelve `true`, avisa: un merge desde `_REAL` exigirá `git fetch --unshallow`.

## Formato del commit

`[ID_TAREA] [TAG] modulo: descripción`

- Tags: `ADD` (nuevo módulo, modelo, vista o funcionalidad), `FIX` (error), `IMP` (mejora), `REF` (refactor sin cambio funcional), `REM` (elimina código o archivos).
- `modulo` es el nombre técnico: la carpeta del addon (la que tiene `__manifest__.py`). En repos sin addons, el componente afectado (`docker`, `scripts`, `deploy`).
- Descripción en una línea, en español, sin cuerpo, firma, emojis ni punto final.
- El ID de tarea no se inventa. Sin ID, pide uno. Si el usuario dice que no hay tarea, dilo y confirma un commit normal sin prefijo como excepción consciente.

Validación obligatoria antes de commitear:

```sh
printf '%s\n' "$MSG" | grep -qE '^\[T[0-9]+\] \[(ADD|FIX|IMP|REF|REM)\] [a-z0-9_]+: .+$' || echo INVÁLIDO
```

## Modo commit

1. Mira `git diff --cached --stat`. Si no hay nada preparado, propón archivos concretos; nunca `git add .` ni `git add -A`.
2. Deduce lo que puedas: ID del nombre de rama (`feature/T202619016-...`), módulo de la ruta, tag del diff (si todo es nuevo `ADD`, si corrige `FIX`, si amplía `IMP`, si borra `REM`, si reorganiza sin cambiar comportamiento `REF`).
3. Pregunta en **un solo turno** solo lo que falte, con el mensaje completo ya redactado para que el usuario solo corrija o diga "adelante".
4. Enseña `git diff --cached --stat` y el mensaje final. Commitea al confirmar.
5. Devuelve el SHA corto y el mensaje.

Reglas duras:

- Nunca `--no-verify`, nunca force push.
- `--amend` solo si `git branch -r --contains HEAD` está vacío (commit no publicado). Después de publicar, la corrección es un commit nuevo.
- Si el staged mezcla módulos o tags distintos, propón partirlo en varios commits.
- Si el diff trae `.env`, tokens, claves o credenciales, para y avisa. No commitees secretos.
- Si estás en una rama de entorno (`_REAL`, `main`, `master`), avisa antes de commitear y ofrece el modo ciclo. En `_REAL` no commitees sin confirmación explícita.

## Modo ciclo

Requisitos: ID de tarea, remote configurado y worktree sin cambios ajenos. Si hay cambios sin relación, pregunta si van en otro commit o en un stash; no los mezcles.

1. Tipo: `feature` (funcionalidad o módulo nuevos, también un módulo entero nuevo), `fix` (corrección normal), `hotfix` (producción urgente).
2. Actualiza la base: `git fetch origin`, `git switch <base>`, `git pull --ff-only`. Si la base diverge, para y avisa.
3. `git switch -c <tipo>/<ID_TAREA>-<slug>` con slug corto en kebab-case.
4. Commits con el modo commit.
5. `git push -u origin <rama>`.
6. PR:

```sh
gh pr create --repo <owner>/<repo> --base <destino> --title "[ID] <resumen>" --body "<cuerpo>"
```

Cuerpo: cambios, módulos afectados, tarea (ID y enlace) y validación o despliegue. Nada más.

7. Para ahí. No mergees, no borres la rama, no uses squash ni rebase. Los PRs a `TEST` y `REAL` salen de la misma rama cuando el usuario los pida, nunca de mergear `CONS` o `TEST` completos.

## Simulación

Si el usuario dice "simula", "no ejecutes" o el destino no está claro, imprime los comandos exactos y espera. `push` y `gh pr create` siempre se confirman antes.

## Errores que verás

- `origin` con token o usuario embebido en la URL: avisa y propón SSH.
- `origin` apuntando a un fork cuando la PR va al repo principal: usa `--repo <owner>/<repo>`.
- Push rechazado por non-fast-forward: no fuerces; `git pull --ff-only` o pregunta.
- `gh` sin permisos en el repo destino: reporta y deja la rama subida.
