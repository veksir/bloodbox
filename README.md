# Bloodbox

> Your production failure, turned into a test.

Bloodbox records a Blood server's interactions with the outside world, replays them without a network or real database, shrinks the recording to the smallest failing case, and generates a regression test.

**Status:** pre-alpha, in active development. Phase 0 (interception validation) is complete; Phase 1 (JSON Lines tape and clock/HTTP record-replay layers) is in progress. Do not use in production.

## The problem

Bugs that depend on time, a slow API, or concurrent requests are hard to reproduce.

## What it does

### Available today

- Encodes and validates JSON Lines tapes (`v1`) with contiguous sequence numbers.
- Records and replays `std.sys.Clock` reads (`now`, `wall`, `zone_offset`) and `sleep` on the tape.
- Records and replays incoming (`http.in`) and outgoing (`http.out`) HTTP events, including headers, bodies, status codes, and recorded client errors.
- Detects replay divergences (extra calls, different operations or inputs, unconsumed events) and stores the first divergence in the replay state.

### Planned for v0.1

- Records SQL queries and SQLite statements on the tape.
- Redacts sensitive data before writing a `.jsonl` tape.
- Shrinks a tape to the minimal failing case.
- Generates a regression test from a tape.
- Explores request orders and injected failures from fixed seeds.
- Provides the `bloodbox` CLI.

## Installation

Requires Linux x86-64 (WSL on Windows) and Blood `0.0.27`.

```sh
git clone https://github.com/veksir/bloodbox.git
cd bloodbox
blood toolchain use 0.0.27
blood test
blood check
blood lint
```

## Quick example (planned for v0.1)

The `bloodbox` CLI is not implemented yet. These are the planned commands:

```sh
bloodbox inspect tape.jsonl
bloodbox replay tape.jsonl
bloodbox shrink tape.jsonl -o reduced.jsonl
bloodbox gen reduced.jsonl -o regression_tests.blood
bloodbox explore tape.jsonl --seeds 10
```

## How it works

Bloodbox uses Blood's `needs`/`provide` services and wrapping layers around external dependencies (clock, HTTP, SQL). Currently, a recording layer calls the real service, appends an event to a JSON Lines tape, and returns the original result to the caller; a replay layer later serves those events without touching the real world and records any divergence. Redaction (Phase 2) will run between the real service call and writing the event to the tape.

Events are stored one per line in a `.jsonl` tape with a header and a contiguous `seq` number. Clock and HTTP events (`clock.now`, `clock.wall`, `clock.zone_offset`, `clock.sleep`, `http.in`, `http.out`) are supported by the current tape layers; SQL event kinds are defined in the tape format but are not recorded or replayed on it yet.

## Limitations

- Pre-alpha; the Blood language and toolchain change without backward compatibility before 1.0.
- The `bloodbox` CLI is not available yet: current features are library layers exercised by the test suite.
- Redaction is not implemented yet, so tapes can contain sensitive data. Use synthetic data.
- HTTP bodies are recorded as text; binary or non-UTF-8 bodies are not preserved yet.
- Incoming HTTP replay reproduces recorded `Reply` responses; streaming, upgrade, and abort outcomes are not replayed yet.
- No web interface in v0.1; output is terminal based.
- No custom encryption in v0.1; Blood cryptography is not audited.

## Roadmap

- Phase 0 (done): validation of clock, HTTP, SQL, and task-order interception.
- Phase 1 (in progress): JSON Lines tape and clock/HTTP record-replay layers; the divergence workflow and `inspect`/`replay` CLI commands remain.
- Phase 2: SQL on the tape, redaction, and the double-charge demo.
- Phase 3: shrinking and test generation.
- Phase 4: exploration.
- Phase 5: v0.1.0 release.

See `docs/PROYECTO.md` for requirements and design, and `docs/ESTADO.md` for current progress.

## License

MIT. See `LICENSE`.

---

# Bloodbox (Español)

> Tu fallo de producción, convertido en un test.

Bloodbox graba las interacciones de un servidor escrito en Blood con el exterior, las reproduce sin red ni base de datos real, reduce la grabación al mínimo que falla y genera un test de regresión.

**Estado:** pre-alpha, en desarrollo activo. La fase 0 (validación de la intercepción) está completada; la fase 1 (cinta JSON Lines y capas de grabación/reproducción de reloj y HTTP) está en curso. No usar en producción.

