---
description: Dispatch a new task (or a graceful stop signal) to a specific worker by writing a fresh command.md to that worker's folder.
argument-hint: <worker-folder> <task-description>
---

Dispatch a new command from the orchestrator window to a worker folder. The same flow handles task dispatch (`status: new`) and graceful worker stop (`status: stop`).

**Arguments:** `$ARGUMENTS`

Steps:

1. Read `${CLAUDE_PLUGIN_ROOT}/skills/orchestrator-protocol/SKILL.md` to confirm the `command.md` frontmatter contract and the `status: new | stop` semantics.
2. Parse `$ARGUMENTS`: the first token is the worker folder path; the rest is the task description (or, for a stop signal, a one-line reason — body can be brief).
3. **Pre-flight check.** Read the worker's existing `report.md` if present:
   - If `status` is `new` / `acknowledged` / `in_progress` AND `task_id` matches the worker's current `command.md`, that worker is busy. STOP and report to the user — do not overwrite an in-flight command.
   - If `status` is `stopped` or `timeout`, the worker session has already exited. Dispatching writes the file but no worker will pick it up unless `/loop /orchestrator-loop:orch-worker-loop ...` is restarted in that window — warn the user before proceeding.
4. **Generate `task_id`** in the form `t-YYYY-MM-DD-NNN`. `NNN` is sequential within today **across both the live `command.md` and the worker's `archive/` history**. Never reuse a task_id even after archival.
5. **Compose** the new command.md content. Frontmatter:
   - `task_id`: the id from step 4
   - `status: new` (normal task dispatch) **or** `status: stop` (orchestrator-initiated graceful stop — see protocol skill §"Stopping a worker")
   - `issued_at`: current UTC timestamp in ISO-8601
   - `deadline`: optional; include if user specified or orchestrator judges one is needed
   - `depends_on`: optional list of task_ids that must finish first

   Body: the actual task instructions for `status: new`, OR a one-line reason for `status: stop`. Body must be self-contained — a fresh worker session must be able to act on it without further clarification.

6. **Pre-write diff + preview + GUARDS** (do NOT atomic-write yet):
   - **Diff**: Read the most recent `archive/<ts>-<task_id>/command.md` for this worker (if any). Print a compact diff of the new command's frontmatter against that one (`task_id`, `status`, `deadline`, `depends_on`).
   - **Preview**: Print the new frontmatter block + the first 20 lines of the body, prefixed with `Will write to <worker-folder>/command.md`.
   - **GUARDS** — refuse to write and surface to the user if any of these is true:
     - The new `task_id` already exists in this worker's live `command.md` or `archive/` (always-unique invariant)
     - The new command body is byte-for-byte identical to the most recent archived command's body for this worker (probable accidental re-dispatch)
     - The pre-flight at step 3 found an in-flight task (already enforced above; listed here for the orchestrator's own checklist)

7. **Atomic write** — only after step 6 passes. Write to `command.md.tmp` first, then move it onto `command.md`. The two-step write guarantees the worker's poll never sees a half-written file.

   POSIX / git-bash:
   ```bash
   cat > <worker-folder>/command.md.tmp <<'EOF'
   ---
   task_id: ...
   status: ...
   ...
   ---
   ...body...
   EOF
   mv <worker-folder>/command.md.tmp <worker-folder>/command.md
   ```

   Windows native PowerShell:
   ```powershell
   $body | Set-Content "<worker-folder>\command.md.tmp" -Encoding UTF8
   Move-Item -Force "<worker-folder>\command.md.tmp" "<worker-folder>\command.md"
   ```

8. Tell the user which worker received which `task_id` (and which `status`). For a `status: new` dispatch, remind them the worker window must be running `/loop 5m /orchestrator-loop:orch-worker-loop <folder>` (both the `/loop` wrapper and the namespace-prefixed slash command are required). For a `status: stop`, no reminder needed — the worker will self-cancel its `/loop` on the next tick.

Do **not** wait for the report. Dispatching is fire-and-forget; the orchestrator's job is to write commands and read reports, not to block.
