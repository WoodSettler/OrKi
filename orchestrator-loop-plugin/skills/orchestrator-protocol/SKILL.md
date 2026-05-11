---
name: orchestrator-protocol
description: The file format, directory layout, and state machine for the orchestrator-loop coordination protocol. Loaded whenever an orchestrator or worker is reading/writing command.md or report.md files in this plugin's workflow.
---

# Orchestrator-loop protocol

This skill defines the wire format between an orchestrator window and one or more worker windows. The protocol is **deliberately minimal**: lock only the fields the system needs to function, leave everything else to the agent's discretion.

## Directory layout

The orchestration root is whatever directory the user passes to `/orch-init`. Inside it:

```
<orchestration-root>/
├── README.md                  # human-facing summary of this run
├── workers/
│   ├── worker-01/
│   │   ├── command.md         # orchestrator writes; worker reads
│   │   └── report.md          # worker writes; orchestrator reads
│   ├── worker-02/
│   │   ├── command.md
│   │   └── report.md
│   └── ...
└── archive/                   # completed command/report pairs moved here
    └── <timestamp>-<task-id>/
        ├── command.md
        └── report.md
```

Each worker has its own folder. Workers **never** read or write outside their own folder. The orchestrator is the only entity that touches multiple worker folders.

**Why this rule exists:** keeping the orchestrator as the single cross-worker viewpoint prevents read races on in-flight peer reports, makes archival a one-actor operation, and ensures any worker session can be reasoned about in isolation. A worker reading its **own** past `archive/` entries is fine (that's still self-scope); reading a *peer's* folder is not. When a worker thinks it needs another worker's output, that's a signal the work isn't independent — fold the tasks together or insert an orchestrator round-trip.

## File format

Both `command.md` and `report.md` use **YAML frontmatter for required fields, free-form markdown body for content**. The frontmatter is the contract. The body is the agent's working space and intentionally unconstrained.

### `command.md` — orchestrator → worker

```markdown
---
task_id: t-2026-05-09-001
status: new                    # new | stop  — the orchestrator's intent for this worker
issued_at: 2026-05-09T10:00:00Z
deadline: 2026-05-09T11:00:00Z # optional; ISO-8601
depends_on: []                 # optional; list of task_ids that must be done before this starts
---

## Task

(Free-form description of what the worker should do. Write whatever the worker
needs to act — context, file paths, success criteria, anything. The orchestrator
agent decides the level of detail.)
```

**Required frontmatter fields:** `task_id`, `status`, `issued_at`.
Everything else is optional. The body has no required structure.

**`status` semantics**:
- `status: new` — normal task dispatch. Worker reads body, executes the task, writes a `done`/`failed` report.
- `status: stop` — graceful-stop signal from the orchestrator. Worker recognizes this on its next tick, cancels its own `/loop` cron job, writes a `stopped` report, and exits. Body is a one-line reason (e.g., "all assigned work complete").

### `report.md` — worker → orchestrator

```markdown
---
task_id: t-2026-05-09-001     # MUST match the command.md it responds to
status: done                   # acknowledged | in_progress | done | failed | timeout | stopped
updated_at: 2026-05-09T10:42:00Z
---

## Result

(Free-form: what the worker did, what files changed, what it found, any
follow-up the orchestrator should know about.)
```

**Required frontmatter fields:** `task_id`, `status`, `updated_at`.
Everything else is optional.

## State machine

A task moves through these states. The `report.md`'s `status` field is the single source of truth for where the task stands. The `command.md`'s `status` carries the orchestrator's *intent* (`new` task vs `stop` signal).

```
[orchestrator writes command.md status: new]
            │
            ▼
   acknowledged ──► in_progress ──► done
                          │
                          └──► failed

[orchestrator writes command.md status: stop]
            │
            ▼
        stopped (worker self-cancels /loop, exits)

[5 empty ticks pass without new command]
            │
            ▼
        timeout (worker self-cancels /loop, exits)
```

- **acknowledged** — Worker has seen the new command and is starting work. Optional; workers may skip straight to `in_progress`.
- **in_progress** — Worker is actively working. Long-running tasks should update `report.md` periodically so the orchestrator can see progress.
- **done** — Worker finished successfully. Result is in the report body.
- **failed** — Worker hit an error it can't recover from. Body should explain.
- **timeout** — Worker self-terminated after exceeding its empty-tick budget without a fresh command. Worker also self-cancels its `/loop` cron job. Emergency fallback for orchestrator silence.
- **stopped** — Worker self-terminated after receiving an explicit `command.md` with `status: stop`. Worker also self-cancels its `/loop`. Normal exit path.

## How workers detect "new command"

A worker considers a command **new** if **either** is true:

1. `report.md` does not exist in the worker's folder, OR
2. `report.md` exists but its `task_id` differs from `command.md`'s `task_id`.

This means the orchestrator triggers any new command (task or stop) simply by **overwriting `command.md` with a new `task_id`**. Workers do not need event hooks or filesystem watches; the next loop tick will pick up the change.

When the worker has classified a command as new, it then branches on the command's `status`:
- `status: new` → execute the task body, write `done` / `failed` report
- `status: stop` → execute the stop branch (see "Stopping a worker" below)

## Stopping a worker — orchestrator-initiated graceful exit

The orchestrator owns each worker's lifecycle. When a worker has no further work coming (all assigned tasks are complete and no follow-ups planned), the orchestrator **must** send an explicit stop signal — it should not leave workers idling for `/loop` to time them out.

**How to send a stop:**
- Orchestrator writes a fresh `command.md` to the worker folder using the same atomic-write protocol as for a task dispatch.
- Frontmatter sets `status: stop`, with a brand-new `task_id` (never reuse one).
- Body is a one-line reason (e.g., "all assigned analysis tasks complete; standing down").

**What the worker does when it sees `status: stop` on the next tick:**
1. Try to find its own wrapping `/loop` cron job by calling `CronList` and matching its current command path against the worker folder argument.
2. Call `CronDelete <job-id>` for every match.
3. Atomic-write `report.md` with `status: stopped`, the matching `task_id`, current UTC timestamp, and a short body acknowledging the stop and reporting whether the cron self-cancel succeeded.
4. Exit the tick.

**If `CronList` / `CronDelete` doesn't find a match** (worker was launched manually, or the harness can't introspect cron jobs): worker still writes the `stopped` report but flags in the body "could not auto-cancel `/loop`, please `CronDelete` manually". The user then stops the loop by hand. This is degraded but non-blocking.

