---
description: Verifica, publica la rama y espera el auto-merge
---
Publica el trabajo actual de la rama sin saltar protecciones:
1. Ejecuta `blood test`, `blood check` y `blood lint`. Si algo falla, detente y muestra la salida real.
2. Revisa `git status` y `git diff`. No debe haber cambios sin commitear, secretos ni tests o protecciones debilitados. Si faltan commits, usa Conventional Commits.
3. Haz `git push -u origin <rama>` sin `--force`.
4. Si no hay PR abierto contra `main`, créalo con título Conventional Commits y descripción completa usando la plantilla de `.github/pull_request_template.md` (Tarea, Qué cambia y por qué, Cómo se verificó con las casillas marcadas). No uses `--fill` ni dejes el cuerpo vacío: usa `--body` o `--body-file`. Si ya existe, reutilízalo y comprueba que tiene descripción.
5. Activa el auto-merge con squash y borrado de rama: `gh pr merge --auto --squash --delete-branch`. No hagas merge manual ni uses `--admin`.
6. Espera los checks requeridos con `gh pr checks --watch` y confirma el estado con `gh pr view --json state,mergeStateStatus,autoMergeRequest,statusCheckRollup`. Si algún check falla, detente y no desactives la protección.
7. Cuando el PR esté fusionado, actualiza `main`: `git switch main`, `git pull --ff-only` y borra la rama local si ya no hace falta.
