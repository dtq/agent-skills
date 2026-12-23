# Agent Skills

Shared skills (`skills/consult`, `skills/bakeoff`) discovered natively by
Antigravity and Codex from `~/.agents/skills/`, and symlinked for Claude Code.

## Setup on a new Mac

Ensure `~/.agents` is absent or empty, then run:

```sh
gh repo clone agent-skills ~/.agents
mkdir -p ~/.claude/skills
for s in ~/.agents/skills/*; do ln -sfn "$s" ~/.claude/skills/"$(basename "$s")"; done
```

## Updating

```sh
git -C ~/.agents pull
```

Re-run the `for s in ...` loop above whenever a new skill directory is added
(edits to existing skills update automatically).
