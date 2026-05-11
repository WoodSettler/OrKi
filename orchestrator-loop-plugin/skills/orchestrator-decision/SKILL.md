---
name: orchestrator-decision
description: Meta-decision guidance for whether a task should use the orchestrator-loop multi-window coordination mechanism, or whether a simpler approach (single session, inline subagents, sequential work) is better. Loaded when the user describes a multi-step task and Claude needs to decide whether to invoke the orchestrator-loop workflow.
---

# When to use orchestrator-loop

This mechanism has real overhead: multiple windows, file I/O on every loop tick, human attention split across panes. Use it only when the overhead pays for itself. Default to NOT using it.

## Use it when ALL of these are true

1. **The work decomposes into ≥2 subtasks that are genuinely independent** — no subtask needs the output of another to start. (If they're sequential, just do them sequentially in one session.)
2. **Each subtask would consume meaningful context** — large file exploration, long reasoning, or many tool calls. (If a subtask is small, an inline subagent in the main session is cheaper.)
3. **The subtasks need to run for a while without a human in the loop** — minutes to hours, not seconds. (If you're going to babysit anyway, just open separate sessions and drive them manually.)
4. **The user has explicitly committed to the plan** — the orchestrator should never start dispatching without a finalized plan, because re-dispatch on plan changes is expensive.

## Use it when ANY of these is also true

- The user explicitly said "open multiple windows" / "run these in parallel" / "let them run while I'm away."
- The user mentioned worktrees, parallel branches, or multiple Claude Code instances.
- The plan has a "fan-out → reconverge" shape (e.g., "investigate these 5 files, then summarize together").
- The user has previously used `/orch-init` in this project (look for an orchestration root directory).

## Don't use it when

- **The task fits in one session.** Single-window subagents (the built-in Task tool) are simpler and cost less.
- **Subtasks have data dependencies.** B needs A's output — that's a sequential pipeline, not a fan-out. Run sequentially or use one orchestrator with explicit `depends_on` chains, but understand you've lost most of the parallelism benefit.
- **The user wants observability over autonomy.** This mechanism trades visibility for unattended throughput. If they want to watch every step, run sequentially.
- **Subtasks need to exchange results mid-flight.** Workers do not talk to each other in this protocol. If A and B need to negotiate, fold them into one task or insert an orchestrator round-trip between them.
- **The task is exploratory.** If the plan might pivot every few minutes, the cost of rewriting `command.md` files outweighs the parallelism.

## Anti-patterns

- **Spinning up workers before the plan is finalized.** Always finish planning in the main session first, then move to the orchestrator window. (Standard practice for this plugin's author: planning happens in one session; orchestration happens in a fresh dedicated session that loads only the plan artifact.)
- **One worker per file.** Workers are expensive to spin up (a whole Claude Code window). Group related files into one worker's task scope.
- **Putting this protocol into the global `~/.claude/CLAUDE.md`.** This plugin's mechanism assumes per-project infrastructure (an orchestration root). Loading it globally causes Claude to "expect" the structure in projects that don't have it. Install the plugin instead — it activates only where it's invoked.
- **Using the orchestrator window for anything other than orchestration.** If the human starts coding in the orchestrator window, context drift will corrupt dispatching.

## Quick check

Before invoking `/orch-dispatch`, ask:

1. Could a single Claude Code session with inline subagents handle this in a comparable amount of wall-clock time? → If yes, do that instead.
2. Has the user signed off on the plan? → If no, finish planning first.
3. Are there ≥2 subtasks whose work is independent? → If no, run sequentially.

If all three answers favor orchestrator-loop, proceed. Otherwise, name the simpler approach and recommend it.
