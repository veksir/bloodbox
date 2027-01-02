# ADR 0003 — Sesión única de cinta para todos los servicios

- **Estado:** aceptado.
- **Fecha:** 2027-01-01.
- **Versión de Blood:** 0.0.27.

## Contexto

La auditoría de la fase 1 (issue #15, punto 1) detectó que `ClockTape` y
`HttpTape` envolvían cada uno su propia `Tape`. Al grabar con dos cintas no
quedaba un orden global (`seq`) entre reloj y HTTP. Al reproducir una cinta con
eventos intercalados, `Clock.Replay` trataba el siguiente evento ajeno como una
divergencia y `HttpDivergence` era un tipo distinto de `Divergence`.

La sección 5.3 de `docs/PROYECTO.md` pide emparejar por
`(req, kind, op, in)` y la sección 5.1 define una sola cinta por grabación.

## Decisión

1. `bloodbox.core.Session` agrupa una única `Tape` y el estado de reproducción
   compartido: `next_clock`, `next_http_in`, `next_http_out`, `divergence` y
   `calls_after_divergence`.
2. Todas las capas de grabación reciben
   `std.sync.Shared<std.sync.Mutex<bloodbox.core.Session>>` y añaden eventos con
   `seq = tape.events.len() + 1`. El helper `append_session_event` vive en
   `bloodbox.record` para que el `seq` sea global entre servicios.
3. Cada capa de reproducción avanza solo su cursor y se salta los eventos de
   otros servicios. El reloj busca el siguiente evento de reloj; HTTP entrante y
   saliente usan sus propios cursores.
4. Hay un único `bloodbox.core.Divergence { event, expected, obtained }`, con
   `expected` y `obtained` como texto de operación o de entrada codificada.
   Solo se conserva la primera divergencia entre todos los servicios y se
   mantiene el límite compartido de `MAX_CALLS_AFTER_DIVERGENCE = 4` llamadas
   marcadoras antes de detenerse con `assert`.
5. `finish` revisa todos los eventos de la cinta y falla con la primera
   `Divergence` si queda algún evento sin consumir por su servicio.

Esta decisión sustituye el diseño de estado y de divergencias descrito en el
ADR 0001; siguen vigentes los marcadores de replay y la necesidad de llamar a
`finish` al terminar.

## Alternativas descartadas

1. **Mantener una cinta por servicio y fusionarlas después:** no da un `seq`
   global fiable sin una segunda pasada y complica el replay.
2. **Un único cursor global para todos los servicios:** obliga a reproducir en
   el mismo orden relativo entre servicios y produce divergencias falsas cuando
   dos peticiones concurrentes se reordenan.
3. **Mantener `Divergence` y `HttpDivergence` separados:** incumple el criterio
   de una sola divergencia para todos los servicios.

## Consecuencias

- Grabar reloj y HTTP con la misma sesión produce una cinta con `seq` global.
- Reproducir tolera eventos intercalados de otros servicios siempre que se
  respete el orden interno de cada uno.
- Los tests de reloj y HTTP usan los campos unificados de `Session`; las
  divergencias esperadas se comparan como texto (`"now"`, `"wall"`, etc.).
- Al añadir SQL a la cinta (T2.1) habrá que añadir su cursor a `Session` y su
  caso en `event_consumed`; hasta entonces los eventos SQL sin consumir se
  detectan en `finish`.
