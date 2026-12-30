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
