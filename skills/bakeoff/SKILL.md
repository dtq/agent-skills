---
name: bakeoff
description: Run Claude Code, Codex, and Antigravity in parallel worktrees to implement a task, then compare and pick the simplest, cleanest solution. Use only when the user asks for a bakeoff.
---

# Bakeoff

The goal is the simplest, cleanest, most intuitive implementation that gets
the job done. Simplicity is the whole point — avoid overengineering. Have all
three agents implement the change independently (including a fresh CLI session
of your own model so you can judge independently).

Give each agent its own folder outside `/tmp` (e.g. `~/bakeoff-<id>/codex/`)
with a detached worktree of each repo involved. Start all three from the same
code, including uncommitted and untracked changes, without touching the user's
index, branches, or stash.

Send all three the same brief: the goal above and what the change must do, but
not how. Use repo-relative paths, because absolute ones lead back to the main
checkout. Tell them to follow each repo's `AGENTS.md`, stay in their folder,
leave Git state, simulators, and shared services alone, and not consult other
agents.

Judge the actual changes rather than the summaries, and verify they work.
Prefer one winner, and if what you learned from all three reveals a clearly
simpler version (or a clean fix for the winner), verify it the same way and
offer it alongside the winner. Save session IDs in case you want to iterate
with a candidate before applying. Once the user approves, apply the chosen
result as unstaged changes without overwriting their edits, then clean up.

## CLIs

Use the commands in `~/.agents/skills/consult/SKILL.md`, run from each agent's
folder, with these changes:

- **Claude Code:** `--permission-mode auto --permission-prompts none` replaces
  `--permission-mode dontAsk --allowedTools ...`.
- **Codex:** `-c 'sandbox_mode="workspace-write"' -c 'approval_policy="on-request"' -c 'approvals_reviewer="auto_review"'`
  replaces `-c 'sandbox_mode="read-only"'`.
- **Antigravity:** add `--mode auto`. Denied actions still exit `0`, so check
  stderr.
