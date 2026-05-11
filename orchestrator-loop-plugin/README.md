# orchestrator-loop

A Claude Code plugin for **file-based multi-window agent orchestration**, refined from a working personal practice into a reusable protocol.

## What it does

Lets you split a large task across multiple Claude Code windows that coordinate through markdown files instead of direct messaging. One window plays the **orchestrator** (writes `command.md` files into per-worker folders); other windows play **workers** (run a self-terminating poll loop, pick up commands, write `report.md` back).

No external daemon. No external state store. Just files on disk and Claude's own loop discipline.

## When to use it

Read `skills/orchestrator-decision/SKILL.md` for the full criteria. Short version: use this when you have **independent parallel subtasks** that each need their own context window, and that need to report back to a central planner without bloating the main session.

Don't use it for sequential single-track work, simple delegations that fit in one session, or anything where workers need to talk to each other (they shouldn't — coordinate through the orchestrator).

## Background and design rationale

See `docs/BACKGROUND.md`. That document captures the reasoning behind every design choice — why files, why loop instead of watchdog, why hub-and-spoke, why a plugin instead of a skill or MCP server. Read it before changing the protocol.

## Components

The plugin keeps slash commands only for the two operations that need atomic / state-machine semantics. Setup operations (`init` / `handoff`) live in the protocol skill and trigger via natural-language prompts.

| Path | What it is | Triggered by |
|---|---|---|
| `skills/orchestrator-protocol/` | File format, state machine, **bootstrapping recipe**, and the **9-section handoff template**. Single source of truth for all operational protocol | Auto-loads when sessions discuss orchestrator-loop / dispatch / worker poll / handoff |
| `skills/orchestrator-decision/` | Meta-decision: when this mechanism is the right tool | Auto-loads when user describes a multi-task workflow |
| `commands/orch-dispatch.md` | `/orchestrator-loop:orch-dispatch` — atomic-write a `command.md` (with diff/preview/GUARDS); supports `status: new` and `status: stop` | User-invoked from orchestrator window |
| `commands/orch-worker-loop.md` | `/orchestrator-loop:orch-worker-loop` — one tick of the worker poll loop; wrap with `/loop 5m ...` for cadence | User-invoked from worker window |
| `agents/orchestrator.md` | Dedicated subagent for the orchestrator role; owns worker lifecycle (must dispatch `status: stop` when work is done); refuses to dispatch until given an orchestration root path and reading that root's HANDOFF.md | `claude --agent orchestrator`, then provide the orchestration root path on the first prompt |
| `docs/BACKGROUND.md` | Design rationale and decisions | Reference |

## Typical run

1. **Plan** in your normal Claude Code session until the plan is finalized.
2. **Scaffold the orchestration root** by asking the planning session: *"Scaffold an orchestrator-loop root at `<path>` with N workers"*. The protocol skill triggers and the model creates `<root>/`, `<root>/workers/worker-NN/`, `<root>/archive/`, and a placeholder `<root>/README.md`.
3. **Produce HANDOFF.md** by asking the same planning session: *"Produce HANDOFF.md for `<root>` from this plan"*. The skill triggers, the model fills the 9-section template using the planning conversation context. Review the result before closing the planning session.
4. **Launch the run** (Windows + Windows Terminal): in any Claude Code window, say *"Launch the run for `<root>`"*. The `orchestrator-protocol` skill reads HANDOFF.md §3 for worker count, runs S4 stale-state cleanup, and spawns N+1 Windows Terminal tabs (1 orchestrator + N workers) with `claude` already running, named via `-n`, `cwd` set, and initial prompts baked in as CLI args. You see N+1 Bash permission prompts; approve each.
5. **Manual fallback** (non-Windows / explicit control): in each of N worker windows run `/loop 5m /orchestrator-loop:orch-worker-loop <worker-folder> 5`; in a separate terminal run `claude --agent orchestrator` and pass the orchestration root as the first prompt.
6. The orchestrator reads HANDOFF.md, summarizes the plan, asks for confirmation, then dispatches tasks, watches reports, archives completions, and **dispatches `status: stop` to each worker as it finishes its assigned work** (workers self-cancel their `/loop` cleanly — no manual `CronDelete` needed).

## Install (local dev)

```bash
# from inside Claude Code, point marketplace add at the parent repo root
# (which contains .claude-plugin/marketplace.json)
/plugin marketplace add /path/to/OrKi
/plugin install orchestrator-loop@orki --scope user
```

**The `--scope user` flag is critical.** Without it, directory-source plugins default to `scope: local`, which restricts the plugin to the source directory's CWD. Worker windows opened elsewhere won't see the slash commands, breaking the multi-window orchestration use case.

## Status

`v0.3.0` — adds **launch automation** on Windows (one natural-language prompt spawns N+1 Windows Terminal tabs with `claude` already running, cwd set, initial prompt baked in). Validated end-to-end on a real fan-out → reconverge run with clean stop-signal shutdown. Changes since 0.1.x:
- `/orch-init` and `/orch-handoff` slash commands collapsed into the `orchestrator-protocol` skill (single source of truth)
- `command.md` `status` field activated: `new | stop`. Workers receiving `status: stop` self-cancel their `/loop` cron job for clean shutdown
- `/orch-dispatch` now does diff + preview + GUARDS before atomic write
- v0.3.0: launch automation with four compile-time safety rules (S1 path quoting, S2 worker count ≤ 8, S3 HANDOFF body never enters shell, S4 pre-spawn stale-state archival)
- protocol skill `:31` cross-worker rule now ships with reasoning, not just an ALL-CAPS edict
