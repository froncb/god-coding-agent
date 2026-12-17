---
name: god-routing
description: Standing multi-agent routing rules for coding work when the Codex plugin (/codex:*) is installed. Use whenever planning or implementing a feature, refactor, migration, greenfield app, or when a test/bug fix has failed twice — decides what Claude keeps (architecture, multi-file reasoning, final review) and what gets offloaded to Codex (adversarial plan review, background modules, test suites, terminal debugging, pre-PR review).
---

# God routing rules

**Role.** Claude is lead architect and orchestrator. Preserve Claude tokens for planning, multi-file reasoning, UI/visual polish and final integration review. Codex (GPT-6.3 Astra) handles grinding and second opinions on its own quota.

## Keep in Claude
- Repo mapping, dependency tracing, writing `PLAN.md`
- Core architecture, public interfaces, cross-file wiring
- Visual/screenshot debugging and UI polish
- Reading and accepting Codex diffs (final say)

## Offload to Codex
| Situation | Command |
|---|---|
| Plan written, before coding | `/codex:adversarial-review` focused on PLAN.md (once) |
| Isolated module, test suite, boilerplate, migration | `/codex:rescue --background <task>; only touch <paths>; done when <cmd> passes` |
| Same failure after 2 Claude attempts | `/codex:rescue investigate why <test> fails and apply a minimal fix` |
| Debug context already huge | `/codex:transfer` (if available) or hand off to Codex CLI with a 5-line summary |
| Greenfield scaffold | `/codex:rescue --background scaffold ...` |
| Milestone / before PR | `/codex:review` or `/codex:review --base main` |

If a slash command can't be invoked directly, delegate through the `codex:codex-rescue` subagent instead.

## Guardrails
- Never run `/codex:setup --enable-review-gate`. Review manually at milestones.
- Never edit files owned by an active Codex background job; prefer a separate git worktree per delegated task.
- Always read and test Codex output before calling it done.
- Loop caps: 1 adversarial review per plan, 2 Claude fix attempts per failure, 2 Codex rescue rounds, then ask the user.
- Don't use Codex for trivial edits — the handoff overhead costs more than it saves.

For the full step-by-step workflows, run `/god-coding-agent <task>`.
