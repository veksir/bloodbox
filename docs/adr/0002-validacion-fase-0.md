# ADR 0002 — Validación de la fase 0: resultados de H1–H4

- **Estado:** aceptado.
- **Fecha:** 2027-01-01.
- **Versión de Blood:** 0.0.27.

## Contexto

La fase 0 es la puerta de salida del proyecto: antes de construir las capas de
grabación y reproducción hay que validar con pruebas mínimas las hipótesis H1 a
H4 de `docs/PROYECTO.md`:

- **H1:** el reloj del sistema (`std.sys.Clock`) se puede envolver.
- **H2:** el cliente y el servidor HTTP se pueden interceptar.
- **H3:** las operaciones SQL (`sql.Db` sobre SQLite) se pueden interceptar.
- **H4:** el orden de tareas concurrentes se puede controlar con
  `std.tasks.Tasks.Deterministic`.

El criterio de salida exige que H1 y H2 funcionen; si no, se rediseña o se
abandona. H3 y H4 se validan para fijar el diseño de las fases siguientes.

## Resultados

### H1 — Reloj: confirmada

`std.sys.Clock` se envuelve con capas que implementan su contrato:

- `bloodbox.record.Clock.Recording` (`src/record/clock.blood`) registra
  explícitamente `now`, `wall`, `zone_offset` (valor y error `IoError`) y
  `sleep` en un `std.sync.Shared<std.sync.Mutex<bloodbox.core.ClockTape>>`, y
  delega en `std.sys.Clock`.
- `bloodbox.replay.Clock.Replay` (`src/replay/clock.blood`) implementa las cuatro
  operaciones sin `needs { std.sys.Clock }` ni `..`: consume los eventos en orden,
  guarda la primera divergencia en el estado compartido y devuelve valores
  marcadores. `bloodbox.replay.finish` convierte la divergencia o los eventos
  sobrantes en un fallo `bloodbox.core.Divergence`.

Evidencia: `src/record/clock_tests.blood` (1 test) y
`src/replay/clock_tests.blood` (5 tests) cubren grabación/reproducción en orden,
`wall`, `zone_offset` con valor y error, `sleep` sin espera, lectura extra,
operación distinta, evento sobrante, primera divergencia y el límite de 4
lecturas tras divergir.

Límite confirmado: las operaciones de `std.sys.Clock` no declaran `fails` y una
capa no puede ampliarlos; por eso la divergencia no viaja por el contrato del
reloj y el llamador debe invocar `finish`. Está detallado en el ADR 0001.

### H2 — HTTP: confirmada

Se añadió la dependencia oficial `http` (con sus `caps` y `grants` en
`package.blood` y `package.lock`) y dos capas en `src/record/http.blood`:

- `bloodbox.record.HttpClient.Recording` envuelve `http.Client`: registra la URL
  de `open`, delega en `http.Client.open` y reenvía el resto de operaciones con
  `..`.
- `bloodbox.record.HttpExchange.Recording` envuelve `http.Exchange`: registra la
  ruta de `handle`, delega `handle` y `routes`, y reenvía el resto con `..`.

Evidencia: `src/record/http_tests.blood` intercepta un `GET
https://example.test/orders` saliente sobre `http.Client.Stub` y un `GET /ping`
entrante sobre `PingApp` + `http.Exchange.FromApp` mediante
`http.call_exchange`, y comprueba respuestas y registros sin red real.

Límite actual: solo se registran URL y ruta. Método, cabeceras permitidas,
cuerpo, estado y emparejamiento por petición quedan para T1.3/T1.4.

### H3 — SQL: confirmada

Se añadieron las dependencias oficiales `sql` y `sql.sqlite` (con `caps` y el
`grant` a `bsqlite`) y la capa `bloodbox.record.SqlDb.Recording` en
`src/record/sql.blood`. La capa implementa explícitamente las operaciones
públicas de `sql.Db` y registra el SQL de `run` y de cada operación de
`run_batch` antes de delegar en el `sql.Db` interno.

Evidencia: `src/record/sql_tests.blood` usa `sql.sqlite.Memory` con
`std.sys.Clock.Fixed` y `std.sys.Random.Fixed`: crea la tabla `orders`, inserta
con `sql.exec` y consulta con `sql.scalar`, y comprueba que el log contiene el
`INSERT` y el `SELECT` en orden.