## Layered exit policy

Three exit paths, in priority order:

1. **Normal**: orchestrator sends `status: stop` → worker writes `stopped` report and self-cancels `/loop`. This is the path that should fire ≥95% of the time.
2. **Emergency timeout fallback**: 5 empty ticks pass with no new command → worker writes `timeout` report and self-cancels `/loop`. Triggered only when the orchestrator goes silent (crash, user walks away, forgot to send stop).
3. **Hard fast-path noop**: even after `stopped` / `timeout` is written, the outer `/loop` may fire one more time before the cron actually dies. On any tick where the worker's existing `report.md` is already `stopped` or `timeout`, the worker takes a fast-path: print one line ("already terminated, awaiting cron cleanup") and exit, without re-reading `command.md` or rewriting state. This minimizes wasted token cost on trailing fires.

## How orchestrators detect "task complete"

The orchestrator reads `report.md` for each worker it dispatched to. A task is complete when:

- `report.md` exists,
- its `task_id` matches the most recent `command.md` the orchestrator wrote, and
- its `status` is `done`, `failed`, `timeout`, or `stopped`.

The orchestrator should **not** re-dispatch on `failed` or `timeout` automatically — surface to the human first. `stopped` is a clean shutdown and needs no action.

## Archival

When the orchestrator confirms a task is complete and processed, it should move the `command.md` / `report.md` pair into `archive/<timestamp>-<task_id>/`. This keeps the live worker folder clean for the next dispatch and preserves history.

## Concurrency rules

- **One in-flight task per worker folder.** Don't write a new `command.md` to a worker whose latest `report.md` is still `new`/`acknowledged`/`in_progress`.
- **Atomic writes.** Use the "write to `.tmp`, then `mv` over the target" pattern when writing either file, so a poll-tick on the reader side never sees a half-written file.
- **No cross-worker reads.** Workers must not read other workers' folders.

## Bootstrapping a run

To set up a new orchestration root, the planning session (or any session before workers spawn) does:

