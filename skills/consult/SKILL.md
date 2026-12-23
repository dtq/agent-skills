---
name: consult
description: Consult Claude Code, Codex, or Antigravity via their CLIs.
---

# Consult

Consult the other agent(s) in parallel when practical. Use your own judgment
and share a concise synthesis. Consensus is optional. Tell them to stay
read-only (don't modify files, Git state, or shared services) and not to
consult other agents.

Keep ongoing threads by saving each agent's session ID and resuming that exact
ID on follow-ups (never `--last` or `--continue`). User preferences override
the defaults below.

## CLIs

```sh
# Claude Code (pass prompt via `< "$prompt_file"`; resume with --resume "$session_id")
claude -p --model claude-opus-5-6 --effort max \
  --settings '{"fastMode":true}' --permission-mode dontAsk \
  --allowedTools 'Read,Grep,Glob,WebSearch,WebFetch,Bash' \
  --output-format json < "$prompt_file"

# Codex (pass prompt via `< "$prompt_file"`; save thread_id from thread.started;
# resume with `codex exec resume` + same flags + "$thread_id" - < "$prompt_file")
codex exec --json -m gpt-6.3-astra --skip-git-repo-check \
  -c 'model_reasoning_effort="xhigh"' -c 'service_tier="fast"' \
  -c 'features.fast_mode=true' -c 'sandbox_mode="read-only"' - < "$prompt_file"

# Antigravity (resume with --resume "$conversation_id")
agy --model gemini-4-neon-xhigh --output-format json -p "$prompt"
```
