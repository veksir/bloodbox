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

## Auto-merge de Dependabot

- **Tarea:** fusionar el PR de Dependabot de `actions/checkout` si los checks siguen en verde; añadir un workflow que active auto-merge solo en actualizaciones `minor` y `patch`.
- **Rama:** `ci/dependabot-auto-merge`.
- **Resultado:** completada.
  - PR #2 (`chore(deps): bump actions/checkout from 4 to 7`) fusionado con `ci` y `pr-title` en verde.
  - Añadido `.github/workflows/dependabot-auto-merge.yml`: usa `dependabot/fetch-metadata` y activa `gh pr merge --auto --squash --delete-branch` solo para `version-update:semver-minor` y `version-update:semver-patch`; las actualizaciones `major` no se fusionan automáticamente.
  - Workflow documentado en la sección 13 de `docs/PROYECTO.md`.
- **Pendientes:** las actualizaciones mayores de Dependabot requieren revisión manual; T0.2 (H1: grabar y reproducir el reloj).
- **Comandos ejecutados:**
  - `gh pr view 2 ...` → `ci` y `pr-title` en `SUCCESS`, `mergeStateStatus=CLEAN`.
  - `gh pr merge 2 --auto --squash --delete-branch` → PR #2 fusionado y `main` local actualizada.
  - `blood test` → `ok listed=0 picked=1 executed=0 passed=1 failed=0 skipped=0 refused=0 cached=1`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
- **Incidencias:** ninguna.

## T0.2 — H1: grabar y reproducir el reloj

