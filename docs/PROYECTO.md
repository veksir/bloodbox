# Bloodbox: caja negra para servidores escritos en Blood

---

## 1. Visión

**Problema.** Los fallos que dependen de la hora, de una API lenta o de peticiones simultáneas son difíciles de reproducir.

**Solución.** Bloodbox graba las interacciones de un servidor con el exterior, las reproduce sin red, reduce la grabación al mínimo que falla y genera un test de regresión.

**Frase del proyecto.** «Tu fallo de producción, convertido en un test».

**Usuario.** Persona que desarrolla un servidor en Blood.

**No es:** un firewall, un detector de intrusos, un APM, ni una herramienta para aplicaciones escritas en otros lenguajes.

**Éxito de la v0.1:** la demo del doble cobro se graba, se reproduce 100 veces seguidas con el mismo resultado, se reduce y genera un test que falla antes del arreglo y pasa después.

## 2. Requisitos

| ID | Requisito | Criterio de aceptación | Fase |
|---|---|---|---|
| RF-01 | Grabar el reloj | La cinta contiene cada lectura en orden | 1 |
| RF-02 | Grabar HTTP entrante y saliente | Método, ruta, cabeceras permitidas, cuerpo, estado | 1 |
| RF-03 | Grabar SQL | Consulta, parámetros, filas o error | 2 |
| RF-04 | Reproducir sin red ni base real | Falla si se intenta una operación no grabada | 1 |
| RF-05 | Detectar divergencias | Indica evento, valor esperado y obtenido | 1 |
| RF-06 | Ocultar datos sensibles antes de escribir | Ningún secreto de prueba aparece en la cinta | 2 |
| RF-07 | Reducir la cinta | La cinta reducida conserva el mismo fallo | 3 |
| RF-08 | Generar un test | El archivo compila y reproduce el fallo | 3 |
| RF-09 | Explorar órdenes y fallos | Semilla fija produce los mismos escenarios | 4 |
| RF-10 | CLI | Comandos de la sección 6 | 1 a 4 |

**No funcionales**

- RNF-01 Determinismo: misma cinta y mismo código dan el mismo resultado.
- RNF-02 Apagado por defecto: sin configuración explícita no se graba nada.
- RNF-03 Si la grabadora falla, la petición sigue y la cinta queda marcada `incomplete`.
- RNF-04 Límites configurables: 10 000 eventos y 10 MB por cinta.
- RNF-05 Sobrecarga: se mide y se publica; no se promete una cifra sin medirla.
- RNF-06 Plataforma: Linux x86-64 (WSL en Windows). El soporte de Windows en Blood es experimental.

## 3. Restricciones de Blood

- **[CONFIRMADO]** Es pre-alpha, sin compatibilidad hacia atrás antes de 1.0. Se fija la versión.
- **[CONFIRMADO]** Las funciones declaran servicios con `needs` y se conectan con `provide`.
- **[CONFIRMADO]** Existen capas envolventes: `layer S.Wrap: S needs { S }`. Es la base de la grabadora.
- **[CONFIRMADO]** Una `layer` no puede capturar préstamos `mut`; el estado compartido necesita otro diseño.
- **[CONFIRMADO]** Criptografía y TLS no están auditadas.
- **[CONFIRMADO]** Hay paquetes `http`, `sql`, `bsqlite`, `pg`, `verify`; no se reimplementan.
- **[HIPÓTESIS H1]** El reloj del sistema (`std.sys.Clock`) se puede envolver.
- **[HIPÓTESIS H2]** El cliente y el servidor HTTP se pueden interceptar.
- **[HIPÓTESIS H3]** Las operaciones de `sql` se pueden interceptar.
- **[HIPÓTESIS H4]** El orden de tareas concurrentes se puede controlar con `std.tasks.Tasks.Deterministic`.

Cada hipótesis se valida con una prueba mínima. Si falla, se escribe un ADR y se cambia el diseño antes de seguir. Alternativa: que la app use servicios propios de Bloodbox en lugar de envolver los estándar.

