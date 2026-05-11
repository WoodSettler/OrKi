# OrKi · `orchestrator-loop`

> File-based multi-window agent orchestration for Claude Code.
> Plan in one window, fan out to N parallel worker windows, reconverge in an orchestrator window — all coordinated through markdown files on disk.

![version](https://img.shields.io/badge/version-0.2.0-blue) ![license](https://img.shields.io/badge/license-MIT-green) ![status](https://img.shields.io/badge/status-personal--use_validated-orange)

---

## What it does

When a task decomposes into independent parallel subtasks (research these 5 topics, refactor these 3 modules, analyze these 4 files), `orchestrator-loop` lets you split it across multiple Claude Code windows that coordinate **through markdown files instead of direct messaging**:

- **Plan** in your normal Claude Code session.
- Hand off to a **fresh orchestrator window** (clean context, no planning noise) via a structured `HANDOFF.md`.
- Run **N worker windows** in parallel — each polls `command.md` in its own folder and writes a `report.md` back.
- The orchestrator **dispatches → monitors → archives → reconverges** results, then sends each worker a `status: stop` signal so they shut down cleanly.

No external daemon. No message broker. Just markdown files on disk — atomic-written, observable by humans, recoverable from any failure.

## When to use it / when not to

✅ Independent parallel subtasks where each needs its own context window
✅ Long-running runs (minutes to hours) where you want unattended throughput
✅ Fan-out → reconverge workflows ("investigate these 5 → summarize together")

❌ Sequential single-track work — just do it in one session
❌ Subtasks that need to exchange data mid-flight — fold them together or use a real multi-agent framework
❌ Exploratory tasks where the plan keeps pivoting

See [`orchestrator-loop-plugin/docs/BACKGROUND.md`](orchestrator-loop-plugin/docs/BACKGROUND.md) for the full design rationale (load-bearing decisions, alternatives considered, trade-offs accepted).

## Install

```
/plugin marketplace add <your-github-username>/OrKi
/plugin install orchestrator-loop@orki --scope user
```

`--scope user` is **critical**. Without it, directory- and GitHub-source plugins default to `scope: local` and only load when CWD is the install directory — worker windows opened elsewhere won't see the slash commands. (Discovered the hard way; see CHANGELOG v0.2.0.)

## Quick start — running a fan-out task

After your planning session has finalized a plan with N parallel subtasks:

### 1. Scaffold + handoff (in the planning session)

Just talk to it:

```
Scaffold an orchestrator-loop root at <project>/orchestration/<run-name> with <N> workers
Produce HANDOFF.md for that root from our planning conversation
```

The `orchestrator-protocol` skill triggers on both prompts. The model creates the directory tree and fills the 9-section handoff template using your conversation context. **Review the resulting `HANDOFF.md` carefully** — anything left vague here will cost you in clarification round-trips later.

Then close the planning session.

### 2. Worker windows (one per subtask)

Open N new Claude Code windows. In each:

```
/loop 5m /orchestrator-loop:orch-worker-loop <root>/workers/worker-NN 5
```

The `orchestrator-loop:` namespace prefix is required. `5m` is the tick interval; the trailing `5` is the empty-tick budget before timeout.

### 3. Orchestrator window

From a terminal (not inside Claude Code):

```
claude --agent orchestrator
```

In the new window, send the orchestration root path as the first prompt:

```
The orchestration root is <root>. Read HANDOFF.md and follow your hard rules — give me an initial summary and the proposed first dispatch for each worker, then wait for my confirmation.
```

The orchestrator now reads `HANDOFF.md`, summarizes, asks for confirmation, dispatches tasks, monitors reports, archives completed work, and **dispatches `status: stop` to each worker as it finishes assigned work** — workers self-cancel their `/loop` cleanly, no manual `CronDelete` needed.

## Components

The plugin keeps slash commands only for the two operations that need atomic / state-machine semantics. Setup operations (`init` / `handoff`) live in the protocol skill and trigger via natural-language prompts.

| | What it is | Where |
|---|---|---|
| **Skills** | `orchestrator-protocol` (file format, state machine, bootstrapping recipe, 9-section handoff template, layered exit policy) + `orchestrator-decision` (when to use this mechanism vs. simpler alternatives) | [`orchestrator-loop-plugin/skills/`](orchestrator-loop-plugin/skills/) |
| **Commands** | `/orchestrator-loop:orch-dispatch` (atomic-write `command.md` with diff/preview/GUARDS) + `/orchestrator-loop:orch-worker-loop` (one tick of poll loop, wrap with `/loop`) | [`orchestrator-loop-plugin/commands/`](orchestrator-loop-plugin/commands/) |
| **Agent** | `orchestrator` — owns worker lifecycle; refuses to dispatch until given an orchestration root path | [`orchestrator-loop-plugin/agents/`](orchestrator-loop-plugin/agents/) |
| **Background** | Design rationale: why files, why hub-and-spoke, why a plugin instead of a skill or MCP | [`orchestrator-loop-plugin/docs/BACKGROUND.md`](orchestrator-loop-plugin/docs/BACKGROUND.md) |

## Status

`v0.2.0` — personal-use validated end-to-end on a real fan-out → reconverge run. See [`CHANGELOG.md`](CHANGELOG.md) for what changed since 0.1.x.

This plugin formalizes a working personal practice into a shareable form. It's been stress-tested on the author's own workflows but not yet on diverse use cases. Issues / PRs welcome — see [Contributing](#contributing).

## Contributing

1. Read [`orchestrator-loop-plugin/docs/BACKGROUND.md`](orchestrator-loop-plugin/docs/BACKGROUND.md) first — the protocol's load-bearing decisions are documented there with reasoning. Don't change them without re-reading the rationale.
2. For protocol changes: update `skills/orchestrator-protocol/SKILL.md` first, then everything that depends on it (commands, agent, README), then bump the plugin version per SemVer.
3. For new features: open an issue describing the use case before sending a PR — the protocol is intentionally minimal and additions need to justify their existence.

## License

[MIT](LICENSE) © 2026 TingruiZhou