Límite actual: `exec_script`, transacciones y savepoints no registran SQL aún;
parámetros, filas, errores y redacción quedan para T2.1/T2.2.

### H4 — Tareas concurrentes: confirmada

`src/replay/tasks_tests.blood` usa `provide { std.tasks.Tasks.Deterministic }`
con `scope`, `fork` y esperas virtuales (`std.tasks.fiber_sleep`) para fijar el
intercalado de dos tareas:

- `virtual sleeps control the interleaving of two tasks`: las esperas virtuales
  producen `a1, b1, a2, b2, a3` en las 8 semillas.
- `virtual sleeps can force the opposite task order`: otros tiempos virtuales
  producen `b1, b2, b3, a1, a2` en las 8 semillas.
- `task order repeats with the same seed`: repetir el escenario tres veces da la
  misma secuencia.

Hallazgos:

- Con esperas virtuales el intercalado no depende de la semilla. Sin esperas, el
  orden de dos `fork` depende de la semilla (con la semilla 6 se observó `late`
  antes que `early`; con la semilla por defecto, al revés).
- `std.tasks.sleep` dentro de `fork` obliga a capturar `Cancelled` y dispara
  `empty_catch_swallow`; se usa el infalible `std.tasks.fiber_sleep`.
- Estos tests corren con el motor `vm`; `--engine native` los rechaza
  (`the test runs VM fibers (Tasks.Deterministic or SimClock)`).

## Decisión

H1, H2, H3 y H4 quedan confirmadas y el proyecto supera la puerta de salida de
la fase 0. Se continúa con la arquitectura de capas envolventes sobre los
servicios estándar (`std.sys.Clock`, `http.Client`, `http.Exchange`, `sql.Db`) y
con `std.tasks.Tasks.Deterministic` para controlar el orden de tareas.

Reglas de diseño que se mantienen para las fases siguientes:

1. El estado compartido de las capas vive en
   `std.sync.Shared<std.sync.Mutex<...>>`, porque una capa no puede capturar
   préstamos `mut`.
2. La grabación no sustituye a los servicios estándar; solo los envuelve y
   registra, y el replay no llama al servicio real.
3. Los tests no usan red ni recursos reales: `std.sys.Clock.Test/Fixed`,
   `http.Client.Stub`, `http.Exchange.FromApp`, `sql.sqlite.Memory`,
   `std.sys.Random.Fixed` y `std.tasks.Tasks.Deterministic`.
4. La fase 1 empieza por T1.1 (tipos y cinta) y sigue con T1.2–T1.5.

## Alternativas descartadas

1. **Servicios propios de Bloodbox para reloj, HTTP y SQL:** innecesario tras
   confirmar que las capas envuelven los servicios estándar sin modificarlos; se
   mantiene `std.sys.Clock` como servicio (ADR 0001).
2. **Reloj real o esperas reales en replay/exploración:** no son deterministas;
   se descartan frente a `std.sys.Clock.Fixed` y `Tasks.Deterministic`.
3. **Depender de la semilla para controlar el orden de tareas:** no permite fijar
   el intercalado; se controla con `fiber_sleep` virtuales.
4. **Ampliar el `fails` de las operaciones del reloj en la capa:** rechazado por
   Blood con `type_mismatch` (ADR 0001).

## Consecuencias

- La fase 0 se cierra con H1–H4 confirmadas; el siguiente trabajo es T1.1.
- Deuda técnica conocida que se debe resolver en tareas posteriores:
  - H1: el llamador del replay debe llamar a `bloodbox.replay.finish`; tras la
    primera divergencia se permite un máximo de 4 lecturas marcadoras.
  - H2: las capas HTTP solo registran URL y ruta; faltan método, cabeceras
    permitidas, cuerpo, estado y errores (T1.3/T1.4).
  - H3: `SqlDb.Recording` solo registra SQL de `run` y `run_batch`; faltan
    `exec_script`, transacciones, savepoints, parámetros, resultados y redacción
    (T2.1/T2.2).
  - H4: los tests de tareas deterministas exigen el motor `vm` y esperas
    virtuales explícitas para fijar el intercalado.
- `package.blood` y `package.lock` fijan las dependencias oficiales `http`,
  `sql` y `sql.sqlite` (más transitivas) necesarias para validar H2 y H3.
