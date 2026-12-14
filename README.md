# claude-swarm

A Claude Code skill for coding with a swarm of subagents working in parallel on the
same repo. Each subagent gets the model that fits its task (`haiku`/`sonnet`/`opus`),
and they all coordinate through a shared board in `.swarm/` of the repo where it runs,
so no work gets done twice and no file is edited by two agents.

## Installation

From Claude Code:

```
/plugin install swarm --marketplace leanTate/claude-swarm
```

Or from a local copy of the repo:

```
/plugin marketplace add C:\path\to\claude-swarm
/plugin install swarm@swarm-skill
```

Manually, without the plugin: copy or symlink `skills/swarm` into your user skills folder:

```powershell
# copy
Copy-Item -Recurse skills\swarm $HOME\.claude\skills\swarm
# or symlink (requires developer mode or admin)
New-Item -ItemType SymbolicLink -Path $HOME\.claude\skills\swarm -Target (Resolve-Path skills\swarm)
```

## Usage

In any repo, ask Claude something like: "use swarm to implement X, Y and Z".

## Files

- `skills/swarm/SKILL.md`: orchestrator instructions.
- `skills/swarm/board-template.md`: format of the `.swarm/board.md` board.
- `skills/swarm/agent-prompt.md`: prompt for each subagent and the format of its notes.
- `skills/swarm/herdr.md`: herdr mode (each subagent runs in its own terminal through
  `hc`, when Claude runs inside [herdr](https://herdr.dev) core).
- `docs/superpowers/`: design and plan.

The skill's own instructions are written in Spanish.
