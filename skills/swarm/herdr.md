# Modo herdr: cada subagente en su propia terminal (`hc`, herdr core)

Usalo **solo si está disponible**; si no, lanzá los subagentes con el Agent tool como
dice `SKILL.md`. El resto del flujo (tablero, reservas, paso 4, cierre) no cambia.

## ¿Está disponible?

```bash
test -n "${HC_TERMINAL_ID:-}" && hc server status
```

Hace falta que esta sesión corra dentro de una terminal de herdr core
(`HC_TERMINAL_ID` definido) y que `hc server status` responda. Si falla cualquiera de
las dos, no uses este modo.

## Lanzar una tarea

1. **Prompt a archivo**: escribí el prompt completo (de `agent-prompt.md`, placeholders
   reemplazados) en `{{SWARM_DIR}}/prompts/<id>.md`.
2. **Arrancar Claude** en una terminal nueva, en la carpeta del repo, con el modelo de
   la tarea y la tarea como primer mensaje (nombre en minúsculas, ej. `swarm-t1`):

   ```bash
   hc run --bg --json --name swarm-<id> --cwd "<repo>" --no-notify --no-parent -- \
     claude --model <haiku|sonnet|opus> "Leé y seguí al pie de la letra las instrucciones de <ruta absoluta a prompts/<id>.md>"
   ```

   Sin flags de permisos: el agente usa la configuración normal del usuario y pide
   aprobación en su terminal. `--no-notify` evita que `hc` escriba avisos en tu propia
   entrada (se confundirían con mensajes del usuario).
3. **Mostrarlo en un panel** para que el usuario vea todos los agentes a la vez: el
   orquestador queda a la izquierda y los agentes apilados en una columna a la derecha.
   Solo si la ventana responde (`herdr-app status`); si no, seguí sin paneles.
   - `terminal.keep` abre el panel al lado del **panel con foco** y le pasa el foco,
     así que primero enfocá el panel correcto:
     - Primer agente: `herdr-app do pane.focus --terminal "$HC_TERMINAL_ID"` y después
       `herdr-app do terminal.keep --terminal <address> --place right`.
     - Siguientes: enfocá el panel de agente abierto que **menos veces partiste** (el
       más viejo si empatan; así los paneles quedan parejos):
       `herdr-app do pane.focus --terminal <address de ese agente>` y después
       `herdr-app do terminal.keep --terminal <address nuevo> --place down`.
   - `<address>` sale del JSON de `hc run` (ej. `t2z`).
   - El panel se crea de forma asíncrona (`"pending": true`) y el primer pedido justo
     después de `hc run` a veces no llega. Revisá con `herdr-app ls` que la terminal
     tenga `pane` (unos 3 s); si no, repetí el `pane.focus` + `terminal.keep` una vez.
     Si sigue sin panel, el agente igual trabaja: seguí y anotalo en el log.
   - **Siempre** devolvé el foco al final: `herdr-app do pane.focus --terminal "$HC_TERMINAL_ID"`,
     para que lo que escriba el usuario no vaya a un agente.
4. **Esperar** en background (Bash con `run_in_background`), uno por agente:
   `hc wait swarm-<id> --json --timeout 900`
   Cuando ese comando termina, es tu "notificación". Mirá el estado con
   `hc get swarm-<id> --json` (`status.state`, `turn`, `state`).

Si `hc run` falla, lanzá esa tarea con el Agent tool y anotalo en el log.

## Cuando termina la espera

- **`status.state` = `done`** (con `turn` ≥ 1): terminó su turno. Leé sus notas y su
  respuesta final con `hc read swarm-<id>` (las últimas ~60 líneas alcanzan) y seguí el
  paso 4 de `SKILL.md`. Si la tarea queda `hecha`, cerrá la terminal:
  `hc kill swarm-<id>` y después `hc rm swarm-<id>` (su panel se cierra solo).
- **`idle` con `turn` = 0**: todavía está arrancando. Volvé a esperar.
- **`blocked`**: pide un permiso o hace una pregunta. **No respondas vos.** Avisale al
  usuario: "swarm-<id> espera tu aprobación en su terminal". Volvé a esperar.
- **`reason` = `timeout`**: leé la pantalla con `hc read swarm-<id>`. Si hay un diálogo
  esperando respuesta (por ejemplo "Is this a project you created or one you trust?"),
  `hc` no siempre lo marca como `blocked`: avisale al usuario igual que arriba. Si
  sigue trabajando, volvé a esperar.
- **`error`** o `state` = `finished` sin estado final en sus notas: tratalo como fallo
  (paso 4.5 de `SKILL.md`).

Para relanzar una tarea, cerrala (`hc kill` + `hc rm`) y lanzala de nuevo con el mismo
nombre.

## Reglas

- Cerrá solo terminales que creaste vos (`swarm-*`). Nunca `hc server stop`.
- No respondas diálogos de un agente (`hc send` / `hc keys`) sin que el usuario lo pida.
- El tope de 4 tareas en curso cuenta las terminales `swarm-*` vivas (`hc ls`).