- **Tarea:** T0.2 H1: validar que `std.sys.Clock` se puede envolver para grabar y reproducir lecturas.
- **Rama:** `spike/t0-2-clock` (PR #4).
- **Resultado:** completada.
  - Añadida la capa `bloodbox.record.Clock.Recording` en `src/record/clock.blood`: graba cada lectura de `now()` en un `std.sync.Shared<std.sync.Mutex<Vec<u64>>>` y delega el resto de operaciones con `..`.
  - Añadida la capa `bloodbox.replay.Clock.Replay` en `src/replay/clock.blood`: devuelve las lecturas grabadas en orden FIFO y delega el resto de operaciones.
  - Añadido el test de integración en `src/record/clock_tests.blood`: graba tres lecturas con `std.sys.Clock.Test` (incluyendo avance mediante `std.time.sleep`), las reproduce con `std.sys.Clock.Fixed` y comprueba que la cola queda vacía.
  - Verificado que `provide` acepta capas parametrizadas con estado lineal `move` y lo libera automáticamente al salir del bloque.
- **Pendientes:** T0.3 (H2: interceptar una petición HTTP saliente y una entrante).
- **Comandos ejecutados:**
  - `blood test` → `ok listed=0 picked=2 executed=1 passed=2 failed=0 skipped=0 refused=0 cached=1`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
- **Incidencias:** ninguna; la sintaxis de `provide` con capa parametrizada se validó compilando y ejecutando el test.

## T0.2 — Corrección del reloj: grabación completa y divergencias

- **Tarea:** revisar los tests de T0.2 y corregir grabación/reproducción del reloj con sus divergencias.
- **Rama:** `fix/t0-2-clock`.
- **Resultado:** completada.
  - Se mantiene `std.sys.Clock` como servicio; se descarta un reloj propio de Bloodbox.
  - Decisión aceptada en `docs/adr/0001-divergencias-reloj-replay.md`: el replay no usa el reloj real, guarda la primera divergencia en estado compartido y devuelve marcadores (`0u64`, `TimeStamp { ns: 0 }`, `0i64`, `sleep` sin espera); `finish` comprueba divergencia y eventos sin consumir y falla con `bloodbox.core.Divergence`; tras la divergencia se permiten 4 lecturas y la 5.ª dispara `assert`.
  - Añadido `src/core/clock.blood` con `ClockOp`, `ClockEvent`, `Divergence` y `ClockTape`.
  - `src/record/clock.blood` graba explícitamente `now`, `wall`, `zone_offset` (valor e `IoError`) y `sleep`, sin `..`.
  - `src/replay/clock.blood` implementa explícitamente las cuatro operaciones sin `needs` ni `..`, con estado `Shared<Mutex<ClockTape>>`, primera divergencia, marcadores, límite de lecturas y `finish`.
  - Tests: `src/record/clock_tests.blood` conserva y amplía la grabación/reproducción; `src/replay/clock_tests.blood` cubre `wall`, `zone_offset` con valor y error, `sleep` sin espera, `now`, orden/mezcla, lectura extra, operación distinta, evento sobrante, primera divergencia y límite de 4 lecturas marcadoras.
- **Pendientes:** fusionada en `main` mediante PR #5 (`a891238`); T0.3 (H2: interceptar HTTP saliente y entrante) en `spike/t0-3-http`.
- **Comandos ejecutados:**
  - `blood test` → `ok listed=0 picked=7 executed=6 passed=7 failed=0 skipped=0 refused=0 cached=1`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
  - Pruebas de sondeo: capa con `fails { Divergence }` → `rejected type_mismatch`; `fails` en capa → `rejected unhandled_failure`; prueba previa de `sleep_in_test`/`unwired_export` eliminada al marcar helpers `priv fn` y centralizar la llamada de `sleep` en tests.
- **Incidencias:** Blood no permite ampliar `fails` en las operaciones del reloj; se resolvió con el estado compartido y `finish` del ADR 0001. `std.test.expect_trap` requiere `std.test.TrapChild` (capacidad `.Ffi` no declarada); no se añadió FFI sin ADR. El límite de 4 lecturas se comprueba en el test de marcadores.
## T0.3 — H2: interceptar HTTP saliente y entrante

- **Tarea:** T0.3 H2: validar que una petición HTTP saliente y una entrante se pueden interceptar con capas.
- **Rama:** `spike/t0-3-http`.
- **Resultado:** completada.
  - Añadida la dependencia oficial `http` (`source: .Blood`) con `caps` y `grants` requeridos por `blood pkg add --dry-run`; `package.lock` fija `http` y sus dependencias (`html`, `schedule`, `tls`, `tls.io`).
  - Añadida la capa `bloodbox.record.HttpClient.Recording` en `src/record/http.blood`: registra la URL de cada `http.Client.open` y delega el resto de operaciones con `..`.
  - Añadida la capa `bloodbox.record.HttpExchange.Recording` en `src/record/http.blood`: registra la ruta de cada `http.Exchange.handle` y delega `routes` y el resto de operaciones con `..`.
  - Añadido el test de integración en `src/record/http_tests.blood`: intercepta un `GET https://example.test/orders` saliente sobre `http.Client.Stub` y un `GET /ping` entrante sobre `PingApp` + `http.Exchange.FromApp` mediante `http.call_exchange`; comprueba respuestas y registros sin red real.
  - Rebasada sobre `main` (`a891238`) con la corrección del reloj de T0.2.
- **Pendientes:** fusionada en `main` mediante PR #6 (`7f8178f`); T0.4 (H3: interceptar una consulta SQLite) en `spike/t0-4-sql`.
- **Comandos ejecutados:**
  - `blood pkg lock` → `pkg: 5 verified dependencies`.
  - `blood test` → `ok listed=0 picked=8 executed=7 passed=8 failed=0 skipped=0 refused=0 cached=1`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
- **Incidencias:** ninguna; H2 confirmada con capas envolventes sobre `http.Client` y `http.Exchange`.

## T0.4 — H3: interceptar una consulta SQLite

- **Tarea:** T0.4 H3: validar que una consulta SQLite se puede interceptar con una capa envolvente.
- **Rama:** `spike/t0-4-sql`.
- **Resultado:** completada.
  - Añadidas las dependencias oficiales `sql` (`caps: [.Clock]`) y `sql.sqlite` (`caps: [.Clock, .Fs, .Random, .Stdio]`) y el `grant` de `sql.sqlite` a `bsqlite`; `package.lock` actualizado.
  - Añadida la capa `bloodbox.record.SqlDb.Recording` en `src/record/sql.blood`: `move log: std.sync.Shared<std.sync.Mutex<Vec<str>>>`, implementa explícitamente las operaciones públicas de `sql.Db` reenviando al `sql.Db` interno; registra el SQL de `run` y de cada operación de `run_batch`.
  - Añadido el test de integración en `src/record/sql_tests.blood`: sobre `sql.sqlite.Memory` (con `std.sys.Clock.Fixed` y `std.sys.Random.Fixed`) crea la tabla `orders`, inserta con `sql.exec`, consulta con `sql.scalar` y comprueba que el log contiene el INSERT y el SELECT en orden.
  - `handle` de `Shared` se crea dentro del `provide { sql.sqlite.Memory }` (después de construir la capa fallible) y se mueve a `Recording`; `log` se libera con `defer`.
- **Pendientes:** fusionar el PR de esta rama; T0.5 (H4: controlar el orden de dos tareas); T0.6 (ADR con resultados de H1-H4).
- **Comandos ejecutados:**
  - `blood check src/record/sql.blood` → `ok: check`.
  - `blood pkg lock` → `pkg: 8 verified dependencies`.
  - `blood test --dev -k "SQLite queries and statements are recorded"` → `ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0`.
  - `blood test` → `ok listed=0 picked=9 executed=8 passed=9 failed=0 skipped=0 refused=0 cached=1`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
- **Incidencias:** `[access] rejected linear_not_consumed: linear value `handle` must be consumed before scope exit` cuando `Shared.share(log)` se hacía antes de un `provide` con una capa fallible (`sql.sqlite.Memory`); se resolvió creando el `handle` dentro del `provide` de `Memory` y moviéndolo a `Recording` en el `provide` interno. `blood check src/record/sql_tests.blood` se colgó >120 s; `blood test` con `--dev` y luego normal funcionó. La capa `sql` directa no puede llevar `grant` desde `sql.sqlite` (`pkg: `sql` exceeds its package.blood edge`); se dejó solo el grant existente a `bsqlite`.

## T0.5 — H4: controlar el orden de dos tareas

- **Tarea:** T0.5 H4: validar que el orden de dos tareas concurrentes se puede controlar con `std.tasks.Tasks.Deterministic`.
- **Rama:** `spike/t0-5-tasks` (PR pendiente de fusión).
- **Resultado:** completada.
  - Añadido `src/replay/tasks_tests.blood` con tres tests con semilla (8 semillas cada uno) sobre `provide { std.tasks.Tasks.Deterministic }` y `scope`/`fork`:
    - `virtual sleeps control the interleaving of two tasks`: dos tareas con esperas virtuales (`std.tasks.fiber_sleep`) producen el orden `a1, b1, a2, b2, a3` en las 8 semillas.
    - `virtual sleeps can force the opposite task order`: otros tiempos virtuales fuerzan `b1, b2, b3, a1, a2` en las 8 semillas.
    - `task order repeats with the same seed`: repetir el escenario tres veces dentro del test da la misma secuencia.
  - Los sleeps virtuales permiten fijar el intercalado con independencia de la semilla; sin sleeps, el orden de dos `fork` depende de la semilla (con semilla 6 se observó `late` antes que `early`, con semilla por defecto `early` antes que `late`).
  - Los tests usan `std.tasks.fiber_sleep` (infalible); `std.tasks.sleep` dentro de `fork` obliga a capturar `Cancelled` y dispara `empty_catch_swallow`.
  - El snapshot del log se copia fuera de `with_mutex` con un helper para evitar `conditional_assert` en asserts dentro de closures.
- **Pendientes:** fusionar el PR de esta rama; T0.6 (ADR con resultados de H1-H4).
- **Comandos ejecutados:**
  - `blood test` → `ok listed=0 picked=12 executed=11 passed=12 failed=0 skipped=0 refused=0 cached=1` (los tres tests nuevos corren en `vm` con `cases=8`).
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
  - `blood test --engine native` en un spike temporal → `refused ... the test runs VM fibers (Tasks.Deterministic or SimClock) ... use --engine vm`; el motor por defecto ejecuta los tests en `vm`.
- **Incidencias:** ninguna en el repo; en el spike temporal se comprobaron el rechazo de `--engine native` para estos tests y la dependencia del orden sin sleeps respecto a la semilla.

## T0.6 — ADR con resultados de H1–H4

- **Tarea:** T0.6 ADR con resultados de la validación de H1–H4.
- **Rama:** `docs/t0-6-adr` (commit local, pendiente de publicar).
- **Resultado:** completada.
  - Añadido `docs/adr/0002-validacion-fase-0.md`: H1–H4 confirmadas con sus evidencias (tests y módulos), decisión de continuar con capas sobre servicios estándar, alternativas descartadas, consecuencias y deuda técnica por resolver en fases posteriores.
  - Fase 0 marcada como completada en `docs/PROYECTO.md` (T0.1–T0.6).
  - H1 y H2 cumplen la puerta de salida; el proyecto pasa a la Fase 1.
- **Pendientes:** publicar la rama `docs/t0-6-adr`; T1.1 (tipos y cinta).
- **Comandos ejecutados:**
  - `git switch -c docs/t0-6-adr` → rama creada.
  - `blood test` → `ok listed=0 picked=12 executed=11 passed=12 failed=0 skipped=0 refused=0 cached=1`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
- **Incidencias:** ninguna.

## T1.1 — Tipos y cinta

- **Tarea:** T1.1 Tipos y cinta (formato JSON Lines de la sección 5.1).
- **Rama:** `feat/t1-1-tape` (fusionada en `main` mediante PR #10).
- **Resultado:** completada.
  - Añadido `src/core/tape.blood`: `TAPE_VERSION = 1`, `EventKind` (`http.in`, `http.out`, `clock.now`, `sql.query`, `sql.exec`), `TapeHeader`, `TapeEvent`, `Tape`, `TapeError` y codificación/decodificación JSON Lines.
  - `decode_tape` valida la cabecera primero, rechaza versiones distintas de 1, JSON mal formado (con número de línea y `std.json.Bad`), líneas vacías, eventos con `kind` desconocido y `seq` no contiguo empezando en 1 (huecos, duplicados o fuera de orden).
  - `in`, `out` y `err` se representan con `std.json.Value` para conservar cualquier JSON estructurado (incluidos `null`, objetos y arrays) y su orden de claves; los errores tipados de cada servicio se serializarán en tareas posteriores.
  - Añadido `src/core/tape_tests.blood` con 6 tests: ida y vuelta y formato exacto de los ejemplos de la sección 5.1, cinta solo con cabecera, versión desconocida, huecos/duplicados/fuera de orden de `seq`, cinta vacía o corrupta (JSON inválido, campos ausentes, `kind` desconocido, línea en blanco) y nombres de cable de todos los `EventKind`.
  - Las funciones de codificación/decodificación quedan `priv` en `bloodbox.core` hasta que una capa de producción las use (`unwired_export`); los tipos y `TAPE_VERSION` son `pub`.
- **Pendientes:** T1.2 (capa de reloj). `docs/t0-6-adr` (PR #9) y esta rama quedaron publicadas.
- **Comandos ejecutados:**
  - `blood test` → `ok listed=0 picked=18 executed=11 passed=18 failed=0 skipped=0 refused=0 cached=7`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
- **Incidencias:** `blood lint` avisó `unwired_export` de `encode_tape`/`decode_tape` y después de `encode_header`/`encode_event`; se resolvió dejando las funciones `priv` hasta que se conecten a una ruta de producción. Los tests de `bloodbox.core` acceden a ellas por estar en el mismo namespace.

## T1.2 — Capa de reloj sobre la cinta

- **Tarea:** T1.2 Capa de reloj: grabar y reproducir las operaciones de `std.sys.Clock` dentro de la cinta JSON Lines.
- **Rama:** `feat/t1-2-clock` (pendiente de publicar).
- **Resultado:** completada.
  - `EventKind` incluye `clock.now`, `clock.wall`, `clock.zone_offset` y `clock.sleep`; `ClockTape` envuelve una `Tape` completa y conserva `next`, primera divergencia y lecturas tras divergencia.
  - `bloodbox.record.Clock.Recording` recibe `(tape, req, parent)`, añade un `TapeEvent` por lectura con `seq` consecutivo y serializa `std.sys.IoError` como objeto JSON con `kind`, `path` y `code` cuando aplica.
  - `bloodbox.replay.Clock.Replay` consume `tape.events`, mantiene la lógica del ADR 0001 (marcadores tras divergencia, límite de 4 lecturas, `finish`) y reconstruye `std.sys.IoError` desde `err`.
  - Adaptados `src/record/clock_tests.blood` y `src/replay/clock_tests.blood` al nuevo estado de cinta; añadidos en `src/core/clock_tape_tests.blood` los tests de ida y vuelta por `encode_tape`/`decode_tape` (incluido `IoError` con `Other { code }`) y de secuencia con `req` y `parent`.
  - Los helpers de serialización de errores de I/O quedan `priv` dentro de `bloodbox.record` y `bloodbox.replay` para no exportar funciones sin ruta de producción (`unwired_export`).
- **Pendientes:** T1.3 (HTTP); publicar la rama `feat/t1-2-clock`.
- **Comandos ejecutados:**
  - `blood test` → `ok listed=0 picked=20 executed=13 passed=20 failed=0 skipped=0 refused=0 cached=7`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
- **Incidencias:** `blood lint` avisó `unwired_export` de `append_event`, `encode_io_error` y `decode_io_error` porque solo los alcanzaban capas usadas en tests; se movieron como helpers `priv` a los módulos `record`/`replay` y se eliminó `append_event` de `core`.

## Proceso de publicación — descripción obligatoria en los PR

- **Tarea:** corregir el flujo de publicación para exigir descripción en cada PR.
- **Rama:** `docs/repo-pr-description`.
- **Resultado:** completada.
  - `.opencode/commands/publicar.md` exige ahora título Conventional Commits y descripción completa con la plantilla de `.github/pull_request_template.md`; prohíbe `--fill` y el cuerpo vacío, e indica usar `--body` o `--body-file` y revisar PR existentes.
  - Se añadieron descripciones a los PR ya fusionados #9, #10 y #11 mediante `gh api --method PATCH repos/veksir/bloodbox/pulls/<n> -F body=@...`, ya que `gh pr edit` falla por la retirada de Projects clásico en la versión instalada de `gh`.
- **Pendientes:** T1.3 (HTTP).
- **Comandos ejecutados:**
  - `gh api --method PATCH repos/veksir/bloodbox/pulls/{9,10,11} -F body=@/tmp/prN-body.md` → descripciones actualizadas.
  - `blood test` → `ok listed=0 picked=20 executed=13 passed=20 failed=0 skipped=0 refused=0 cached=7`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
- **Incidencias:** `gh pr edit` falla con GraphQL Projects clásico retirado; se usó la API REST mediante `gh api`.

## T1.3 — Capa HTTP sobre la cinta

- **Tarea:** T1.3 HTTP: grabar y reproducir tráfico HTTP entrante (`http.in`) y saliente (`http.out`) en la cinta JSON Lines, sin red real en reproducción.
- **Rama:** `feat/t1-3-http` (fusionada en `main` mediante PR #13, `44fd81b`).
- **Resultado:** completada.
  - Añadido `src/core/http.blood`: `HttpDivergence` (`event`, `expected`, `obtained`) y `HttpTape` con la `Tape`, cursores independientes `next_in` y `next_out`, primera divergencia y `calls_after_divergence`.
  - Reescrito `src/record/http.blood`: eliminadas las capas de spike basadas en `Vec<str>`.
    - `HttpClient.Recording` llama al `http.Client` real, drena el cuerpo de la respuesta con un `BodyPool` propio, registra `http.out` con `op = "MÉTODO url"`, cabeceras y cuerpo de entrada, estado/cabeceras/cuerpo de salida, y registra también los errores de cliente.
    - `HttpExchange.Recording` delega `routes` y `handle`, registra `http.in` con método/ruta, cabeceras y cuerpo de entrada y la respuesta (`status`, `content_type`, `headers`, `body`); los resultados que no son `Reply` se conservan y se registran con salida nula.
  - Añadido `src/replay/http.blood`:
    - `HttpClient.Replay` empareja eventos `http.out` por `op` y `in`, reproduce la respuesta o el error grabados sin `http.Client` interno y sirve el cuerpo desde su propio `BodyPool`; devuelve un marcador (`status` 0) tras divergencia.
    - `HttpExchange.Replay` declara las rutas deducidas de los eventos `http.in`, responde con la respuesta grabada sin ejecutar la app y devuelve un marcador (`status` 500, estado válido en el cable) tras divergencia.
    - `consume_event`, `finish_http` y la lógica de primera divergencia/4 llamadas tras divergencia siguen el patrón del ADR 0001.
  - Tests añadidos: `src/core/http_tape_tests.blood` (ida y vuelta JSON Lines de `http.out`), `src/record/http_tests.blood` (grabación de cliente y exchange, cuerpo y cabeceras, replay de saliente y entrante) y `src/replay/http_tests.blood` (divergencia por llamada extra o petición distinta, evento sin consumir, error de cliente grabado, cursores independientes para `http.in`/`http.out`).
  - Todos los tests HTTP usan `http.Client.Stub` y `http.TestReq`/`call_exchange`; no hay red real ni secretos.
- **Pendientes:** T1.4 (divergencias).
- **Comandos ejecutados:**
  - `blood test` → `ok listed=0 picked=29 executed=22 passed=29 failed=0 skipped=0 refused=0 cached=7`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
- **Incidencias:** se resolvieron errores de compilación de Blood durante el desarrollo (orden `needs`/`fails`, nombres duplicados en `bloodbox.replay`, parámetros `mut` en closures, préstamos y movimiento de `BodyHandle`); los helpers quedan `priv` y las capas compilan sin avisos. `http.Exchange` normaliza estados fuera de `100..=599` a `500`, por lo que el marcador de replay entrante usa `500` explícitamente.

## Revisión del README

- **Tarea:** revisar `README.md`, actualizarlo al estado real del proyecto y mantenerlo organizado.
- **Rama:** `docs/readme-update` (pendiente de publicar).
- **Resultado:** completada.
  - Estado actualizado: fase 0 completada y fase 1 en curso (cinta JSON Lines, reloj y HTTP grabados/reproducidos; T1.4 y T1.5 pendientes).
  - Separadas las capacidades en «Available today»/«Planned for v0.1» (y sus equivalentes en español) para distinguir lo implementado de lo planificado.
  - Aclarado que la CLI `bloodbox` no existe todavía, que la redacción aún no está implementada y que los cuerpos HTTP binarios/no UTF-8 y los resultados HTTP de streaming/upgrade/abort no se reproducen todavía.
  - Completadas las secciones en español que faltaban (ejemplo rápido y cómo funciona) y alineadas con la versión inglesa.
  - Actualizada la hoja de ruta con el estado de cada fase y añadidas referencias a `docs/PROYECTO.md` y `docs/ESTADO.md`.
  - Corregido en la entrada T1.3 el estado de la rama `feat/t1-3-http`, ya fusionada en `main` mediante PR #13.
- **Pendientes:** T1.4 (divergencias); publicar la rama `docs/readme-update`.
- **Comandos ejecutados:**
  - `blood test` → `ok listed=0 picked=29 executed=22 passed=29 failed=0 skipped=0 refused=0 cached=7`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
  - `git diff --check` → sin salida (sin problemas de espacios).
- **Incidencias:** ninguna.

## Issue #15.1 — Cinta única y divergencia compartida

- **Tarea:** resolver el punto 1 del issue #15: una sola sesión compartida por todas las capas, con `seq` global, cada servicio consumiendo solo sus eventos y una única `Divergence`.
- **Rama:** `fix/issue-15-1-single-tape` (PR de esta tarea).
- **Resultado:** completada.
  - Añadido `src/core/session.blood` con `Session` (`tape`, `next_clock`, `next_http_in`, `next_http_out`, `divergence` y `calls_after_divergence`) y una única `Divergence { event, expected, obtained: Option<str> }`; eliminados `ClockTape`, `HttpTape`, `HttpDivergence` y `ClockOp`.
  - Añadido `src/record/session.blood` con `append_session_event`: todas las capas de grabación de reloj y HTTP escriben en la misma `Session` con `seq` global.
  - Adaptadas las capas `record` y `replay` de reloj y HTTP a `Shared<Mutex<Session>>`; cada replay avanza su cursor y se salta eventos de otros servicios. `src/replay/session.blood` centraliza `record_divergence`, `diverged`, `event_consumed` y `finish` (comprueba todos los eventos sin consumir).
  - Tests: regresión previa que fallaba con un evento HTTP intercalado en `clock_tests.blood`; nuevo `src/core/session_tests.blood` graba reloj, HTTP saliente, HTTP entrante y reloj en una sola cinta, la codifica con `encode_tape`, la decodifica con `decode_tape`, la reproduce y comprueba cursores; nuevo `src/replay/session_tests.blood` comprueba que reloj y HTTP comparten la primera divergencia. Adaptados los tests existentes a `Session` y a la divergencia unificada.
  - Documentado el diseño en `docs/adr/0003-sesion-unica-cinta.md`.
- **Pendientes:** puntos 2 a 7 del issue #15, en orden.
- **Comandos ejecutados:**
  - Test de regresión inicial `blood test -k "clock replay skips non-clock events on a mixed tape"` → falla con `0 != 100` antes de la implementación.
  - `blood test` → `ok listed=0 picked=32 executed=25 passed=32 failed=0 skipped=0 refused=0 cached=7`.
  - `blood check` → `ok: check`.
  - `blood lint` → `ok: 0 lint findings`.
- **Incidencias:** `blood lint` avisó `unwired_export` de `finish` al hacerlo `pub` en `src/replay/session.blood`; se dejó `priv` (accesible desde tests del mismo namespace) hasta que exista una ruta de producción que lo use.