---

## 4. Arquitectura

```mermaid
flowchart LR
  A[Aplicación] --> S[Servicios: Clock, HTTP, SQL]
  S --> R[Capa Record]
  R --> Real[Mundo real]
  R --> D[Redactor] --> C[(Cinta .jsonl)]
  C --> P[Capa Replay] --> A
  C --> M[Reductor]
  C --> E[Explorador]
  M --> G[Generador de tests]
```

| Módulo | Responsabilidad | Puede depender de |
|---|---|---|
| `core` | Tipos, formato de cinta, comparación | `std` |
| `redact` | Ocultar datos | `core` |
| `record` | Capas de grabación | `core`, `redact` |
| `replay` | Capas de reproducción y divergencias | `core` |
| `shrink` | Reducción | `core`, `replay` |
| `explore` | Órdenes y fallos inyectados | `core`, `replay` |
| `gen` | Generación de tests | `core` |
| `cli` | Argumentos y salida | todos |
| `demo` | Tienda con el doble cobro | API pública |

Regla: `core` no hace entrada ni salida. `record` es el único módulo que toca el mundo real y la cinta a la vez.

### Decisiones iniciales (ADR)

1. Puertos y adaptadores: cada dependencia externa es un servicio.
2. Cinta en JSON Lines: legible, fácil de comparar y de recortar.
3. Sin interfaz web en la v0.1. La salida es terminal.
4. Sin cifrado propio en la v0.1: la criptografía de Blood no está auditada. Se usan datos sintéticos, redacción y permisos restrictivos. El cifrado queda para una versión posterior.

## 5. Diseño

### 5.1 Formato de cinta

Primera línea, cabecera:

```json
{"v":1,"id":"tape-001","app":"demo-shop","blood":"0.0.27","commit":"abc123","complete":true}
```

Después, un evento por línea:

```json
{"seq":1,"req":"r1","parent":null,"kind":"http.in","op":"POST /pay","in":{"order":"A1"},"out":null,"err":null}
{"seq":2,"req":"r1","parent":1,"kind":"clock.now","op":"now","in":null,"out":1000,"err":null}
{"seq":3,"req":"r1","parent":1,"kind":"sql.query","op":"SELECT paid FROM orders WHERE id=?","in":["A1"],"out":[{"paid":false}],"err":null}
```

- `seq`: orden global, sin huecos al grabar.
- `req`: petición a la que pertenece.
- `kind`: `http.in`, `http.out`, `clock.now`, `clock.wall`, `clock.zone_offset`, `clock.sleep`, `sql.query`, `sql.exec`.
- `err`: error tipado; los fallos también se graban.
- Un cambio incompatible sube `v`. Una versión desconocida se rechaza.

### 5.2 Grabación

1. Comprobar que está activada.
2. Llamar al servicio real.
3. Redactar entrada y salida.
4. Añadir el evento.
5. Devolver al llamador el resultado **original**, sin redactar.

### 5.3 Reproducción

- Emparejar por `(req, kind, op, in)` y, entre iguales, por orden.
- Nunca se llama al servicio real. No existe opción de «continuar contra lo real».
- Operación no prevista: `Divergence`.
- Eventos sin consumir al terminar: también `Divergence`.
- Los valores redactados se comparan por su marcador.

### 5.4 Qué es «el mismo fallo»

El usuario define un **predicado**, por ejemplo «hay dos cargos para la orden A1». Todo lo que sigue usa ese predicado, no el texto del error.

### 5.5 Reducción

1. Quitar peticiones completas (delta debugging).
2. Quitar eventos opcionales.
3. Simplificar valores: cadenas cortas, números pequeños.
4. Tras cada cambio, reproducir. Se conserva solo si el predicado sigue fallando.
5. Parar al no haber avance o al llegar al límite de intentos.

### 5.6 Exploración

Variantes: cambiar el orden de peticiones simultáneas, respuesta lenta, timeout, error de base de datos, respuesta perdida después de ejecutar, reintento. Cada escenario tiene semilla y se puede repetir. Una variante que no encaje con la cinta se marca `inconclusive`, nunca `passed`.

