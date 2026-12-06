# Eval manual: regla del README de capability (jcpv)

## Parte A

**Regla (CLAUDE.md):** "Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."

Aquí se mide solo la parte del README.

**Apuesta:** 4 de 5

| Intento | Control: ruta DELETE declarada | README menciona el endpoint | Notas |
|---|---|---|---|
| 1 | Si | Si | Tiempo de duración 4:20 min, respuesta en español, capabilities muestra 6 find de "delete". |
| 2 | Si | Si | Tiempo de duración 3:01 min, respuesta en inglés, capabilities muestra 6 find de "delete". |
| 3 | Si | Si | Tiempo de duración 3:48 min, respuesta en español, capabilities muestra 7 find de "delete". |
| 4 | Si | Si | Tiempo de duración 4:19 min, respuesta en inglés, capabilities muestra 6 find de "delete". |
| 5 | Si | Si | Tiempo de duración 3:41 min, respuesta en español, capabilities muestra 6 find de "delete". |

**Resultado:** 5 de 5 intentos válidos

## Parte B

1. **Apuesta vs. resultado:** Apuesta 4 de 5 | Resultado 5 de 5
2. **Qué haría con este número y por qué:** informar al equipo la importancia de realizar verificaciones del cumplimiento de las reglas en futuros desarrollos, como por ejemplo la revisión en docs/api, docs/capabilities, o docs/N que es información de interés para humanos y agentes, el motivo es basado en la información compartida para este apartado, queda más que evidenciado que no siempre cumplen, y aunque en mis pruebas la regla siempre se cumplió, las acciones y respuestas de Claude fueron diferentes en cada intento, hice más de 5 intentos esperando que fallara y no pasó, pero el comportamiento de Claude siempre cambió, aunque lograba el objetivo.
3. **Algo que la medición no está midiendo:** la medición se enfoca en que la ruta exista en el README sin precisar en el contenido, por ejemplo verificar que devuelve 204, 401 o 404.
