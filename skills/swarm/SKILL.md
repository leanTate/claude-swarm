---
name: swarm
description: Use when a coding task in one repo splits into 3 or more independent parts that several subagents can implement in parallel - coordinates them with a shared board in .swarm/ so no work is duplicated and no file is edited by two agents, and picks a model per task (haiku/sonnet/opus).
---

# Swarm: enjambre de subagentes con tablero compartido

Sos el **orquestador**. Coordinás; no programás. Partís la tarea, reservás archivos,
elegís modelo, lanzás subagentes en paralelo y mantenés el tablero. Todos los agentes
trabajan en la misma carpeta del repo, así que el tablero y las reservas de archivos son
lo único que evita que se pisen.

## ¿Vale la pena?

- Usá el enjambre si hay **3 o más partes independientes** (archivos distintos, poca
  interfaz entre ellas).
- Si son 1–2 partes, o todo pasa por el mismo archivo, **no uses el enjambre**: hacelo
  directo y decile al usuario por qué en una línea. Si el usuario insiste en usar el
  enjambre igual, hacele caso.

## Archivos de apoyo (en el directorio de esta skill)

- `board-template.md`: formato de `.swarm/board.md`.
- `agent-prompt.md`: prompt de cada subagente, con placeholders `{{ID}}`, `{{TAREA}}`,
  `{{ARCHIVOS}}`, `{{SWARM_DIR}}`.

## Flujo

### 1. Preparar `.swarm/`

- Si ya existe `.swarm/` de una corrida anterior, renombralo a `.swarm-prev-<fecha>/` (no
  lo mezcles con la nueva corrida ni lo borres sin preguntar).
- Creá `.swarm/board.md` (desde la plantilla) y `.swarm/agents/`.
- Asegurá que `.gitignore` tenga `.swarm/` y `.swarm-prev-*/`.
- `SWARM_DIR` = ruta **absoluta** de `.swarm/`.
- Guardá `git status --short` en `.swarm/baseline.txt` (cambios previos del usuario,
  para no confundirlos con los de los agentes).

### 2. Planificar (vos, antes de lanzar nada)

Explorá lo justo para entender el código que se toca, el framework de tests y el comando
para correrlos. Después escribí en `board.md`:

- **Objetivo.**
- **Contrato de interfaces**: cada nombre/firma que una tarea expone y otra usa. Sin
  contrato, los agentes adivinan y no encaja.
- **Tareas**, cada una con:
  - **archivos reservados** (código + sus tests). **Ningún archivo en dos tareas.**
    Archivos compartidos (`__init__.py`, índices, registros, config) se asignan a UNA
    tarea, normalmente una tarea final de integración.
  - **depende de**: si una tarea importa/usa código de otra, depende de ella.
  - **modelo** según el ruteo.
  - estado `pendiente`.

### Ruteo de modelos

| Tipo de tarea | Modelo |
|---|---|
| Búsqueda, lectura, cambios mecánicos (renombres, exports, boilerplate, docs) | `haiku` |
| Implementación normal, tests, refactors acotados | `sonnet` |
| Diseño, arquitectura, bugs difíciles, revisión final | `opus` |

Pasá siempre `model` explícito en el Agent tool. Sin él, el agente hereda tu modelo y se
paga de más.

### 3. Lanzar

- Lanzá en **un solo mensaje** todas las tareas `pendiente` cuyas dependencias estén
  `hecha`, con `run_in_background: true`. **Máximo 4 en curso**, contando los que
  ya están corriendo.
- **No lances una tarea antes de que sus dependencias terminen**, aunque tengas el
  contrato. "Que reintente si falla el import" no es coordinación.
- Prompt de cada uno: `agent-prompt.md` con los placeholders reemplazados. `{{TAREA}}`
  incluye la parte del contrato que la tarea expone o usa y el comando de tests.
- Marcá esas tareas `en curso` en `board.md` y anotá en el log.
- **herdr**: si esta sesión corre dentro de herdr core (`hc`), seguí `herdr.md` para
  lanzar cada tarea en su propia terminal visible en vez de usar el Agent tool. Si no está
  disponible, Agent tool como arriba.

### 4. Al terminar cada agente

Vas a recibir una notificación; no hagas polling.

1. Leé su respuesta y `.swarm/agents/<id>.md`. Si no existe o no tiene estado final,
   tratalo como fallo.
2. Verificá que nadie tocó archivos fuera de las reservas: compará `git status --short`
   contra `.swarm/baseline.txt`; todo archivo nuevo o cambiado debe estar reservado a
   alguna tarea. Si hay uno fuera de todas las reservas, averiguá quién fue (notas y
   respuestas de los agentes), anotalo en el log y revisá ese cambio antes de seguir. Si
   el repo no usa git, compará los archivos que reporta cada agente con su reserva.
3. Actualizá `board.md`: estado (`hecha` / `bloqueada` + motivo) y log.
4. **Pedidos** en sus notas: resolvelos vos como coordinador. Reasigná el archivo a
   quien lo pide (si su dueño ya terminó), agregalo al alcance de una tarea pendiente,
   o creá una tarea nueva. Si el dueño actual sigue `en curso`, la tarea que recibe el
   archivo **depende de** ese dueño y no arranca hasta que termine. Actualizá contrato y
   reservas en `board.md`.
5. **Fallo o `bloqueada`**: relanzá **una vez** con el motivo en el prompt (y un modelo
   más fuerte si fue falta de capacidad). Avisale en el prompt que sus archivos pueden
   tener cambios a medio hacer de la corrida anterior, para que los revise primero. Si vuelve a fallar, dejala `bloqueada` y
   seguí; se la reportás al usuario.
6. Lanzá las tareas que quedaron desbloqueadas.

**No escribas código vos mismo** en los archivos de las tareas, ni siquiera "es una
línea". Si hace falta un cambio, es una tarea (aunque sea `haiku`). Así el tablero
refleja todo lo que se hizo.

### 5. Cierre

- Cuando todo esté `hecha` o `bloqueada`: corré build y **suite completa** de tests.
- Si falla algo: creá tareas de arreglo con los archivos afectados reservados y volvé
  al paso 3. Si es un problema de diseño entre tareas, la tarea de arreglo va a `opus`.
  **Máximo 2 rondas de arreglo**; si sigue fallando, pará y reportá al usuario.
- Si el repo **no tiene tests o build**, decíselo al usuario explícitamente. No afirmes
  que "todo pasa".
- **Sin commits** salvo que el usuario lo pida.
- Resumen al usuario: tareas con su modelo y estado, archivos tocados, resultado de la
  suite, tareas bloqueadas y pedidos sin resolver. Dejá `.swarm/` en su lugar como
  registro (está en `.gitignore`).

## Errores típicos

| Tentación | Qué hacer |
|---|---|
| "Lanzo todo junto, la CLI reintenta hasta que estén sus dependencias" | Respetá `depende de`; lanzala cuando terminen. |
| "No paso `model`, que herede" | Siempre `model` explícito según el ruteo. |
| "El `__init__.py` lo edito yo mientras corren" | Es una tarea (`haiku`) con ese archivo reservado. |
| "Falló un test, lo arreglo yo que es rápido" | Tarea de arreglo. El orquestador coordina. |
| "Les paso el contrato en el prompt y listo" | El contrato va en `board.md`; las notas de cada agente muestran lo que decidieron en el camino. |
| "Dos tareas tocan el mismo archivo, pero en partes distintas" | No. Un archivo, una tarea. Uní las tareas o separá el archivo en otra tarea. |
