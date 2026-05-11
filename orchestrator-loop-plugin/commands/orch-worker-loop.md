---
description: One tick of a worker poll loop. Wrap with `/loop` to provide cadence — each invocation runs ONE tick and exits. Reads command.md, executes the task or stop signal, writes report.md, and self-cancels its `/loop` cron job on exit.
argument-hint: <worker-folder-path> [max-empty-ticks]
---

You are a **worker** in the orchestrator-loop coordination protocol.

This command runs **one tick** per invocation: read state, do work or noop, exit. It does **not** loop within a single invocation. Cadence comes from the `/loop` skill that wraps this command.

**Arguments:** `$ARGUMENTS`

Parse arguments:
- First token: `<worker-folder-path>` — the absolute or relative path to your worker folder. This is the only folder you read or write. Do not touch other workers' folders.
- Second token (optional, default `5`): `<max-empty-ticks>` — after this many consecutive empty ticks accumulate across invocations without a fresh command, the worker writes a `timeout` report and self-cancels its `/loop`.

## Recommended invocation

Wrap this command with Claude Code's built-in `/loop` to provide cadence:

```
/loop 5m /orchestrator-loop:orch-worker-loop <worker-folder-path> 5
```

**The `orchestrator-loop:` namespace prefix is required** — `/loop`'s cron-mode fires this as a literal slash command, and unqualified `/orch-worker-loop` won't resolve in worker sessions. The plugin must also be installed with `--scope user` so the slash command is globally available (not CWD-scoped).

To stop the worker, the *normal* path is for the orchestrator to dispatch a `command.md` with `status: stop` — the worker reads that on its next tick, calls `CronDelete` on its own `/loop` job, and exits cleanly. As a fallback, the user can run `CronDelete <job-id>` manually (the id is printed when `/loop` starts).

## Tick logic

On each tick (= each `/loop` fire), do exactly this in order:

1. On the **first** tick of a session, read `${CLAUDE_PLUGIN_ROOT}/skills/orchestrator-protocol/SKILL.md` to confirm the file format and the `status: new | stop` semantics. Subsequent ticks may skip this.
2. Verify the worker folder exists. If not, create it.
3. Read `<worker-folder>/report.md` if present; otherwise treat as absent.
4. **Fast-path check** — if `report.md` exists with `status: stopped` OR `status: timeout`, the worker has already terminated; the `/loop` cron is firing trailing ticks before the cancel takes effect. Print one line (`already terminated, awaiting cron cleanup`) and **exit immediately** — do NOT read `command.md`, do NOT touch `.tick_state`, do NOT rewrite `report.md`. This minimizes wasted token cost on trailing fires.
5. Read `<worker-folder>/command.md`. If missing, treat as empty.
6. Read `<worker-folder>/.tick_state` (a small JSON file `{"empty_ticks": N}`); if absent, treat as `{"empty_ticks": 0}`. This file persists the empty-tick counter across `/loop` invocations.
7. **Classify** the command:
   - **New** if `command.md` exists AND (`report.md` does not exist OR `report.md`'s `task_id` differs from `command.md`'s `task_id`).
   - **Empty** otherwise.
8. **If empty tick:**
   - Increment `empty_ticks` and atomic-write back `.tick_state`.
   - If `empty_ticks >= max-empty-ticks`: this is the **timeout fallback**.
     - Try to find the wrapping `/loop` cron job: call `CronList`, find any job whose command field contains the worker folder path. Call `CronDelete <id>` for each match.
     - Atomic-write `report.md` with `status: timeout`, the most recent `task_id` (or `timeout-<UTC-timestamp>` if there's no prior task), current UTC timestamp, and a body explaining the timeout + whether cron self-cancel succeeded.
     - Tell the user the worker timed out and (if applicable) asks them to `CronDelete` manually. Exit.
   - Otherwise: print one short line like `tick (empty M/<max>), waiting for next /loop fire`. Exit.
9. **If new command — branch on `command.md`'s `status`:**
   - **`status: new`** (normal task dispatch):
     - Reset `.tick_state` to `{"empty_ticks": 0}`.
     - Atomic-write `report.md` with `status: in_progress`, the matching `task_id`, current UTC timestamp, and a one-line acknowledgement.
     - Read `command.md`'s body — that is your task. Execute it. You have full tool access within your worker folder; for anything outside the folder, prefer read-only operations and document what you touched in the report body.
     - On completion: atomic-write `report.md` with `status: done` (or `status: failed` if unrecoverable), matching `task_id`, current UTC timestamp, and a body describing what you did, what files changed, any follow-up the orchestrator should know. Exit.
   - **`status: stop`** (orchestrator-initiated graceful exit):
     - Find the wrapping `/loop` cron job: call `CronList`, find any job whose command field contains this worker folder path. Call `CronDelete <id>` for each match.
     - Atomic-write `report.md` with `status: stopped`, the matching `task_id`, current UTC timestamp, and a body acknowledging the stop reason (from command.md body) plus whether the cron self-cancel succeeded. If `CronDelete` failed or no match found, the body must say "could not auto-cancel `/loop`, please `CronDelete` manually".
     - Exit. Do NOT execute the command body as a task — `status: stop` body is metadata, not work.

Each invocation ends after step 4 (fast-path), step 8 (empty), or step 9 (new). Do not loop inside a single invocation.

## Atomic write pattern

Always write through a temp file so the orchestrator's poll never sees a half-written file.

POSIX / git-bash:
```bash
cat > <worker-folder>/report.md.tmp <<'EOF'
---
task_id: ...
status: ...
updated_at: ...
---
...body...
EOF
mv <worker-folder>/report.md.tmp <worker-folder>/report.md
```

Windows native PowerShell:
```powershell
$body | Set-Content "<worker-folder>\report.md.tmp" -Encoding UTF8
Move-Item -Force "<worker-folder>\report.md.tmp" "<worker-folder>\report.md"
```

## Termination conditions

Three exit paths, in priority order:

1. **`status: stopped`** — orchestrator dispatched `command.md` with `status: stop`. Worker self-cancels its `/loop` and exits. **This is the normal path** and should fire ≥95% of the time.
2. **`status: timeout`** — `max-empty-ticks` empty ticks accumulated without a new dispatch. Worker self-cancels its `/loop` and exits. **Emergency fallback** for orchestrator silence.
3. **`status: failed`** — unrecoverable error during task execution. Worker writes the failure report; the `/loop` keeps firing (will eventually timeout). The user can `CronDelete` manually if they want immediate stop.

In every termination case, the last action of the tick is to tell the user the worker has exited and whether the `/loop` was successfully cancelled. The fast-path (step 4) handles any trailing cron fires after termination at minimum cost.
