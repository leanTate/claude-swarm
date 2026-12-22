<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/leafcutter-logo-dark.svg">
    <img alt="Leafcutter" src="assets/brand/leafcutter-logo-light.svg" width="360">
  </picture>
</p>

# Leafcutter (claude-swarm)

Leafcutter ants cut a leaf into pieces and each ant carries one back to the nest.
Leafcutter does the same with code: it cuts a task into independent pieces and each
subagent carries one.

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

## Brand

Leafcutter is the brand name of this workflow. The plugin and skill keep their
technical names (`swarm`, `swarm-skill`), so installation does not change.

Files in `assets/brand/`:

- `leafcutter-logo-light.svg`: logo for light backgrounds.
- `leafcutter-logo-dark.svg`: logo for dark backgrounds.
- `leafcutter-mark.svg`: the leaf mark alone, for icons and avatars.

| Color | Hex | Use |
| --- | --- | --- |
| Leaf | `#22A06B` | main color |
| Deep leaf | `#11734A` | shadows, base of the leaf |
| Sprout | `#5FD39C` | highlights |
| Ant | `#E8590C` | accent, the line of ants |
| Forest | `#0E2A22` | text on light backgrounds |
| Paper | `#F4F1EA` | text on dark backgrounds |

## License

Licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for the copyright notice.
