# swarm-skill

Skill de Claude Code para programar con un enjambre de subagentes en paralelo sobre el
mismo repo: cada uno con el modelo acorde a su tarea (`haiku`/`sonnet`/`opus`) y todos
coordinados por un tablero compartido en `.swarm/` del repo donde se usa.

## Instalación

Desde Claude Code:

```
/plugin install swarm --marketplace leanTate/claude-swarm
```

O desde una copia local del repo:

```
/plugin marketplace add C:\ruta\a\swarm-skill
/plugin install swarm@swarm-skill
```

A mano, sin plugin: copiá o enlazá `skills/swarm` a tu carpeta de skills de usuario:

```powershell
# copia
Copy-Item -Recurse skills\swarm $HOME\.claude\skills\swarm
# o enlace (requiere modo desarrollador o admin)
New-Item -ItemType SymbolicLink -Path $HOME\.claude\skills\swarm -Target (Resolve-Path skills\swarm)
```

## Uso

En cualquier repo, pedile a Claude algo como: "usá swarm para implementar X, Y y Z".

## Archivos

- `skills/swarm/SKILL.md`: instrucciones del orquestador.
- `skills/swarm/board-template.md`: formato del tablero `.swarm/board.md`.
- `skills/swarm/agent-prompt.md`: prompt de cada subagente y formato de sus notas.
- `skills/swarm/herdr.md`: modo herdr (cada subagente en su propio panel, si Claude
  corre dentro de [herdr](https://herdr.dev)).
- `docs/superpowers/`: diseño y plan.
