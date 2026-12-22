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

A Claude Code plugin for coding with a swarm of subagents working in parallel on the
same repo. Each subagent gets the model that fits its task (`haiku`/`sonnet`/`opus`),
and they all coordinate through a shared board in `.swarm/` of the repo where it runs,
so no work gets done twice and no file is edited by two agents.

## Installation

From Claude Code:

```
/plugin marketplace add LeanTate/claude-swarm
/plugin install leafcutter@leafcutter
```

Or from a local copy of the repo:

```
/plugin marketplace add C:\path\to\claude-swarm
/plugin install leafcutter@leafcutter
```

Manually, without the plugin: copy or symlink `skills/leafcut` into your user skills folder:

```powershell
# copy
Copy-Item -Recurse skills\leafcut $HOME\.claude\skills\leafcut
# or symlink (requires developer mode or admin)
New-Item -ItemType SymbolicLink -Path $HOME\.claude\skills\leafcut -Target (Resolve-Path skills\leafcut)
```

### Upgrading from `swarm`

Versions up to 0.2.0 were installed as `swarm@swarm-skill`. Remove the old plugin and
marketplace before installing the new one, so the skill isn't loaded twice:

```
/plugin uninstall swarm@swarm-skill
/plugin marketplace remove swarm-skill
```

Then run the two installation commands above.

## Usage

Run the command with what you want built:

```
/leafcutter:leafcut implement X, Y and Z
```

Plugin commands carry the plugin name in front. With the manual install, the command is
just `/leafcut`. You can also ask Claude in plain words ("use leafcut to implement X, Y
and Z") and it picks the skill up by itself.

## Files

- `skills/leafcut/SKILL.md`: orchestrator instructions.
- `skills/leafcut/board-template.md`: format of the `.swarm/board.md` board.
- `skills/leafcut/agent-prompt.md`: prompt for each subagent and the format of its notes.
- `skills/leafcut/herdr.md`: herdr mode (each subagent runs in its own terminal through
  `hc`, when Claude runs inside [herdr](https://herdr.dev) core).
- `docs/superpowers/`: design and plan.

The skill's own instructions are written in Spanish.

## Brand

Leafcutter is the name of this workflow and of the plugin (`leafcutter`). Its skill and
command are `leafcut`. The board folder in the target repo is still `.swarm/`.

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
