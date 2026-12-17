# god-coding-agent

Claude Code plugin: **Fable orchestrates, Codex (GPT-6.3 Astra) grinds.**

- `/god-coding-agent <task>` — classifies the task and runs one of three workflows (Orchestrate/Grind, Stuck Loop Escape, Prototype → Hardening).
- `god-routing` skill — standing routing rules Claude applies automatically on coding work, even without the command.
- `templates/CLAUDE.md.snippet` — per-project rules block; the command offers to append it.

## Requirements
The OpenAI Codex plugin for Claude Code:
```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/codex:setup
```

## Install
Push this folder to a GitHub repo, then in Claude Code:
```
/plugin marketplace add <github-user>/god-coding-agent
/plugin install god-coding-agent@god-coding-agent-marketplace
```
Or locally: `/plugin marketplace add /path/to/god-coding-agent`.

Installed at user scope, it applies to every project.

## Notes
- The command pins `model: claude-fable-5-2` in its frontmatter. Remove that line to use whatever model the session is on.
- `/codex:transfer` is used only if your Codex plugin version provides it; otherwise the command writes a handoff summary for `codex resume`.
