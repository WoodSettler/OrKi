# Background and design rationale

This document captures the reasoning behind every major design choice in `orchestrator-loop`. It exists so that anyone — including future you — modifying the plugin can tell which choices are load-bearing and which are arbitrary.

This is the most important file in the plugin to keep up to date. Update it when you change a design decision, not when you change implementation details.

---

## Origin

This plugin formalizes a working personal practice. The author had been running multi-window Claude Code workflows where:

- A main session is used to plan an implementation in detail.
- Once the plan is finalized, a *separate* orchestrator session is opened to drive execution (deliberately separated from the planning session to prevent context drift).
- One additional Claude Code window is opened per parallel worker.
- Coordination happens through `command.md` and `report.md` files written into per-worker folders.
- Workers detect new commands either via a filesystem watcher (`watchdog.py`) or by running a self-terminating poll loop in-session.

The practice worked. But it lived as ad-hoc conventions across projects, with no field schemas, no documented when-to-use rules, and no shareable form. This plugin is the externalization.

---

## Pain points the plugin addresses

| Pain point | How the plugin fixes it |
|---|---|
| Protocol semantics lived implicitly in the author's head. Different projects had subtly different `command.md`/`report.md` shapes. | `skills/orchestrator-protocol/SKILL.md` locks a minimal contract: `task_id`, `status`, `issued_at`/`updated_at`. |
| Heuristics for "should this task be parallelized at all" were re-invented per project. | `skills/orchestrator-decision/SKILL.md` codifies them. |
| Initializing a new orchestration root required remembering directory conventions. | `/orch-init` scaffolds it. |
| Dispatching required hand-writing frontmatter. | `/orch-dispatch` generates `task_id`, timestamps, and runs the busy-worker pre-flight check. |
| The whole mechanism was non-portable to teammates. | Plugin format makes it `git clone`-able and `/plugin install`-able. |
| Risk of putting orchestration logic into global `~/.claude/CLAUDE.md` and triggering it for unrelated projects. | Plugin scope solves this — it activates only where installed and invoked. |

---

## Load-bearing design decisions

These are the decisions that, if reversed, would change what the plugin *is*. Don't change them without re-reading the reasoning.

### 1. Files as the coordination channel

**Choice:** Workers and orchestrator communicate by reading and writing markdown files on disk. They do not message each other directly.

**Why:**
- Markdown is the LLM's native medium — zero friction to read/write.
- File state is observable: a human can `cat command.md` at any moment to see what's happening.
- File state is recoverable: if any agent crashes, the next agent reads the file and resumes.
- No daemon, no broker, no extra process to keep alive.
- Anthropic's own experimental Agent Teams uses the same pattern (shared task list as a markdown file). Independent convergence on this design from multiple practitioners is evidence it's the right shape.

**What this rules out:** Direct agent-to-agent messaging, message queues, in-memory state. Those are simpler in theory but lose the "any agent can crash and the system recovers" property.

### 2. Hub-and-spoke topology — workers do not talk to each other

**Choice:** All coordination flows through the orchestrator. Worker A cannot read Worker B's folder.

