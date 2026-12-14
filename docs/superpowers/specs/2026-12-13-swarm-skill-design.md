# Skill "swarm" — diseño

## Intención
Una skill de Claude Code para programar en un repo con varios subagentes en paralelo.
Cada subagente usa el modelo acorde a su tarea, y todos comparten un tablero para
saber qué hace cada uno: nadie repite trabajo ni pisa archivos de otro.

## Objetivos
- El orquestador (Claude principal) parte la tarea en subtareas independientes.
- Cada subtarea tiene modelo asignado y archivos reservados.
- Tablero compartido en `.swarm/` legible y escribible por todos.
- Los agentes trabajan en paralelo en la misma carpeta, sin tocar archivos ajenos.

## No-objetivos
- Worktrees, ramas por agente o merges (se descartó, ver Enfoques).
- Servicios externos o bases de datos como tablero.
- Reintentos automáticos en loop.

## Anti-objetivos (fracaso aunque "funcione")
- Dos agentes editando el mismo archivo.
- El orquestador haciendo el trabajo él mismo en vez de coordinar.
- Usar el enjambre para tareas chicas donde cuesta más que hacerlo solo.

## Enfoques considerados
- **A. Todos en la misma carpeta + tablero en `.swarm/`** — elegido por el usuario.
  Simple, cada uno ve el código de los otros al instante. Riesgo: tests/build rotos
  por trabajo a medio hacer de otro; se mitiga abajo.
- B. Worktree por agente + tablero compartido + merge final. Más aislado, más pasos.
- Tablero externo (DB/servicio): descartado, agrega dependencias sin ganancia.

## Diseño

### Ubicación
- Skill en `skills/swarm/SKILL.md` en este repo; se instala copiándola o
  enlazándola a `~/.claude/skills/swarm/`. *(decisión mía)*

### Tablero (`.swarm/`)
- `.swarm/board.md` — **solo lo escribe el orquestador**. Objetivo general y una
  tabla de tareas: id, descripción, modelo, archivos reservados, depende de, estado
  (`pendiente | en curso | hecha | bloqueada`).
- `.swarm/agents/<id>.md` — **solo lo escribe su agente**. Qué está haciendo,
  decisiones tomadas, cosas descubiertas útiles para otros, pedidos a otros
  (p. ej. "necesito que T2 exporte `foo`").
- Un escritor por archivo => no hay carreras al escribir el tablero.
- `.swarm/` se agrega a `.gitignore`. *(decisión mía)*

### Flujo
1. **Decidir si vale la pena**: si la tarea no tiene al menos ~3 partes independientes,
   no usar enjambre y hacerlo directo. *(decisión mía)*
2. **Planificar**: el orquestador explora lo justo, parte en subtareas con archivos
   reservados **sin solapamiento**, asigna modelo, escribe `board.md`.
3. **Lanzar** en paralelo (máx. ~4 a la vez, *decisión mía*) las tareas sin
   dependencias pendientes, con el Agent tool y `model` según la tabla de ruteo.
   El prompt de cada agente incluye: su id, su tarea, sus archivos, la ruta del
   tablero y las reglas.
4. **Al terminar cada agente** (notificación): el orquestador actualiza `board.md`,
   lee sus notas, resuelve pedidos (reasignar archivos, crear tarea nueva) y lanza
   las tareas que se desbloquearon.
5. **Cierre**: el orquestador corre build + suite completa de tests, corrige o
   lanza tareas de arreglo, y resume al usuario.

### Reglas para cada subagente
- Leer `board.md` y todas las notas en `.swarm/agents/` al empezar y antes de
  cada cambio grande.
- Editar **solo** sus archivos reservados. Si necesita otro, lo anota como pedido
  en sus notas y sigue con lo que pueda, o termina con estado `bloqueada`.
- Actualizar sus notas al empezar, ante cada decisión relevante y al terminar.
- Correr solo los tests de sus archivos; la suite completa la corre el orquestador
  al final (mitiga el riesgo del enfoque A).
- No hacer commits; el orquestador decide.

### Ruteo de modelos
| Tipo de tarea | Modelo |
|---|---|
| Búsqueda, lectura, cambios mecánicos (renombres, boilerplate, docs) | `haiku` |
| Implementación normal, tests, refactors acotados | `sonnet` |
| Diseño, arquitectura, bugs difíciles, revisión final | `opus` |

### Modo herdr (agregado)
Objetivo: ver a cada subagente trabajando en su propia terminal de herdr, solo si está
disponible.

- **Disponible** = la sesión del orquestador corre dentro de herdr core
  (`HC_TERMINAL_ID` definido) y `hc server status` responde. Si no, o si falla el
  arranque de un agente: modo normal (Agent tool) para esa tarea, sin frenar el enjambre.
- **Un Claude real por tarea** (pedido del usuario: lanzar sesiones con `hc`):
  `hc run --bg --name swarm-<id> --cwd <repo> --no-notify --no-parent -- claude --model <modelo> "<leé y seguí prompts/<id>.md>"`.
- **Paneles visibles** (pedido del usuario: ver todos los agentes a la vez): cada
  terminal `swarm-*` recibe un panel con `herdr-app do terminal.keep`; orquestador a la
  izquierda, agentes apilados a la derecha, paneles parejos, foco siempre devuelto al
  orquestador.
- **Prompt por archivo**: el prompt completo (de `agent-prompt.md`) se escribe en
  `.swarm/prompts/<id>.md`; al agente se le manda solo "Leé y seguí
  `<ruta absoluta>`". Evita pegar textos largos multilínea por la terminal.
- **Espera**: un `hc wait swarm-<id>` en background por agente; su salida reemplaza la
  notificación del Agent tool.
  - `done` con turno ≥ 1 → leer notas + `hc read`, seguir el flujo normal (paso 4).
  - `idle` con turno 0 → todavía arranca; volver a esperar.
  - `blocked`, o timeout con un diálogo en pantalla → el orquestador NO responde: le
    avisa al usuario qué terminal lo necesita y vuelve a esperar.
- **Permisos**: los agentes de los paneles usan la configuración de permisos normal
  del usuario; las aprobaciones se dan en el panel. *(elegido por el usuario)*
- **Cierre de terminales**: cuando una tarea se procesa como `hecha`, el orquestador
  la cierra con `hc kill` + `hc rm` (solo terminales `swarm-*` que creó él). Las notas quedan en `.swarm/`.
  *(decisión mía)*
- Se documenta en `skills/swarm/herdr.md`; `SKILL.md` lo referencia en el paso 3.

## Lo que queda para quien lo construya
- Redacción exacta del `SKILL.md` y del prompt plantilla para subagentes.
- Formato exacto de las tablas del tablero.
- Probar la skill en un repo de ejemplo (según superpowers:writing-skills).