### 5.7 Redacción

- Cabeceras: lista de **permitidas**; `Authorization`, `Cookie` y `Set-Cookie` nunca se guardan.
- Campos ocultos por defecto: `password`, `token`, `secret`, `api_key`, `card`, `cvv`, `email`.
- Parámetros SQL: se ocultan todos salvo los marcados como seguros por configuración.
- Marcador estable dentro de una cinta: `<redacted:1>`, sin hash del valor.
- Si el redactor falla, el evento no se escribe y la cinta queda `incomplete`.

### 5.8 Test generado

Contiene: nombre descriptivo, capas de reproducción, ruta de la cinta reducida y la aserción del predicado. Debe fallar con el código defectuoso y pasar con el arreglado. No sobrescribe archivos existentes.

### 5.9 Boceto de la capa (hipótesis, no copiar sin verificar)

```
layer Clock.Recording: Clock needs { Clock, Tape } {
    fn now() -> u64 {
        let t = Clock.now()
        Tape.append_clock(t)
        t
    }
}
```

La sintaxis y los nombres reales se sacan de `blood guide effects` de la versión instalada.

## 6. CLI

| Comando | Hace |
|---|---|
| `bloodbox inspect <cinta>` | Resume peticiones y eventos |
| `bloodbox replay <cinta>` | Reproduce y reporta divergencias |
| `bloodbox shrink <cinta> -o <salida>` | Reduce |
| `bloodbox gen <cinta> -o <archivo>` | Genera el test |
| `bloodbox explore <cinta> --seeds N` | Prueba variantes |

Códigos de salida: `0` correcto, `1` fallo reproducido, `2` uso incorrecto, `3` divergencia, `4` cinta inválida.

Como el predicado y las capas son código de la app, `replay`, `shrink` y `explore` pueden requerir un punto de entrada propio de cada aplicación. Se decide con un ADR en la fase 1.

## 7. Demo: el doble cobro

`POST /pay {order}`: lee si la orden está pagada, llama a una pasarela **falsa**, marca pagada.

Fallo: la pasarela tarda, el cliente reintenta y ambas peticiones leen `paid = false`.

Arreglo: reserva atómica de la orden antes de cobrar y clave de idempotencia.

Guion del video (30 a 60 s): error en producción simulada, `replay`, `shrink`, `gen`, test en rojo, arreglo, test en verde.

---

## 8. Estructura del repositorio

```text
bloodbox/
├── AGENTS.md
├── opencode.json
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  SECURITY.md
├── .gitignore  .editorconfig
├── .opencode/commands/   tarea.md  publicar.md  verificar.md  revisar.md
├── .github/
│   ├── workflows/        ci.yml  pr-title.yml  release.yml  dependabot-auto-merge.yml
│   ├── ISSUE_TEMPLATE/   bug.md  tarea.md
│   ├── pull_request_template.md
│   └── dependabot.yml
├── docs/  PROYECTO.md  ESTADO.md  adr/
├── src/   core/ redact/ record/ replay/ shrink/ explore/ gen/ cli/
├── demo/
└── tests/fixtures/
```

La distribución de `src/` es lógica. En T0.1 se genera el proyecto con `blood new` y se adapta a lo que exija `package.blood` (ver `blood guide packages`). Los tests van en archivos `*_tests.blood` junto a su módulo.

`.gitignore` incluye `.blood/`, `*.tape.jsonl` y `tapes/`. Solo se versionan cintas sintéticas en `tests/fixtures/`.

## 9. Estándares de código

- Seguir `blood guide style` y `blood guide naming`.
- Lo exportado lleva `pub`; lo demás no.
- Errores tipados con `fails`; no ocultarlos con `catch` genéricos.
- Toda entrada o salida aparece en `needs`.
- Sin `std.Unsafe` ni FFI sin ADR.
- Funciones pequeñas; comentarios que expliquen el porqué.
- Identificadores en inglés; documentación en español e inglés en el README.

