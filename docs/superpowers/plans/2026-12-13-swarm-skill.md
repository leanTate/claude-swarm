# Skill "swarm" — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Skill de Claude Code que coordina varios subagentes programando en paralelo en el mismo repo, con modelo por tarea y un tablero compartido en `.swarm/`.

**Architecture:** Una skill en prosa (`SKILL.md`) que guía al orquestador, más dos archivos de apoyo que el orquestador copia/usa: plantilla del tablero y plantilla del prompt de subagente. Sin código ejecutable: la "prueba" es correr escenarios reales con subagentes (método de superpowers:writing-skills).

**Tech Stack:** Markdown, Claude Code Agent tool (`model`, `run_in_background`).

**Spec:** `docs/superpowers/specs/2026-12-13-swarm-skill-design.md`

## Global Constraints
- Enfoque A: todos los agentes en la misma carpeta; sin worktrees, ramas ni merges.
- `.swarm/board.md` lo escribe solo el orquestador; `.swarm/agents/<id>.md` solo su agente.
- Archivos reservados sin solapamiento entre tareas.
- Ruteo: `haiku` = búsqueda/mecánico/docs; `sonnet` = implementación/tests/refactor acotado; `opus` = diseño/arquitectura/bugs difíciles/revisión final.
- Máx. ~4 subagentes en paralelo.
- No usar enjambre si la tarea no tiene ~3+ partes independientes.
- Subagentes no hacen commits; corren solo tests de sus archivos. Suite completa la corre el orquestador al final.
- `.swarm/` se agrega al `.gitignore` del repo destino.
- Skill vive en `skills/swarm/`; se instala copiando/enlazando a `~/.claude/skills/swarm/`.

## Review Focus
1. Un agente necesita un archivo reservado por otro → lo anota como pedido, no lo edita; el orquestador reasigna o crea tarea.
2. Un agente termina sin actualizar sus notas o falla → el orquestador marca la tarea `bloqueada` y decide relanzar una vez o hacerla con otra tarea; no se queda esperando.
3. Tarea chica (1–2 partes) → la skill dice explícitamente no usar enjambre.
4. Quedó un `.swarm/` de una corrida anterior → el orquestador lo archiva/borra antes de empezar, no lo mezcla.
5. El repo no tiene tests o build → el cierre lo dice al usuario en vez de afirmar "todo pasa".

Cada punto se prueba en el escenario de la Task 3.

---

### Task 1: Plantillas del tablero y del prompt de subagente

**Files:**
- Create: `skills/swarm/board-template.md`
- Create: `skills/swarm/agent-prompt.md`

**Interfaces:**
- Produces: `board-template.md` con secciones `## Objetivo`, `## Tareas` (tabla con columnas `id | descripción | modelo | archivos reservados | depende de | estado`), `## Log del orquestador`. Estados válidos: `pendiente | en curso | hecha | bloqueada`.
- Produces: `agent-prompt.md` con placeholders `{{ID}}`, `{{TAREA}}`, `{{ARCHIVOS}}`, `{{SWARM_DIR}}` (ruta absoluta) y las reglas del subagente del spec, más el formato de `.swarm/agents/<id>.md`: `## Estado`, `## Haciendo ahora`, `## Decisiones`, `## Descubrimientos para otros`, `## Pedidos`.

- [ ] **Step 1:** Escribir `board-template.md` con las secciones y la tabla de arriba, con una fila de ejemplo.
- [ ] **Step 2:** Escribir `agent-prompt.md` con placeholders, reglas (leer tablero al empezar y antes de cambios grandes; editar solo `{{ARCHIVOS}}`; pedidos en notas; tests solo propios; sin commits; terminar con estado `hecha` o `bloqueada` + motivo) y el formato de notas.
- [ ] **Step 3:** Verificar: `grep -c "{{" skills/swarm/agent-prompt.md` ≥ 4 y que cada regla del spec aparece.
- [ ] **Step 4:** Commit `feat: plantillas de tablero y prompt de subagente`.

### Task 2: `SKILL.md` del orquestador

**Files:**
- Create: `skills/swarm/SKILL.md`
- Create: `README.md` (instalación: copiar/enlazar `skills/swarm` a `~/.claude/skills/swarm`)

**Interfaces:**
- Consumes: las dos plantillas de Task 1 (referenciadas por ruta relativa al directorio de la skill).
- Produces: frontmatter `name: swarm`, `description:` que arranca con "Use when" y menciona varios agentes programando en paralelo en el mismo repo.

- [ ] **Step 1 (RED, según writing-skills):** En un repo de prueba en el scratchpad (3 módulos chicos + tests), pedirle a un subagente `sonnet` *sin la skill* "implementá X, Y, Z en paralelo con subagentes". Anotar qué hace mal (solapa archivos, no hay tablero, todo en un modelo, etc.).
- [ ] **Step 2:** Escribir `SKILL.md`: cuándo usar / cuándo no (≥3 partes); flujo de 5 pasos del spec (decidir, planificar con reservas sin solapamiento, lanzar ≤4 en background con `model`, al terminar cada uno actualizar tablero y desbloquear, cierre con suite completa); tabla de ruteo; preparación de `.swarm/` (limpiar corrida previa, `.gitignore`); manejo de pedidos y de agentes que fallan (relanzar una vez, si no `bloqueada`). Atacar específicamente los fallos del Step 1.
- [ ] **Step 3:** Escribir `README.md`.
- [ ] **Step 4:** Commit `feat: skill swarm`.

### Task 3: Escenario de validación (GREEN)

**Files:** ninguno en el repo; repo de prueba en el scratchpad.

- [ ] **Step 1:** Mismo pedido del Task 2 Step 1, ahora con la skill cargada. Verificar: `.swarm/board.md` existe con tabla y modelos variados; un `.swarm/agents/<id>.md` por tarea; ningún archivo editado por dos agentes (comparar reservas vs. archivos tocados en notas); suite completa corrida al final.
- [ ] **Step 2:** Escenarios de Review Focus: (1) tarea donde un agente necesita un archivo ajeno; (3) pedido de 1 parte → no lanza enjambre; (4) `.swarm/` viejo presente; (5) repo sin tests. (2) se verifica por lectura del `SKILL.md`.
- [ ] **Step 3:** Si algo falla, ajustar `SKILL.md`/plantillas y repetir solo ese escenario. Commit `fix: ...` por ajuste.