**Why:**
- Mesh topologies (every agent reads every other agent's state) explode in complexity. State invariants become impossible to reason about.
- Star topologies have a single point of decision-making that's easy to debug.
- The orchestrator is the only entity that holds the global plan. Workers should not need to.
- If two workers need to exchange information, that's a signal to either (a) merge them into one task or (b) insert an orchestrator round-trip — and the round-trip exposes the dependency to the human, which is healthy.

**What this rules out:** Peer-to-peer worker collaboration. If you find yourself wanting it, you've outgrown this plugin and probably want a real multi-agent framework.

**Lifecycle corollary:** the orchestrator owns each worker's lifecycle, including graceful shutdown. When all assigned work is done, the orchestrator must dispatch `status: stop` to each worker. The worker then self-cancels its wrapping `/loop` cron job and exits cleanly. The 5-empty-tick timeout is an emergency fallback for orchestrator silence (crash, user walked away), not the normal exit path. Letting workers idle until timeout is a smell — it means the orchestrator forgot a worker existed.

### 3. Loop polling, not filesystem watching

**Choice:** Workers run a self-terminating loop that polls their `command.md` on each turn. They do not use OS-level filesystem watchers (`watchdog`, `inotify`, etc.).

**Why:**
- Claude Code's execution model is **turn-based**. An agent is either generating a response or waiting for the next prompt. There is no "interrupt the current generation" path. Filesystem events therefore can't preempt anything; they would only matter at turn boundaries — which is exactly when a poll happens anyway.
- Polling is **level-triggered**: every tick reads the current state of the file. If a tick is missed (worker was busy, watchdog daemon crashed), the next tick still gets the right answer.
- Filesystem watching is **edge-triggered**: a missed event is gone forever. This is fragile across platforms (macOS FSEvents, Linux inotify, Windows ReadDirectoryChangesW all behave differently) and across editors (some atomic-rename, some don't, causing spurious or missed events).
- No external Python process to install, configure, or keep running.
- Loop self-termination via "N empty ticks → exit" gives free timeout handling.

**Tradeoff accepted:** Loop polling consumes one Claude turn per tick. Mitigated by:
- Keeping the per-tick prompt minimal (read the two files, decide, output `NOOP` or proceed).
- Optional exponential backoff (1m → 2m → 4m → 15m cap).
- Hard upper bound on tick count so workers self-terminate even if the orchestrator forgets them.

### 4. Plugin format, not skill / not pure MCP server

**Choice:** Distribute as a Claude Code plugin (combining skills + slash commands + optional subagent), not as a single skill, and not as a pure MCP server.

**Why:**
- A skill alone can encode the protocol document and the decision heuristics, but cannot ship `/orch-init` and `/orch-dispatch` shortcuts. Slash commands are part of the deliverable.
- An MCP server alone could expose tools like `dispatch_task()` and `poll_reports()`, but cannot ship the *knowledge* (when to use the mechanism, what the protocol means). MCP exposes capabilities; it does not teach when to invoke them.
- A plugin bundles skills + commands + optional subagent + optional MCP server into one installable unit. That matches the shape of this work exactly.
- Plugin scoping cleanly answers the original "should this be in global `CLAUDE.md`?" question: **no — install the plugin in projects where the mechanism applies, leave it uninstalled elsewhere.**

**Future migration path:** If the protocol stabilizes and the file-I/O patterns become repetitive, wrap them in an optional MCP server *inside* this plugin. The plugin stays the unit of distribution; MCP becomes an internal optimization. Don't do this prematurely — the file I/O is currently simple enough that Claude's built-in Read/Write/Bash handles it cleanly.

### 5. Frontmatter contract is minimal — body is free-form

**Choice:** Lock only `task_id`, `status`, and timestamps in YAML frontmatter. Leave the body of `command.md` and `report.md` entirely unconstrained.

**Why:**
- The author's working practice has the agent write the body freely with no template. That works. Imposing a body schema would fight a habit that's not actually broken.
- The frontmatter is the *minimum* needed for the orchestrator to make decisions: which task is this, has it advanced, when did it happen.
- Free-form bodies let the agent put whatever the situation needs — code snippets, file paths, error traces, follow-up suggestions — without forcing a one-size-fits-all template.
- Tightening the contract is reversible (add fields later); loosening is not (existing files become non-conformant).

**Risk:** Free-form bodies mean the orchestrator must do natural-language parsing of reports. Mitigated by: the orchestrator is itself a Claude session, which is exactly the right tool for natural-language parsing. The risk would be real if the orchestrator were a Python script.

### 6. Planning session ≠ orchestration session

**Choice:** The plugin's documented workflow tells the user to plan in one session, then open a *separate fresh* session as the orchestrator.

**Why:**
- During planning, the main session accumulates a lot of conversational context (deliberation, abandoned options, refinements). Carrying that into orchestration is noise that hurts the orchestrator's dispatch decisions.
- A fresh orchestrator session loads only the finalized plan artifact (a markdown file produced at the end of planning). This is much closer to the orchestrator's actual job: read plan, dispatch, watch reports, archive.
- This is the author's existing practice. Documenting it in the decision skill prevents future-you (or future-other-users) from drifting back to the worse pattern of orchestrating from the planning window.

### 7. The planner-to-orchestrator handoff is a structured artifact, not free prose

**Choice:** The plugin ships a `/orch-handoff` slash command that produces a `HANDOFF.md` file with **fixed sections** (goal, plan structure, worker assignments, success criteria, frozen decisions, open questions, failure handling, references, out-of-scope). The orchestrator subagent's first action is reading this file. It refuses to dispatch without it.

**Why this matters more than it first appears:**

Splitting planner and orchestrator into separate sessions (decision §6) creates a real cost: information that lived implicitly in the planning conversation — in deliberation, in abandoned options, in the planner's KV cache — is gone the moment the planner session ends. Whatever doesn't make it into a written artifact is lost.

In practice, planners writing "free-form handoff notes" consistently under-transfer. They forget to mention which decisions are settled vs. still negotiable. They forget the *reasons* behind boundary choices, so the orchestrator can't tell whether a mid-flight renegotiation is safe. They forget which questions were open. The result is an orchestrator that either (a) asks the human dozens of clarifying questions (defeating the unattended-run benefit), or (b) silently improvises in ways that contradict the plan.

The fix is to convert handoff from an open-ended writing task into a fill-in-the-blanks task. The template's sections were chosen specifically to capture the things planners forget:
- §3 boundaries with *reasons* (so the orchestrator can judge renegotiation)
- §5 frozen decisions with *reasons* (so they don't get silently unfrozen)
- §6 open questions with explicit (a)/(b) routing (so nothing falls into a gap)
- §7 failure handling per task class (default surface-to-human, with explicit exceptions)

The orchestrator subagent's hard-rule §1 ("read HANDOFF.md before any action") closes the loop on the receiving side. It cannot be skipped because the orchestrator literally has no other source of context.

**What this rules out:** The cheap path of "just paste a paragraph summary into the new orchestrator window." That works for trivial runs but breaks down at exactly the scale where this plugin earns its keep.

**Tradeoff accepted:** Filling the template adds friction at the end of planning (5–15 minutes of structured writing). This is deliberate. The friction is paying down debt that would otherwise show up as orchestrator confusion mid-run, which is much more expensive.

**Future evolution:** Sections may be added or removed as real-use experience reveals new things planners forget (or sections that nobody ever fills meaningfully). Don't add sections speculatively; let pain teach you.

---

## Decisions deliberately deferred

These are real questions the plugin doesn't yet answer. They're listed so future versions can address them when patterns emerge from real use.

| Question | Why deferred |
|---|---|
| Failure recovery: should `failed`/`timeout` auto-escalate to a different worker? | Premature. Need to see real failure modes first. Current rule: surface to human, don't auto-retry. |
| Cross-task dependencies: `depends_on` is in the schema but the orchestrator's enforcement logic is light. | The author's current practice rarely uses dependencies. Strengthen when needed. |
| Concurrency limit on simultaneously-active workers | Not currently enforced. The user controls this implicitly by how many windows they open. |
| Whether the handoff template should be customizable per project | Template is currently fixed. If projects start needing per-domain sections (e.g., different fields for research vs. coding runs), allow plugin-level template overrides. |

---

## Status

`v0.1.1` is **personal-use stable**. The protocol fields are stable enough to use across projects. The slash commands are functional. The decision skill captures real heuristics, not aspirational ones. The handoff template is opinionated but minimally so.

It is **not yet** validated by anyone other than the author across more than a handful of orchestration runs. Sharing externally is fine but should come with that disclaimer.

---

## How to evolve this plugin

When you find yourself working around the plugin instead of with it, that's a signal to update this document first, then change the protocol/skills/commands. The order matters: if a change can't be justified in this file, the change is probably wrong.

When the protocol changes:
1. Update `skills/orchestrator-protocol/SKILL.md`.
2. Update this document with the new decision and its rationale.
3. Bump the plugin version in `.claude-plugin/plugin.json`.
4. If existing orchestration roots in active projects would break, write a migration note in the version bump.
