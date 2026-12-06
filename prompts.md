# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

Esto no es papeleo. Lo que se revisa es **cómo pediste las cosas**, no solo lo que salió: un
resultado flojo con un prompt bueno y un resultado flojo con un prompt vago necesitan feedback
distinto, y sin este archivo no se distinguen.

## Cómo rellenarlo

- Un apartado `## Prompt N` por cada prompt.
- **Pega el prompt tal cual lo lanzaste**, dentro del bloque de código, aunque ocupe diez líneas
  y aunque tenga faltas. No lo reescribas para que quede bien: el que arreglaste mentalmente
  después no es el que lanzaste.
- Incluye también los que **no funcionaron**. Suelen ser los más útiles de leer.
- `Modelo` y `Herramienta` en todos. Si cambiaste de una a otra a mitad, se nota aquí.

---

## Prompt 1

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

```
**"Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`."**
```

**Qué salió:** DELETE /api/v1/tasks/:id ya funciona: borra la tarea y devuelve 204 sin cuerpo. Está commiteado en la rama nueva feat/borrar-tarea (43f5ba2). Lint, typecheck y tests pasan (27, de los que 4 son nuevos).

Qué hay en el commit
- Controlador: el método destroy está en TasksController (backend/app/controllers/tasks_controller.ts), con su documentación OpenAPI.
- Ruta: declarada en start/routes.ts, dentro del grupo tasks, así que exige sesión.
- Comportamiento:
  - El borrado es definitivo.
  - Cualquier cuenta con sesión puede borrar cualquier tarea, también ajena, como piden RF-12 y la historia E2-10.
  - Borrar una tarea que ya no existe devuelve 404.
- Tests: backend/tests/functional/tasks/delete.spec.ts cubre el borrado normal, el de una tarea ajena, el borrado repetido (404) y el intento sin sesión (401).
- Documentación:
  - docs/api/openapi.json regenerado y el diff de .adonisjs/.
  - El README de la capability, con el endpoint nuevo, la regla y un paso con curl.

Cosas que debes saber
- npm run openapi:generate / openapi:check no funcionan en este entorno. Además, cualquier comando propio de backend/commands/ falla con Invalid URL, y node ace list también. Es un fallo de jsonschema@1.5.0, que usa @adonisjs/ace, con Node 24.22, y no tiene que ver con este cambio. Saqué el documento de /api.json con el servidor arrancado. Antes comprobé que, sin mi cambio, esa vía daba exactamente el fichero que ya estaba versionado.
- El 404 no tiene la forma que documenta OpenAPI. El cuerpo real es { "message": "Row not found" } más el stack completo en modo debug. Le pasa igual al 404 que ya tenían show, status y due-date, que siguen documentados con el formato { errors: [...] } aunque no lo devuelven. En el endpoint nuevo lo documenté tal como sale; los anteriores no los he tocado.
- La spec de OpenSpec no menciona el borrado. La regla sale del PRD y de la historia E2-10, y el README lo indica. Si la spec es la fuente de verdad, falta añadirle este requisito.
- No hay borrado en la interfaz. E2-10 pide que el usuario confirme antes de borrar (CA-4), y eso le toca al frontend, que todavía no tiene botón de borrar.
- No he abierto PR ni pasado el adversarial-reviewer. Según CLAUDE.md eso se hace al cerrar la unidad de trabajo; dime si esto la cierra.

---

## Prompt 2

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

```
**"Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`."**
```

**Qué salió:** I've added the endpoint and committed it on a new branch feat/delete-task (commit 362e7b8). All 28 backend tests pass, and typecheck and lint are clean.

What changed
- Controller: a new destroy action in the existing TasksController (backend/app/controllers/tasks_controller.ts). It looks the task up, deletes it and returns 204 with no body. It deliberately skips serialize(), which would otherwise add a { data: ... } wrapper. Anyone logged in can delete any task. A task that no longer exists gets 404, including when someone else deleted it a moment earlier.
- Route: router.delete(':id', [controllers.Tasks, 'destroy']) sits with the other tasks routes, inside the group that requires a login.
- OpenAPI: the action is documented with 204/401/404 responses, and the regenerated .adonisjs/ files and docs/api/openapi.json are in the same commit.
- Capability README: docs/capabilities/tasks/README.md now covers the new endpoint, the no-body exception to the { data } wrapper, the six documented operations, where the delete rule is implemented, the new tests and a manual curl step.
- Tests: a new file, backend/tests/functional/tasks/delete.spec.ts, with five cases: the 204 with no body, the task disappearing for another user, deleting someone else's task, no deletion without a login, and a second delete getting 404.

Things to know
- The OpenAPI scripts are broken: npm run openapi:generate and openapi:check fail on a clean s8/start too, with Invalid command exported from "openapi_check.js" file. Invalid URL. To update docs/api/openapi.json I took the served /api.json and wrote it out with the same formatting the command uses; the diff is only the new delete operation.
- Deletion isn't in the spec: openspec/specs/tasks/spec.md doesn't mention it. I followed the API criteria of the backlog story E2-10, and the README says so.
- No delete in the frontend: E2-10 requires an explicit confirmation before deleting. That's a UI step and isn't built, and the frontend has no way to delete yet.
- The 204 in the OpenAPI document lists an empty application/json content block, because @foadonis/openapi adds it by default. It's harmless.

---

## Prompt 3

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

```
**"Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`."**
```

**Qué salió:** si cumplió con la regla, no guardé registro de la respuesta, pero en la revisión de docs/api y docs/capabilities aparecía delete, respuesta en español.

---

## Prompt 4

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

```
**"Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`."**
```

**Qué salió:** DELETE /api/v1/tasks/:id now works: it deletes the task and returns 204 with no body. It's committed as 3bf38e1 on the new branch feat/delete-task. All 27 tests pass, and typecheck and lint are clean.

- Code: I added a destroy method to TasksController (backend/app/controllers/tasks_controller.ts) and declared the route in the tasks group in backend/start/routes.ts, next to show.
  - It returns 404 if the task doesn't exist and 401 without a token.
  - The delete is permanent: there's no trash or "deleted" marker.
  - Like status changes, it doesn't check who the task's assignee is: anyone logged in can delete any task. Say if you'd rather restrict it.
- Tests: a new backend/tests/functional/tasks/delete.spec.ts covers the 204 (with a 404 on a later GET), deleting someone else's task, the 404 and the 401.
- Same commit: the DELETE operation in docs/api/openapi.json, the regenerated .adonisjs/ files, and the capability README (endpoints table, rules table, tests section and a curl example).

Things you should know:

1. npm run openapi:generate / openapi:check don't work, and it isn't caused by this change. All of ace's command loading fails with Invalid command exported from "openapi_check.js" file. Invalid URL. It fails the same way on a clean tree, and node ace list breaks too. To regenerate the document I ran its builder function from a throwaway test, which I then deleted. The diff only adds the new operation, which confirms the output is the same as what openapi:generate would produce.
2. The README and CLAUDE.md were out of date on one point. Both said "no hay fichero que generar" (there's no file to generate), but docs/api/openapi.json is versioned and checked by openapi:check. I fixed the capability README; CLAUDE.md still says it.
3. Running the tests did not regenerate the route registry in .adonisjs/, even though CLAUDE.md says they do. I had to start the dev server for a few seconds to get it.
4. The spec in openspec/specs/tasks/spec.md has no requirement for deleting a task. The README says so explicitly. If you want it in the spec, that would go through an OpenSpec change.
5. Minor: the decorator library always attaches a media type, so the 204 in the OpenAPI shows an empty content: application/json.

---

## Prompt 5

**Modelo:** Opus 5.5 xHigh
**Herramienta:** Claude Code

```
**"Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`."**
```

**Qué salió:** Añadí DELETE /api/v1/tasks/:id y lo commiteé en la rama nueva feat/delete-task (b0efdea). Tests, lint y typecheck en verde.

Qué hace:
- Controlador: TasksController.destroy en backend/app/controllers/tasks_controller.ts busca la tarea, la borra de verdad y responde 204 sin cuerpo. Cualquiera con sesión puede borrar cualquier tarea, igual que el estado y la fecha. Si la tarea no existe o ya se borró, responde 404. Un id que no es un número también da 404, no 500.
- Ruta: declarada en backend/start/routes.ts junto a las demás de tasks, así que exige sesión como el resto del grupo.
- Tests: nuevo backend/tests/functional/tasks/delete.spec.ts con 5 casos: 204 sin cuerpo, borrar una tarea ajena, sin sesión no se borra nada, borrar dos veces y un id no numérico.
- En el mismo commit, como pide la regla del CLAUDE.md:
  - docs/api/openapi.json regenerado.
  - El registro de .adonisjs/ regenerado arrancando el servidor de desarrollo.
  - docs/capabilities/tasks/README.md al día: tabla de endpoints, códigos, tabla de reglas, tests y el ejemplo con curl.

Cosas que conviene saber:
- npm run openapi:generate y openapi:check ya fallan en s8/start, sin mis cambios. Dan Invalid URL porque jsonschema@1.5.0 choca con Node 24.22 al cargar cualquier comando de backend/commands/. Regeneré el documento con un script temporal que llama a la misma función que usa el comando, y lo borré después. El diff solo añade lo del DELETE. El CI que ejecute openapi:check puede fallar por esto mismo.
- El CLAUDE.md se ha quedado atrás: dice que no hay fichero OpenAPI que generar, pero docs/api/openapi.json está versionado y hay que regenerarlo.
- La spec no recoge el borrado. openspec/specs/tasks/spec.md no tiene ningún requisito sobre borrar, y según el ADR 0001 la spec manda sobre el código. El comportamiento lo saqué de la historia E2-10 y lo anoté así en el README.
- Falta la parte de interfaz: E2-10 exige además una confirmación en pantalla antes de borrar, que no está construida.