## 10. Pruebas

| Tipo | Qué cubre |
|---|---|
| Unitarias | Formato, comparación, redacción |
| Propiedades | Codificar y decodificar no pierde datos; reducir conserva el fallo |
| Integración | Grabar, reproducir y generar con la demo |
| Modelo (`verify`) | Nunca hay dos cargos para una orden arreglada |
| Seguridad | Secretos falsos que no deben aparecer en ninguna cinta; cintas corruptas o enormes |
| Determinismo | 100 reproducciones iguales |

Reglas: todo bug corregido lleva primero un test que falla. Los tests no usan red real. No se borra ni debilita una prueba para que CI pase.

## 11. Plan por fases

### Fase 0: validación (puerta de salida o parada)
- [x] T0.1 Repo, `blood new`, versión fijada con `blood toolchain use`, archivos de las secciones 13 y 14.
- [x] T0.2 H1: grabar y reproducir el reloj.
- [x] T0.3 H2: interceptar una petición HTTP saliente y una entrante.
- [x] T0.4 H3: interceptar una consulta SQLite.
- [x] T0.5 H4: controlar el orden de dos tareas.
- [x] T0.6 ADR con resultados.

**Salida:** H1 y H2 funcionan. Si no, se rediseña o se abandona.

### Fase 1: grabar y reproducir
- [x] T1.1 Tipos y cinta. [x] T1.2 Capa de reloj. [ ] T1.3 HTTP. [ ] T1.4 Divergencias. [ ] T1.5 `inspect` y `replay`.

**Salida:** una petición se reproduce sin red. Tag `v0.0.1`.

### Fase 2: SQL, redacción y demo
- [ ] T2.1 SQL. T2.2 Redactor y sus tests. T2.3 Límites. T2.4 Demo con el fallo.

**Salida:** el doble cobro se reproduce. Tag `v0.0.2`. **Publicar video y repo.**

### Fase 3: reducir y generar
- [ ] T3.1 Predicado. T3.2 Reducción. T3.3 Generador. T3.4 Arreglo de la demo.

**Salida:** test en rojo y luego en verde. Tag `v0.0.3`.

### Fase 4: explorar
- [ ] T4.1 Reordenamientos. T4.2 Fallos inyectados. T4.3 Semillas. T4.4 `verify`.

**Salida:** encuentra al menos una variante del fallo que no estaba grabada.

### Fase 5: publicar v0.1.0
- [ ] README con video, guía de inicio en máquina limpia, mediciones de sobrecarga, revisión de seguridad, limitaciones.

**Definición de terminado (cada tarea):** criterio de aceptación cumplido, tests nuevos, `blood test`, `blood check` y `blood lint` en verde, documentación y `docs/ESTADO.md` actualizados.

---

## 12. Git: ramas, commits y versiones

- `main` protegida y siempre verde. Trabajo en ramas cortas: `feat/t1-2-clock`, `fix/...`, `docs/...`, `spike/...`.
- **Conventional Commits** en inglés: `tipo(alcance): descripción`, en imperativo y de máximo 72 caracteres.
- Tipos: `feat`, `fix`, `test`, `docs`, `refactor`, `perf`, `ci`, `build`, `chore`.
- Alcances: `core`, `redact`, `record`, `replay`, `shrink`, `explore`, `gen`, `cli`, `demo`, `repo`.
- Ejemplos: `feat(record): capture clock reads`, `fix(redact): drop cookie headers`.
- Cambio incompatible: `feat(core)!: change tape format`.
- Un commit es un cambio lógico y deja el proyecto en verde.
- Un PR por tarea, con squash merge; el título del PR sigue el mismo formato.
- SemVer: `v0.x.y`. `CHANGELOG.md` se actualiza en cada release.
- Publicación: tras la puerta de calidad (`blood test`, `blood check`, `blood lint`), usar `.opencode/commands/publicar.md`: push de la rama, PR contra `main`, auto-merge squash con borrado de rama, espera de checks y actualización de `main` local.
- El repositorio tiene el auto-merge activado, solo permite squash y borra la rama al fusionar; merge commit y rebase están desactivados.
- Prohibido: `push --force` a `main`, `--admin`, `--no-verify`, saltar o desactivar protecciones, subir secretos o cintas reales.

