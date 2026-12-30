# Bloodbox

> Your production failure, turned into a test.

Bloodbox records a Blood server's interactions with the outside world, replays them without a network or real database, shrinks the recording to the smallest failing case, and generates a regression test.

**Status:** pre-alpha, in active design (phase 0). Do not use in production.

## The problem

Bugs that depend on time, a slow API, or concurrent requests are hard to reproduce.

## What it does

- Records clock reads, incoming and outgoing HTTP, and SQL queries.
- Replays a recording without network or database access.
- Reports divergences between the expected and observed event.
- Redacts sensitive data before writing a `.jsonl` tape.
- Shrinks a tape to the minimal failing case.
- Generates a regression test from a tape.
- Explores request orders and injected failures from fixed seeds.

## Installation

Requires Linux x86-64 (WSL on Windows) and Blood `0.0.27`.

```sh
blood toolchain use 0.0.27
blood test
blood check
blood lint
```

## Quick example (planned for v0.1)

```sh
bloodbox inspect tape.jsonl
bloodbox replay tape.jsonl
bloodbox shrink tape.jsonl -o reduced.jsonl
bloodbox gen reduced.jsonl -o regression_tests.blood
bloodbox explore tape.jsonl --seeds 10
```

## How it works

Bloodbox uses Blood's `needs`/`provide` services and wrapping layers around external dependencies (clock, HTTP, SQL). A recording layer calls the real service, redacts input and output, appends an event to a JSON Lines tape, and returns the original result to the caller. A replay layer later serves those events without touching the real world and reports any divergence.

## Limitations

- Pre-alpha; the Blood language and toolchain change without backward compatibility before 1.0.
- Records may still contain sensitive data despite redaction; use synthetic data.
- No web interface in v0.1; output is terminal based.
- No custom encryption in v0.1; Blood cryptography is not audited.

## Roadmap

- Phase 0: validation of clock, HTTP, SQL, and task-order interception.
- Phase 1: recording and replaying the clock and HTTP.
- Phase 2: SQL, redaction, and the double-charge demo.
- Phase 3: shrinking and test generation.
- Phase 4: exploration.
- Phase 5: v0.1.0 release.

See `docs/PROYECTO.md` for full requirements and design.

## License

MIT. See `LICENSE`.

---

# Bloodbox (Español)

> Tu fallo de producción, convertido en un test.

Bloodbox graba las interacciones de un servidor escrito en Blood con el exterior, las reproduce sin red ni base de datos real, reduce la grabación al mínimo que falla y genera un test de regresión.

**Estado:** pre-alpha, en diseño activo (fase 0). No usar en producción.

## Problema

Los fallos que dependen de la hora, de una API lenta o de peticiones simultáneas son difíciles de reproducir.

## Qué hace

- Graba lecturas del reloj, HTTP entrante y saliente y consultas SQL.
- Reproduce una grabación sin red ni base de datos.
- Señala divergencias entre el evento esperado y el observado.
- Oculta datos sensibles antes de escribir una cinta `.jsonl`.
- Reduce una cinta al caso mínimo que falla.
- Genera un test de regresión a partir de una cinta.
- Explora órdenes de peticiones y fallos inyectados con semillas fijas.

## Instalación

Requiere Linux x86-64 (WSL en Windows) y Blood `0.0.27`.

```sh
blood toolchain use 0.0.27
blood test
blood check
blood lint
```

## Límites

- Pre-alpha; el lenguaje y las herramientas de Blood cambian sin compatibilidad antes de 1.0.
- Las cintas pueden contener datos sensibles aunque se redacten; usa datos sintéticos.
- Sin interfaz web en la v0.1; la salida es por terminal.
- Sin cifrado propio en la v0.1; la criptografía de Blood no está auditada.

## Hoja de ruta

- Fase 0: validación de la intercepción de reloj, HTTP, SQL y orden de tareas.
- Fase 1: grabar y reproducir reloj y HTTP.
- Fase 2: SQL, redacción y demo del doble cobro.
- Fase 3: reducción y generación de tests.
- Fase 4: exploración.
- Fase 5: publicación de v0.1.0.

Consulta `docs/PROYECTO.md` para requisitos y diseño completos.

## Licencia

MIT. Ver `LICENSE`.
