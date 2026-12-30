# Estado

## T0.1 — Repo y proyecto Blood

- **Tarea:** T0.1 Repo, `blood new`, versión fijada con `blood toolchain use`, archivos de las secciones 13 y 14; flujo de publicación y protección de `main`.
- **Rama:** `spike/t0-1-setup` (PR #1).
- **Resultado:** completada.
  - Proyecto generado con `blood new` en `/tmp/bloodbox_new` y adaptado en la raíz con `package.blood` (`version: "0.0.1"`, `src: "src"`, `entry: "bloodbox.main"`).
  - Versión fijada con `blood toolchain use 0.0.27` (`toolchain: "0.0.27"`).
  - `src/main.blood` conserva el test de humo generado; `src/` contiene los directorios lógicos de módulos, `demo/`, `tests/fixtures/` y `docs/adr/`.
  - Añadidos `AGENTS.md`, `opencode.json`, `.opencode/commands/*`, `.github/workflows/*`, plantillas de issue/PR, `dependabot.yml`, `.gitignore`, `.gitattributes`, `.editorconfig` y documentos públicos (`README.md` ES/EN, `LICENSE` MIT, `CHANGELOG.md`, `CONTRIBUTING.md`, `SECURITY.md`).
  - Flujo de publicación documentado en `.opencode/commands/publicar.md`, `AGENTS.md`, `opencode.json`, `.opencode/commands/tarea.md` y secciones 12 a 14 de `docs/PROYECTO.md`.
  - Repositorio configurado con auto-merge activo, solo squash, borrado de rama al fusionar, merge commit y rebase desactivados.
  - `main` protegida y verificada con `gh api`: PR obligatorio sin aprobaciones, checks `ci` y `pr-title` requeridos, administradores incluidos, sin force push ni borrado.
- **Pendientes:** T0.2 (H1: grabar y reproducir el reloj).
- **Comandos ejecutados:**
  - `blood --version` → `blood 0.0.27 (#b574eb11, store vintage #b6a0044a)`.
  - `blood guide packages` → confirmados `name`, `version`, `entry`, `src`, `toolchain`.
  - `blood toolchain use 0.0.27` → `pinned toolchain 0.0.27 in .../package.blood`.
  - `blood test` → `ok listed=0 picked=1 executed=0 passed=1 failed=0 skipped=0 refused=0 cached=1`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
  - `gh api -X PATCH repos/veksir/bloodbox ...` → `allow_auto_merge=true`, `allow_squash_merge=true`, `allow_merge_commit=false`, `allow_rebase_merge=false`, `delete_branch_on_merge=true`.
  - `gh api -X PUT repos/veksir/bloodbox/branches/main/protection ...` → `strict=true`, `contexts=["ci","pr-title"]`, `required_approving_review_count=0`, `enforce_admins.enabled=true`, `allow_force_pushes.enabled=false`, `allow_deletions.enabled=false`.
  - `gh api repos/veksir/bloodbox/branches/main/protection --jq ...` → `{"approvals":0,"checks":["ci","pr-title"],"deletions":false,"enforce_admins":true,"force_push":false,"strict":true}`.
  - `gh api repos/veksir/bloodbox --jq ...` → `allow_auto_merge=true`, `allow_squash_merge=true`, `allow_merge_commit=false`, `allow_rebase_merge=false`, `delete_branch_on_merge=true`.
- **Incidencias:** ninguna; las tres verificaciones pasan.