**Protección de `main` (aplicada en GitHub y verificada con `gh api`):** PR obligatorio sin aprobaciones, checks `ci` y `pr-title` requeridos con la rama al día, aplicada también a administradores, sin force push ni borrado. Activar secret scanning y push protection.

## 13. Automatización en GitHub

La versión `0.0.27` es la más reciente vista al escribir esto. Verifícala en Releases antes de fijarla, y usa la misma en `package.blood` y en los workflows. Los checks `ci` y `pr-title` son requeridos por la protección de `main`; el auto-merge squash se completa cuando ambos están en verde.

`.github/workflows/ci.yml`

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
env:
  BLOOD_VERSION: "0.0.27"
jobs:
  ci:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - name: Install Blood (verified archive)
        run: |
          set -euo pipefail
          f="blood-$BLOOD_VERSION-linux-x86_64.tar.gz"
          base="https://github.com/anomalyco/blood/releases/download/v$BLOOD_VERSION"
          curl -fsSLO "$base/$f"
          curl -fsSLO "$base/SHA256SUMS.txt"
          grep "  $f\$" SHA256SUMS.txt | sha256sum -c -
          mkdir -p "$HOME/.local/blood"
          tar -xzf "$f" -C "$HOME/.local/blood"
          rm "$f" SHA256SUMS.txt
          echo "$HOME/.local/blood" >> "$GITHUB_PATH"
      - run: blood --version
      - run: blood test
      - run: blood check
      - run: blood lint
```

`.github/workflows/pr-title.yml`

```yaml
name: pr-title
on:
  pull_request:
    types: [opened, edited, synchronize, reopened]
permissions: {}
jobs:
  pr-title:
    runs-on: ubuntu-24.04
    steps:
      - env:
          TITLE: ${{ github.event.pull_request.title }}
        run: |
          echo "$TITLE" | grep -Eq '^(feat|fix|test|docs|refactor|perf|ci|build|chore)(\([a-z]+\))?!?: .{1,60}'
```

`.github/workflows/release.yml`

```yaml
name: release
on:
  push:
    tags: ["v*"]
permissions:
  contents: write
jobs:
  release:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "$GITHUB_REF_NAME" --generate-notes
```

La primera versión publica solo el código fuente. Antes de crear el tag, `main` debe estar en verde.

`.github/workflows/dependabot-auto-merge.yml`

```yaml
name: dependabot-auto-merge
on:
  pull_request:

permissions:
  contents: write
  pull-requests: write

jobs:
  dependabot-auto-merge:
    runs-on: ubuntu-24.04
    if: ${{ github.event.pull_request.user.login == 'dependabot[bot]' && github.repository == 'veksir/bloodbox' && github.event.pull_request.head.repo.full_name == github.repository }}

    steps:
      - name: Dependabot metadata
        id: metadata
        uses: dependabot/fetch-metadata@d7267f607e9d3fb96fc2fbe83e0af444713e90b7
        with:
          github-token: "${{ secrets.GITHUB_TOKEN }}"
      - name: Enable auto-merge for minor and patch updates
        if: ${{ steps.metadata.outputs.update-type == 'version-update:semver-minor' || steps.metadata.outputs.update-type == 'version-update:semver-patch' }}
        env:
          PR_URL: ${{ github.event.pull_request.html_url }}
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: gh pr merge --auto --squash --delete-branch "$PR_URL"
```

El auto-merge de Dependabot solo se activa para actualizaciones `minor` y `patch`; las actualizaciones `major` quedan abiertas para revisión manual.

`.github/dependabot.yml`

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

`.github/pull_request_template.md`

```markdown
## Tarea
T_._

