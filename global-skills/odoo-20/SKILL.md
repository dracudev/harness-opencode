---
name: odoo-20
description: >-
  Reglas y criterio para trabajar en addons de Odoo de cualquier versión
  (16, 17, 18, 19 y 20). Cubre estructura de módulo, manifest, Python/ORM,
  campos, controladores, vistas XML, informes QWeb, ACL y record rules,
  rendimiento, tests, JavaScript/OWL/SCSS bajo static/, auditoría de
  seguridad y proceso de review. Úsala al escribir, revisar, auditar o
  commitear código de Odoo. No es una referencia de API por versión:
  verifica cada API en el código de la revisión que estés tocando.
---

# Odoo: reglas de casa

Contenido oficial de `odoo/odoo`, rama `20.0`, carpeta `skills/` (commit
`8de444e76fdf07273663d463a5552efa66429d2f`). Las reglas son independientes de
la versión: lo que cambia entre majors es la API, no el criterio. Por eso
valen igual en 16, 17, 18, 19 y 20.

La API sí cambia. Antes de aplicar o señalar un atributo, decorador o método,
confírmalo en el código de la revisión que tienes delante (`git grep` sobre el
checkout) o en la skill de catálogo de esa versión (`odoo-16`, `odoo-17`,
`odoo-19`). Ver *Version traps* en `references/odoo-review/SKILL.md`.

## Qué leer según la tarea

| Tarea | Empieza por |
|---|---|
| Cualquier archivo de addon fuera de `static/` | `references/odoo-guidelines/SKILL.md` (tabla de guías) |
| Archivos bajo `static/`: JS, plantillas OWL, SCSS, hoot | `references/odoo-web-guidelines/SKILL.md` |
| Auditoría de seguridad, o dudas sobre un `sudo()`, SQL, dominio, ruta o XSS | `references/odoo-security/SKILL.md` |
| Revisar un diff, commit, PR o módulo | `references/odoo-review/SKILL.md` |
| Commit o PR contra un repositorio de Odoo | `references/odoo-git/SKILL.md` |
| Cambio sobre una versión publicada (17.0, 19.0, saas-*) | `references/odoo-stable-policy/SKILL.md` |

`odoo-git` solo aplica a repositorios de Odoo (community, enterprise y sus
forks), no a addons de cliente. `odoo-stable-policy` solo aplica cuando el
checkout es una versión publicada, no master.

Los seis `SKILL.md` son índices cortos: abre solo las guías del fichero que
estás tocando, nunca el árbol completo. Las rutas relativas entre ellos ya
resuelven dentro de `references/`.

## Mantenimiento

Actualizar es copiar las carpetas del clon encima y comparar:

```bash
cd /tmp/opencode/odoo-skills-20 && git pull
cp -r skills/odoo-* ~/.agents/skills/odoo-20/references/
diff -qr skills ~/.agents/skills/odoo-20/references --exclude=UPSTREAM.md --exclude=README.md
```

`UPSTREAM.md` es el README original del pack. El espejo del harness está en
`~/harness-opencode/global-skills/odoo-20/`.
