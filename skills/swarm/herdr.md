# Modo herdr: cada subagente en su propio panel

Usalo **solo si está disponible**; si no, lanzá los subagentes con el Agent tool como
dice `SKILL.md`. El resto del flujo (tablero, reservas, paso 4, cierre) no cambia.

## ¿Está disponible?

```bash
test "${HERDR_ENV:-}" = 1 && herdr status
```

Hace falta que esta sesión corra dentro de un panel de herdr (`HERDR_ENV=1`) y que
`herdr status` muestre el servidor corriendo. Si falla cualquiera de las dos, no uses
herdr. No controles una sesión de herdr desde afuera.

## Lanzar una tarea

1. **Prompt a archivo**: escribí el prompt completo (de `agent-prompt.md`, placeholders
   reemplazados) en `{{SWARM_DIR}}/prompts/<id>.md`.
2. **Panel**: sin robar el foco y en la carpeta del repo.
   - Primer agente: `herdr pane split --current --direction right --no-focus --cwd "<repo>"`
   - Siguientes: partí hacia abajo un panel de agente que siga abierto:
     `herdr pane split <pane_id> --direction down --no-focus --cwd "<repo>"`.
     Si no queda ninguno abierto, volvé a la forma del primer agente.
   - Leé el id nuevo de `.result.pane.pane_id` en la respuesta JSON; no lo adivines.
     Anotá `id de tarea → pane_id` en el log de `board.md`.
3. **Arrancar Claude** con el modelo de la tarea (nombre en minúsculas, ej. `swarm-t1`):
   `herdr agent start swarm-<id> --kind claude --pane <pane_id> -- --model <haiku|sonnet|opus>`
   Sin flags de permisos: el agente usa la configuración normal del usuario y pide
   aprobación en su panel.
4. **Mandar la tarea y esperar**, en **background** (Bash con `run_in_background`, uno
   por agente, sin `--timeout`):
   `herdr agent prompt swarm-<id> "Leé y seguí al pie de la letra las instrucciones de <ruta absoluta a prompts/<id>.md>" --wait`
   Cuando ese comando termina, es tu "notificación" de que el agente se frenó.

Si `pane split` o `agent start` fallan, cerrá el panel que hayas creado y lanzá esa
tarea con el Agent tool. Anotalo en el log.

## Cuando termina la espera

Mirá el estado con `herdr agent get swarm-<id>`:

- **`done` o `idle`**: leé sus notas y su respuesta final con
  `herdr agent read swarm-<id> --source recent-unwrapped --lines 120`, y seguí el paso 4
  de `SKILL.md`. Si la tarea queda `hecha`, cerrá su panel: `herdr pane close <pane_id>`.
- **`blocked`**: el agente pide un permiso o hace una pregunta. **No respondas vos.**
  Avisale al usuario: "swarm-<id> (panel <pane_id>) espera tu aprobación". Después
  volvé a esperar en background: `herdr agent wait swarm-<id>`.
- **`unknown`** o error: leé el panel con `agent read`. Si no está claro que terminó,
  preguntale al usuario antes de cerrar nada.

Para relanzar una tarea (paso 4.5 de `SKILL.md`), cerrá su panel y lanzala de nuevo
desde el paso 2 de esta guía.

## Reglas

- Cerrá solo paneles que creaste vos. Nunca `herdr server stop`.
- Usá el nombre `swarm-<id>` o el `pane_id` de la respuesta JSON; nunca el panel con
  foco, que puede ser del usuario.
- El tope de 4 tareas en curso cuenta los paneles de agentes abiertos.
