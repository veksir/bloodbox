# Estado

## T0.1 — Repo y proyecto Blood

- **Tarea:** T0.1 Repo, `blood new`, versión fijada con `blood toolchain use`, archivos de las secciones 13 y 14.
- **Rama:** `spike/t0-1-setup` (sin push).
- **Resultado:** completada.
  - Proyecto generado con `blood new` en `/tmp/bloodbox_new` y adaptado en la raíz con `package.blood` (`version: "0.0.1"`, `src: "src"`, `entry: "bloodbox.main"`).
  - Versión fijada con `blood toolchain use 0.0.27` (`toolchain: "0.0.27"`).
  - `src/main.blood` conserva el test de humo generado; `src/` contiene los directorios lógicos de módulos, `demo/`, `tests/fixtures/` y `docs/adr/`.
  - Añadidos `AGENTS.md`, `opencode.json`, `.opencode/commands/*`, `.github/workflows/*`, plantillas de issue/PR, `dependabot.yml`, `.gitignore`, `.gitattributes`, `.editorconfig` y documentos públicos (`README.md` ES/EN, `LICENSE` MIT, `CHANGELOG.md`, `CONTRIBUTING.md`, `SECURITY.md`).
- **Pendientes:** T0.2 (H1: grabar y reproducir el reloj).
- **Comandos ejecutados:**
  - `blood --version` → `blood 0.0.27 (#b574eb11, store vintage #b6a0044a)`.
  - `blood guide packages` → confirmados `name`, `version`, `entry`, `src`, `toolchain`.
  - `blood toolchain use 0.0.27` → `pinned toolchain 0.0.27 in .../package.blood`.
  - `blood test` → `ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
- **Incidencias:** ninguna; las tres verificaciones pasan.
