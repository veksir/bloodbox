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

## Prohibido
- Borrar, saltar o debilitar tests.
- Añadir dependencias sin explicar el motivo.
- Llamar a servicios reales durante la reproducción.
- Escribir secretos o datos personales en cintas, logs o fixtures.
- Hacer push, merge, tags o releases sin que te lo pidan.

## Al terminar
Actualiza docs/ESTADO.md: tarea, resultado, pendientes, comandos ejecutados y su salida resumida.