1. Decide the root path (e.g., `<project>/orchestration/<run-name>/`).
2. Decide the worker count (= number of fan-out subtasks in the plan).
3. Create the directory tree:
   ```
   <root>/
   ├── README.md
   ├── workers/
   │   ├── worker-01/
   │   ├── worker-02/
   │   └── ...
   └── archive/
   ```
4. Write a brief `<root>/README.md` recording: initialization date, one-paragraph plan summary, worker → task scope mapping (placeholders are fine if scope isn't fully decided yet — the handoff template below will pin it down).
5. Then produce `HANDOFF.md` using the template below and finally start workers + the orchestrator agent.

This is straightforward to execute from any session: `mkdir` the structure and `Write` the README. No special tooling required. Skill-driven natural-language requests like "scaffold an orchestration root at `<path>` with N workers" reliably trigger this skill and the model executes the steps above.

## Handoff template (planner → orchestrator)

The handoff is the *only* artifact carrying planning-session context into the orchestrator session. Splitting planner and orchestrator into separate sessions (see `BACKGROUND.md` §6) creates a real risk that decisions made implicitly during planning don't make it across. The template fights this by being fill-in-the-blanks rather than free-prose.

Write `<root>/HANDOFF.md` at the END of planning, BEFORE opening the orchestrator window. Use this template verbatim — fill every section. If a section genuinely doesn't apply, write `N/A` and explain in one line why.

```markdown
---
handoff_version: 1
created_at: <ISO-8601 UTC>
planner_session_summary: <one-paragraph factual recap of what was decided in planning>
---

# Handoff to orchestrator

## 0. Orchestrator brain (optional)

Per-session model and effort for the orchestrator window itself. Both fields are optional — omit either to inherit the user's Claude Code defaults. The spawn skill reads these values verbatim into the `--model` / `--effort` CLI flags; if a field is missing or blank the flag is omitted entirely (never substitute a hardcoded value).

- model: <optional — alias like `opus` / `sonnet` / `haiku`, or full ID like `claude-opus-4-7`>
- effort: <optional — one of `low` | `medium` | `high` | `xhigh` | `max`>

The orchestrator's job is reconvergence reasoning (read N reports, judge against success criteria, decide redispatches). A reasonable default is to match or exceed the strongest worker's model — running cheap workers under a stronger orchestrator is a legitimate cost/quality shape; the reverse usually isn't.

## 1. Goal

What the user is trying to accomplish at the top level. Two to four sentences.
Concrete enough that the orchestrator can recognize "done" when it sees it.

## 2. Plan structure

The decomposition that was agreed on. List each subtask with:
- A short name
- Which worker it should be assigned to (worker-01, worker-02, ...)
- Whether it can start immediately or depends on other subtasks
- A rough size estimate (S/M/L) so the orchestrator can pace dispatch

## 3. Worker assignments

For each worker that will be spun up:
- worker-NN: <name>
  - Scope: <what this worker is responsible for>
  - Boundary: <what this worker must NOT touch — files, areas, decisions>
  - Why this boundary: <one sentence — the reasoning matters because the
    orchestrator may need to renegotiate boundaries mid-flight>
  - model: <optional — alias or full ID; omit to inherit user's Claude Code defaults>
  - effort: <optional — low | medium | high | xhigh | max; omit to inherit>

The two trailing fields are per-worker hints, read verbatim by the spawn skill into `--model` / `--effort` flags. Planning Claude should *propose* sensible values based on each worker's scope (heavy refactor / cross-file reasoning → opus + high; batch scan / mechanical transform → haiku + low; ambiguous → leave blank). The user reviews and overrides in this file before launch — the spawn skill does not second-guess.

## 4. Success criteria

Bullet list. The orchestrator uses these to judge whether a worker's report.md
actually fulfills the task or whether to redispatch. Be concrete:
"tests pass" not "code works".

## 5. Frozen decisions

Things that were debated during planning and are now SETTLED. The orchestrator
should not re-open these even if a worker's report seems to challenge them.
Include the decision AND a one-line "why" so future-you doesn't unfreeze it
by accident.

Example:
- Use SQLite, not Postgres. Why: deployment simplicity outweighs concurrency cost for this scale.
- Keep auth out of scope for v1. Why: scope creep would push past the deadline.

## 6. Open questions

Things that were NOT resolved in planning, and that the orchestrator should
either (a) escalate to the human before acting, or (b) make a defensible
default and flag the choice in the final summary. Mark each as (a) or (b).

## 7. Failure handling

What should the orchestrator do if a worker reports `failed` or `timeout`?
- Default policy: surface to human, do not auto-retry.
- Exceptions: <list any task where a different policy was agreed>

## 8. References

Files, docs, links the orchestrator (or workers) will need. Absolute paths
or repo-relative paths. The orchestrator can pass these to workers verbatim
in dispatched commands.

## 9. Out of scope

Things the user explicitly said NOT to do, OR things you (planner) noticed
were tempting but decided against. The orchestrator should refuse to dispatch
work that crosses these lines without checking first.
```

After writing the handoff:
1. Confirm to the user the file was written.
2. Note any field where you wrote `N/A` and confirm the user is OK with that.
3. Tell the user to open a fresh window, run `claude --agent orchestrator`, and pass the orchestration root path on the first prompt.
4. Remind the user **not** to keep planning in this current session — additional decisions made here after handoff will not reach the orchestrator unless a new handoff is produced.

Skill-driven trigger: a planning-session request like "produce a HANDOFF.md for `<root>`" or "do the orch handoff" reliably loads this skill and the model executes the template fill.

## Launching the run (Windows-only, currently)

Once `HANDOFF.md` is written and reviewed, the next step is spawning N+1 windows: one orchestrator + N workers. Done by hand this is ~10-12 manual steps per run (find paths, open terminals, type long commands, name windows, copy-paste prompts). This section automates it.

**Trigger** (in the planning session, after handoff is complete): a request like *"Launch the run for `<root>`"* or *"Spawn the orchestrator and workers for this orchestration root"* loads this section and the model executes the spawn.

### What the skill does

1. Reads `<root>/HANDOFF.md` §0 (orchestrator brain — optional) and §3 (worker count `N` from the number of `worker-NN:` entries; plus each worker's optional `model:` / `effort:` lines).
2. Validates safety rules S1/S2/S3 below — refuses to proceed if any fail.
3. Per S4 below: for each worker folder, archive any stale terminal `report.md` (and `.tick_state`) from a prior run before spawning. Without this step, the fast-path noop turns into a permanent block for fresh sessions inheriting old state.
4. Composes N+1 spawn commands, conditionally inserting `--model <m>` and `--effort <e>` flags only where the corresponding HANDOFF.md field is present and non-blank.
5. Prints all commands to the user as a preview (read-only step, no execution).
6. Executes them via `Bash`. Claude Code's per-Bash permission prompt will ask the user to approve — that prompt is the user-facing safety gate.
7. Reports which windows spawned with which `-n` titles. User can then click into the orchestrator window to confirm dispatch, and into each worker window only if they want to verify the `/loop` started.

### Spawn command templates

`[--flag "<v>"]` below denotes "emit only if the source HANDOFF.md field is present and non-blank". A blank or missing field means inherit Claude Code's session-level default — the skill **never** substitutes a hardcoded value.

**Orchestrator** (1 command). Reads §0 (orchestrator brain):

```
wt.exe -d "<root>" claude --agent orchestrator [--model "<m>"] [--effort "<e>"] -n "orki-orchestrator" "The orchestration root is <root>. Read HANDOFF.md and follow your hard rules — give me an initial summary and the proposed first dispatch for each worker, then wait for my confirmation."
```

**Each worker NN** (N commands, `NN` is zero-padded — `01`, `02`, ... `N`). Reads §3 per-worker `model:` / `effort:`:

```
wt.exe -d "<root>\workers\worker-NN" claude [--model "<m>"] [--effort "<e>"] -n "orki-worker-NN" "/loop 5m /orchestrator-loop:orch-worker-loop <root>\workers\worker-NN 5"
```

Both templates rely on five Claude Code CLI features that are confirmed in current versions:
- Positional `[prompt]` arg — the first non-flag string after `claude ...` becomes the initial user message
- `-n, --name <name>` — sets the terminal title so AHK / Windows / human can identify the window
- `--agent <agent>` — runs the session as that agent
- `--model <model>` — alias (`opus` / `sonnet` / `haiku`) or full ID (e.g. `claude-opus-4-7`); Claude Code's arg parser rejects unknown values, so a plugin-side whitelist is unnecessary
- `--effort <level>` — one of `low` | `medium` | `high` | `xhigh` | `max`; same parser-side validation

### Four safety rules (mandatory — composed-in, not runtime)

**S1 — All interpolated values (paths, names, model IDs, effort levels) in spawn commands must be double-quoted.**
If `<root>`, worker folder paths, or any other structural field interpolated from HANDOFF.md (model alias, effort level) contains `;`, `&&`, `$()`, backticks, or other shell metacharacters, double quotes keep them inert as a single argument to `wt.exe`. The skill is responsible for emitting `... -d "<path>" --model "<m>" --effort "<e>" ...` — never bare values. Forgetting the quotes is the most likely path to command injection. (Model and effort values are themselves validated downstream by Claude Code's own arg parser, so a plugin-side whitelist is not needed — S1's quoting is the load-bearing protection.)

**S2 — Worker count must be `≤ 8`.**
If HANDOFF.md §3 lists more than 8 workers, the skill refuses to spawn and surfaces to the user. The hub-and-spoke topology already breaks down at high N (orchestrator can't reasonably track > 8 in-flight workers), and the human-attention budget for monitoring N+1 windows runs out around there.

**S3 — Free-form HANDOFF.md content never enters a shell command.**
Only structural fields go into spawn args: the root path, the worker count, the worker folder paths, and the enum-like `model` / `effort` values from §0 and per-worker §3 lines (these are validated downstream by Claude Code's own arg parser; the skill just passes them through verbatim, quoted per S1). The goal (§1), worker scope descriptions (§3 body text), success criteria (§4), and all other free-text fields stay file-side — the orchestrator agent reads them later when it does its own initial summary. The spawn skill **must not** interpolate any of that text into `wt.exe` args. This blocks any prompt-injection-style attack where a maliciously crafted HANDOFF.md tries to escape into shell.

**S4 — Pre-spawn cleanup of stale terminal state.**
Before spawning each worker, inspect its folder. If `report.md` exists with `status: stopped` OR `status: timeout`, the previous worker session terminated and left state that will trap the fresh session in the fast-path noop forever (see worker-loop tick step 4: fast-path checks ONLY the local report.md, doesn't distinguish "same-session trailing fire" from "cross-session inheritance"). To prevent the trap:

1. Create `<root>/archive/<UTC-timestamp>-stale-from-worker-NN/` (mkdir -p; reuse the existing archive directory).
2. Move the stale `report.md` and `.tick_state` (if present) into that archive subfolder — preserves history for audit.
3. Verify the worker folder now contains no `report.md` and no `.tick_state` (only `command.md` if one survives from a mid-task crash, which is rare; if present, also archive it under the same subfolder).
4. Proceed with spawn.

Skip S4 only if `report.md` doesn't exist or has a non-terminal status (`acknowledged` / `in_progress` — these mean the prior session may be alive; surface to user instead of clobbering). The cleanup step itself uses standard `mkdir` and `mv` Bash commands; each shows up in Claude Code's permission prompt before executing, so the user sees the cleanup actions explicitly.

---

Combined with Claude Code's per-`Bash` permission prompt (the user visually sees every command before approving it), these four rules form the safety model. There is no additional dry-run / second-confirm UX inside the skill — the platform's own permission UX is the user-facing gate.

### Platform support

`wt.exe` (Windows Terminal) is Windows-only. The skill checks for it before spawning:
- On Windows with Windows Terminal installed → proceed as above
- On macOS / Linux / WSL inside a non-graphical shell / SSH-remote → **refuse to auto-spawn** and tell the user to launch windows manually. Never auto-fall-back to `osascript`, `gnome-terminal`, `tmux` etc. — different shells have different escaping rules and silently misfiring is worse than refusing.

Cross-platform spawn is a future addition; until then, non-Windows users follow the manual workflow described in the README's "Quick start".

### When NOT to launch automatically

- HANDOFF.md §6 still has unresolved `(a)` open questions — resolve those first.
- Worker windows for this root already exist (titles `orki-worker-NN` visible in Windows Task Manager / `tasklist`) — let them finish or `CronDelete` them first; don't double-spawn.
- You want to test a single worker by hand — skip the auto-spawn, run one `wt.exe -d <single-worker-folder> claude ...` manually.