## Problema

Los fallos que dependen de la hora, de una API lenta o de peticiones simultáneas son difíciles de reproducir.

## Qué hace

### Disponible hoy

- Codifica y valida cintas JSON Lines (`v1`) con números de secuencia contiguos.
- Graba y reproduce lecturas de `std.sys.Clock` (`now`, `wall`, `zone_offset`) y `sleep` en la cinta.
- Graba y reproduce eventos HTTP entrantes (`http.in`) y salientes (`http.out`), incluidas cabeceras, cuerpos, estados y errores de cliente grabados.
- Detecta divergencias de reproducción (llamadas extra, operaciones o entradas distintas, eventos sin consumir) y guarda la primera divergencia en el estado de reproducción.

### Planificado para la v0.1

- Grabar consultas SQL y sentencias SQLite en la cinta.
- Ocultar datos sensibles antes de escribir una cinta `.jsonl`.
- Reducir una cinta al caso mínimo que falla.
- Generar un test de regresión a partir de una cinta.
- Explorar órdenes de peticiones y fallos inyectados con semillas fijas.
- Ofrecer la CLI `bloodbox`.

## Instalación

Requiere Linux x86-64 (WSL en Windows) y Blood `0.0.27`.

```sh
git clone https://github.com/veksir/bloodbox.git
cd bloodbox
blood toolchain use 0.0.27
blood test
blood check
blood lint
```

## Ejemplo rápido (planificado para la v0.1)

La CLI `bloodbox` aún no está implementada. Estos son los comandos previstos:

```sh
bloodbox inspect tape.jsonl
bloodbox replay tape.jsonl
bloodbox shrink tape.jsonl -o reduced.jsonl
bloodbox gen reduced.jsonl -o regression_tests.blood
bloodbox explore tape.jsonl --seeds 10
```

## Cómo funciona

Bloodbox usa los servicios `needs`/`provide` de Blood y capas envolventes alrededor de dependencias externas (reloj, HTTP, SQL). Actualmente, una capa de grabación llama al servicio real, añade un evento a una cinta JSON Lines y devuelve al llamador el resultado original; una capa de reproducción sirve después esos eventos sin tocar el mundo real y guarda cualquier divergencia. La redacción (fase 2) se intercalará entre la llamada al servicio real y la escritura del evento en la cinta.

Los eventos se guardan uno por línea en una cinta `.jsonl` con una cabecera y un número `seq` contiguo. Las capas actuales de la cinta soportan eventos de reloj y HTTP (`clock.now`, `clock.wall`, `clock.zone_offset`, `clock.sleep`, `http.in`, `http.out`); los tipos de evento SQL están definidos en el formato, pero todavía no se graban ni reproducen en ella.

## Límites

- Pre-alpha; el lenguaje y las herramientas de Blood cambian sin compatibilidad antes de 1.0.
- La CLI `bloodbox` aún no está disponible: las funciones actuales son capas de librería ejercitadas por la suite de tests.
- La redacción aún no está implementada, así que las cintas pueden contener datos sensibles. Usa datos sintéticos.
- Los cuerpos HTTP se graban como texto; los cuerpos binarios o no UTF-8 todavía no se conservan.
- La reproducción HTTP entrante reproduce respuestas `Reply` grabadas; los resultados de streaming, upgrade y abort todavía no se reproducen.
- Sin interfaz web en la v0.1; la salida es por terminal.
- Sin cifrado propio en la v0.1; la criptografía de Blood no está auditada.

## Hoja de ruta

- Fase 0 (completada): validación de la intercepción de reloj, HTTP, SQL y orden de tareas.
- Fase 1 (en curso): cinta JSON Lines y capas de grabación/reproducción de reloj y HTTP; quedan el flujo de divergencias y los comandos `inspect`/`replay`.
- Fase 2: SQL en la cinta, redacción y demo del doble cobro.
- Fase 3: reducción y generación de tests.
- Fase 4: exploración.
- Fase 5: publicación de v0.1.0.

Consulta `docs/PROYECTO.md` para requisitos y diseño, y `docs/ESTADO.md` para el avance actual.

## Licencia

MIT. Ver `LICENSE`.
