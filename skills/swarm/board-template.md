# Tablero del enjambre

> Este archivo lo escribe SOLO el orquestador. Los subagentes lo leen y escriben
> únicamente en `.swarm/agents/<id>.md`.

## Objetivo

<qué pidió el usuario, en una o dos líneas>

## Contrato de interfaces

Nombres y firmas que una tarea expone y otra usa. Los agentes codifican contra esto.

- `src/dates.py`: `parse_date(s: str) -> date` — lanza `ValueError` si el formato es inválido

## Tareas

Estados: `pendiente | en curso | hecha | bloqueada`

| id | descripción | modelo | archivos reservados | depende de | estado |
|----|-------------|--------|---------------------|------------|--------|
| T1 | Ejemplo: implementar `parse_date` en el módulo de fechas | sonnet | `src/dates.py`, `tests/test_dates.py` | — | pendiente |

## Log del orquestador

- <hora> — <qué pasó: lanzada T1, T2 pidió `src/utils.py`, reasigné a T2, etc.>
