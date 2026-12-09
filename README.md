# wrong-nebula / skills

Open agent skills for the **[wrong.systems](https://wrong.systems)** Rust/WASM 3D creative stack (`sculta`, `bonedry`, `flareup`).

Works with **Claude Code**, **Codex**, **Antigravity**, and any agent supporting the [Agent Skills](https://agentskills.io) format.

## Install

### One-command install (Claude Code, Codex, Antigravity, Cursor)

```bash
npx skills add wrong-nebula/skills
```

### Direct mirror on `wrong.systems`

- Short URL: `https://wrong.systems/sprite-stack.md`
- Canonical Agent Skills Discovery URL: `https://wrong.systems/.well-known/agent-skills/sprite-stacking-stack/SKILL.md`

### Manual install

```bash
# Claude Code
mkdir -p ~/.claude/skills/sprite-stacking-stack && curl -fsSL https://wrong.systems/sprite-stack.md -o ~/.claude/skills/sprite-stacking-stack/SKILL.md

# Codex
mkdir -p ~/.codex/skills/sprite-stacking-stack && curl -fsSL https://wrong.systems/sprite-stack.md -o ~/.codex/skills/sprite-stacking-stack/SKILL.md

# Antigravity (project-local)
mkdir -p .agents/skills/sprite-stacking-stack && curl -fsSL https://wrong.systems/sprite-stack.md -o .agents/skills/sprite-stacking-stack/SKILL.md
```

## Available Skills

| Skill | Stack | What it builds |
| :--- | :--- | :--- |
| [`sprite-stacking-stack`](./skills/sprite-stacking-stack/SKILL.md) | `sculta` · `bonedry` · `flareup` | 3D-authored, physically animated, destructible sprite-stacking slice strips, multi-angle sprite sheets, interactive web viewers, GIFs, or 60fps videos for any subject. |

## Links

- Site & Engine Docs: [wrong.systems](https://wrong.systems)
- Sculta (watertight 3D CAD): [github.com/wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
- BoneDry (rigging & kinematics): [github.com/wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry)
- Agent Skills Discovery Index: [wrong.systems/.well-known/agent-skills/index.json](https://wrong.systems/.well-known/agent-skills/index.json)