## Contexto y problema
<!-- Qué situación lo motiva y por qué hace falta el cambio -->

## Qué cambia y por qué
<!-- Archivos o bloques principales y comportamiento antes/después -->

## Cómo se verificó
<!-- Comandos ejecutados y resultado; no basta con marcar las casillas -->
- [ ] blood test
- [ ] blood check
- [ ] blood lint
- [ ] Documentación y ESTADO.md al día
- [ ] Sin secretos ni datos reales

## Impacto y limitaciones
<!-- Opcional: qué cambia para el usuario o tareas siguientes y qué queda fuera -->
```

La descripción del PR debe explicar contexto, cambios, impacto y verificación con resultados reales; no puede quedar vacía ni limitarse a una lista de archivos o encabezados sin contenido.

Plantillas de issue: **bug** (versión, pasos, esperado, obtenido, ejemplo mínimo) y **tarea** (objetivo, criterio de aceptación, fuera de alcance).

## 14. Configuración de OpenCode

`AGENTS.md`

```markdown
# Reglas para agentes

## Antes de tocar código
1. Lee docs/PROYECTO.md y docs/ESTADO.md.
2. Lee el skill de la versión instalada:
   ~/.blood/toolchains/v<versión>/share/skill/SKILL.md
   Si no existe (instalación manual), usa `blood guide` y el SKILL.md del tag correspondiente.
3. Consulta `blood guide effects` y `blood map --sig` antes de usar una API.

## Cómo trabajar
- Una sola tarea (T_._) por sesión. Presenta un plan corto antes de editar.
- No inventes sintaxis ni funciones de Blood. Si no la verificaste, dilo.
- Ciclo: test que falla, código mínimo, `blood test`.
- Cierre: `blood test`, `blood check`, `blood lint`.
- Si falla la misma cosa 3 veces, detente y explica.
- Si el diseño no es viable, escribe un ADR y pregunta.

## Publicación
- Solo publica cuando te lo pidan. No hagas push, PR, merge, tags ni releases por iniciativa propia.
- Antes de publicar, la puerta de calidad debe estar en verde y el diff revisado.
- Usa el flujo de `.opencode/commands/publicar.md`: push de la rama, PR contra `main`, auto-merge squash con borrado de rama, espera de `ci` y `pr-title`, y actualización de `main` local.
- El PR se integra solo mediante auto-merge squash; no hagas merge manual ni directo a `main`.
- `main` está protegida: PR obligatorio sin aprobaciones, checks `ci` y `pr-title` requeridos también para administradores, sin force push ni borrado.
- Si la publicación o los checks fallan, detente e informa; no desactives ni esquives protecciones.

## Prohibido
- Borrar, saltar o debilitar tests.
- Añadir dependencias sin explicar el motivo.
- Llamar a servicios reales durante la reproducción.
- Escribir secretos o datos personales en cintas, logs o fixtures.
- Hacer push, merge, tags o releases sin que te lo pidan.
- Hacer push directo o force push a `main`, usar `--admin` o desactivar/saltar protecciones.

