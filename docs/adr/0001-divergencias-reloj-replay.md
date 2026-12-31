# ADR 0001 — Divergencias del reloj en una capa sobre `std.sys.Clock`

- **Estado:** aceptado.
- **Fecha:** 2026-12-30.
- **Versión de Blood:** 0.0.27.

## Contexto

La hipótesis H1 mantiene `std.sys.Clock` como servicio de la aplicación y lo envuelve
con capas `bloodbox.record.Clock.Recording` y `bloodbox.replay.Clock.Replay`
(RF-01 y RF-04). RF-05 exige que una operación no grabada, una operación distinta
de la esperada o un evento sobrante produzcan una `Divergence` con número de
evento, operación esperada y operación obtenida.

El contrato de `std.sys.Clock` es:

```text
fn now() -> u64
fn wall() -> std.time.Timestamp
fn zone_offset(t: std.time.Timestamp) -> i64 fails { std.sys.IoError }
fn sleep(d: std.time.Duration)
```

`now`, `wall` y `sleep` no declaran `fails`. `blood guide effects` establece que
las operaciones de una capa «pueden estrechar u omitir el `fails` de la operación
del servicio, nunca ampliarlo». La prueba mínima con una capa que intenta
`fn now() -> u64 fails { Divergence }` confirma el rechazo:

```text
[check] rejected type_mismatch: now (bloodbox.record.FailingClock)
```

Por tanto, la capa de replay no puede propagar `Divergence` por el contrato de
`std.sys.Clock`. Tampoco puede llamar al reloj real ni devolver valores normales
sin marcar el fallo.

## Decisión

Se mantiene `std.sys.Clock` y se usa un estado compartido de reproducción:

1. La capa `bloodbox.replay.Clock.Replay` no declara `needs { std.sys.Clock }` ni
   llama al reloj real. Implementa explícitamente `now`, `wall`, `zone_offset` y
   `sleep`, sin `..`.
2. La cinta y el estado de replay viven en un `std.sync.Shared<std.sync.Mutex<...>>`.
   Ante una divergencia se anota en ese estado el número de evento (posición 1-based
   en la cinta), la operación esperada y la operación obtenida. Los campos usan
   `Option<ClockOp>`: una lectura extra tiene esperada `.None`, y un evento sin
   consumir tiene obtenida `.None`.
3. Solo se guarda la primera divergencia. Las llamadas posteriores no la
   sobrescriben ni consumen más eventos.
4. Una llamada divergida devuelve un valor marcador: `0u64` para `now`, época 0
   para `wall`, `0i64` para `zone_offset` y no espera en `sleep`. El marcador
   mantiene el tipo de `std.sys.Clock` mientras el estado registra el fallo.
5. La función que ejecuta la reproducción, `bloodbox.replay.finish`, revisa
   el estado al terminar. Si hay una divergencia registrada o quedan eventos sin
   consumir, falla con `bloodbox.core.Divergence`. Un resultado con divergencia
   nunca cuenta como correcto.
6. Tras la primera divergencia se permiten como máximo
   `bloodbox.replay.MAX_READS_AFTER_DIVERGENCE = 4` lecturas marcadoras. La
   siguiente lectura se detiene con `assert` para evitar bucles infinitos. El
   límite no se aplica a la llamada que descubre la divergencia.

## Alternativas descartadas

1. **Servicio de reloj propio de Bloodbox:** se descarta para esta tarea; la
   aplicación debe seguir usando `std.sys.Clock`.
2. **Añadir `fails { Divergence }` a la capa:** rechazado por Blood con
   `type_mismatch`; el `fails` a nivel de capa solo cubre pasos de construcción y
   produce `unhandled_failure` si se usa dentro de `now`.
3. **No devolver nada en la divergencia:** imposible en las firmas actuales de
   `std.sys.Clock`; la única salida sin valor sería terminar el proceso y no
   permitiría que `finish` informe la divergencia.
4. **Solo comprobar eventos sobrantes al terminar:** no detecta lecturas extra ni
   operaciones cambiadas en el momento en que ocurren.

## Consecuencias

- El replay puede detectar y reportar divergencias sin ampliar el contrato de
  `std.sys.Clock`, a cambio de que el llamador deba invocar
  `bloodbox.replay.finish` al terminar la reproducción.
- Los tests deben cubrir `now`, `wall`, `zone_offset` (valor y `IoError`), `sleep`
  sin espera, orden/mezcla de operaciones, lectura extra, evento sobrante, primera
  divergencia, valores marcadores y límite de lecturas posteriores.
- Si se supera el límite de lecturas posteriores, el `assert` detiene la ejecución
  antes de que la aplicación pueda entrar en un bucle infinito; el estado sigue
  conservando la primera divergencia.
- El generador de tests y la CLI de replay deberán usar `finish` para convertir el
  estado en un fallo `Divergence` y no aceptar resultados marcados como correctos.