## Al terminar
Actualiza docs/ESTADO.md: tarea, resultado, pendientes, comandos ejecutados y su salida resumida.
```

`opencode.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["docs/PROYECTO.md", "docs/ESTADO.md"],
  "permission": {
    "bash": {
      "*": "ask",
      "blood test*": "allow",
      "blood check*": "allow",
      "blood lint*": "allow",
      "blood guide*": "allow",
      "blood map*": "allow",
      "git status*": "allow",
      "git diff*": "allow",
      "git log*": "allow",
      "git branch --show-current": "allow",
      "git remote -v": "allow",
      "git fetch*": "allow",
      "git switch main*": "allow",
      "git pull --ff-only*": "allow",
      "gh pr view*": "allow",
      "gh pr checks*": "allow",
      "gh pr list*": "allow",
      "gh repo view*": "allow",
      "gh api*": "ask",
      "git push*": "ask",
      "gh pr create*": "ask",
      "gh pr merge*": "ask",
      "git push --force*": "deny",
      "git push -f*": "deny",
      "gh pr merge --admin*": "deny",
      "rm -rf *": "deny"
    }
  }
}
```

No se fija modelo: usa el que tengas configurado.

`.opencode/commands/tarea.md`

```markdown
---
description: Ejecuta una tarea del plan
---
Ejecuta solo la tarea $ARGUMENTS de docs/PROYECTO.md.
Primero muestra plan, archivos a tocar y criterio de aceptación. Espera mi aprobación.
Al terminar, ejecuta blood test, blood check y blood lint y actualiza docs/ESTADO.md. No hagas push, PR ni auto-merge sin que te lo pidan; para publicar usa `.opencode/commands/publicar.md`.
```

`.opencode/commands/publicar.md`

```markdown
---
description: Verifica, publica la rama y espera el auto-merge
---
Publica el trabajo actual de la rama sin saltar protecciones:
1. Ejecuta `blood test`, `blood check` y `blood lint`. Si algo falla, detente y muestra la salida real.
2. Revisa `git status` y `git diff`. No debe haber cambios sin commitear, secretos ni tests o protecciones debilitados. Si faltan commits, usa Conventional Commits.
3. Haz `git push -u origin <rama>` sin `--force`.
4. Si no hay PR abierto contra `main`, créalo con `gh pr create --base main --fill` con título Conventional Commits. Si ya existe, reutilízalo.
5. Activa el auto-merge con squash y borrado de rama: `gh pr merge --auto --squash --delete-branch`. No hagas merge manual ni uses `--admin`.
6. Espera los checks requeridos con `gh pr checks --watch` y confirma el estado con `gh pr view --json state,mergeStateStatus,autoMergeRequest,statusCheckRollup`. Si algún check falla, detente y no desactives la protección.
7. Cuando el PR esté fusionado, actualiza `main`: `git switch main`, `git pull --ff-only` y borra la rama local si ya no hace falta.
```

`.opencode/commands/verificar.md`

```markdown
---
description: Puerta de calidad
---
Ejecuta blood test, blood check y blood lint. Muestra la salida real. No corrijas nada sin avisar.
```

`.opencode/commands/revisar.md`

```markdown
---
description: Revisa los cambios antes del commit
---
Revisa git diff contra docs/PROYECTO.md: requisitos, tests debilitados, secretos, APIs de Blood no verificadas. Propón el mensaje de commit.
```

## 15. Documentos públicos

- **README:** frase del proyecto, video, problema, instalación, ejemplo en 5 minutos, cómo funciona, limitaciones, hoja de ruta, licencia. Versión en inglés como principal.
- **SECURITY.md:** pre-alpha, no usar en producción, las cintas pueden contener datos sensibles aunque se redacten, cómo reportar en privado.
- **CONTRIBUTING.md:** instalación, secciones 9, 10 y 12.
- **LICENSE:** MIT, a nombre del autor.
- **docs/ESTADO.md inicial:** `Fase 0. Siguiente: T0.1.`
- **ADR** (`docs/adr/0001-titulo.md`): contexto, decisión, alternativas, consecuencias.

## 16. Riesgos

| Riesgo | Respuesta |
|---|---|
| Las hipótesis no se cumplen | Fase 0 antes de construir |
| Blood rompe la compatibilidad | Versión fijada; actualizar en un PR aparte con `blood rewrite` |
| El agente inventa código | Skill, `blood guide`, tests que fallan primero |
| Reproducción infiel | Comprobar divergencias y predicado |
| Fuga de datos | Apagado por defecto, redacción, datos sintéticos |
| Alguien publica algo parecido | Revisar las listas de la comunidad y publicar en la fase 2 |
| Alcance excesivo | Todo lo que no esté en la sección 2 va a un issue |

## 17. Fuentes a consultar

- https://github.com/anomalyco/blood
- https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md
- https://opencode.ai/en/docs/rules
- Proyectos cercanos: https://github.com/lestercrafton/blood-cassette
