# Changelog

All notable changes to `orchestrator-loop` are documented here.
This project follows [Semantic Versioning](https://semver.org/).

## [0.3.0] — 2026-05-12

Launch automation. End-to-end validated on a fan-out → reconverge run (two workers each analyzing a locally-cached Claude Code plugin, then orchestrator reconverged into a comparison doc, then dispatched stop signals — workers cleanly self-cancelled their `/loop` cron jobs). 0 failed / 0 timeout / 0 boundary violation.

### Added
- **Launch automation** as a new section in `orchestrator-protocol/SKILL.md` ("Launching the run"). A single natural-language prompt in the planning session — *"Launch the run for `<root>`"* — replaces ~10-12 manual steps per run: reads HANDOFF.md §3 to extract worker count, archives stale terminal state from any prior runs, and spawns N+1 Windows Terminal tabs (1 orchestrator + N workers). Each tab opens with `claude` already running, named via `-n`, with correct `cwd` and the initial prompt baked in as a CLI arg.
- **Four compile-time safety rules** baked into the spawn skill:
  - **S1** — All paths in spawn commands must be double-quoted (blocks shell-metacharacter injection).
  - **S2** — Worker count must be `≤ 8` (the hub-and-spoke topology and human attention budget both break down beyond this).
  - **S3** — Free-form HANDOFF.md content never enters a shell command — only structural fields (root, worker count, worker folder paths) interpolate into spawn args. Blocks prompt-injection-style attacks via maliciously crafted HANDOFF body.
  - **S4** — Pre-spawn cleanup of stale terminal state. Before each worker spawn, if `report.md` has `status: stopped` or `status: timeout` from a previous run, the skill archives it (and `.tick_state`) into `<root>/archive/<UTC-timestamp>-stale-from-worker-NN/`. Without this, fresh sessions inherit terminal state and get trapped in the fast-path noop forever — the new `/loop` would never make progress AND would never see a stop dispatch.
- Combined with Claude Code's per-`Bash` permission prompt (user-facing per-command approval), these four rules form the complete safety model. No additional dry-run / second-confirm UX is added — the platform's own permission UX is the user-visible gate.

### Changed
- `orchestrator-protocol` skill grows by one section ("Launching the run", ~80 lines including S1-S4). Kept inside the single source of truth per path-2 architecture — no new slash command added.
- README "Quick start" updated to lead with the auto-spawn flow; manual workflow documented as fallback for non-Windows contexts.

### Platform notes
- Windows-only for `0.3.0` (uses `wt.exe`). macOS / Linux / WSL non-graphical / SSH-remote contexts **refuse** to auto-spawn — user is told to launch manually. Cross-platform spawn is deferred to a later release.

### Backlog from Phase 5 (informational; not blocking)
- Add a `CLAUDE.README.md` (XML-tagged LLM entry file) at repo root for faster model lookup.
- Upgrade S4 from prose to a multi-dimensional (`command.md` × `report.md` × `.tick_state`) truth table.
- Split `agents/orchestrator.md` and related role narratives into `roles/*.md` when `SKILL.md` crosses 500 lines.
- (v0.4 design input) `in_progress` → `done` has no intermediate progress signal — minimal protocol's deliberate trade-off; revisit if long-running worker tasks become common.

### Migration from 0.2.0
- No file-format changes. Existing orchestration roots remain compatible.
- The auto-spawn is opt-in via prompt — running with the manual workflow continues to work unchanged.

## [0.2.0] — 2026-05-11

End-to-end validated against a real fan-out → reconverge run (Phase 5 in the project's internal validation plan). Major architectural refinement based on findings from the validation run.

### Added
- `command.md` `status` field activated with semantics `new | stop`. Workers receiving `status: stop` self-cancel their wrapping `/loop` cron job for clean shutdown — no manual `CronDelete` needed.
- New `stopped` status on `report.md` (worker exited cleanly via stop signal).
- "Stopping a worker" + "Layered exit policy" sections in `orchestrator-protocol` skill (three-layer exit: normal stop / timeout fallback / fast-path noop on trailing fires).
- `/orch-dispatch` now does **diff + preview + GUARDS** before atomic write (refuses duplicate task_ids and 100%-identical bodies).
- `/orch-dispatch` ships POSIX **and** Windows-PowerShell atomic-write recipes.
- `agents/orchestrator.md` ships an explicit `tools` whitelist (`Read, Write, Bash, Grep, Glob`).
- `agents/orchestrator.md` hard rule §6: orchestrator owns each worker's lifecycle and **must** dispatch `status: stop` when a worker has no further assigned work.

### Changed
- **`/orch-init` and `/orch-handoff` slash commands removed.** Their logic collapsed into the `orchestrator-protocol` skill (single source of truth, fewer drifty wrappers). Skill triggers via natural-language prompts: "Scaffold an orchestrator-loop root at `<path>` with N workers" and "Produce HANDOFF.md for `<root>` from this plan".
- `orchestrator-protocol/SKILL.md:31` cross-worker rule now ships with reasoning, not just an ALL-CAPS edict.
- Worker-loop tick logic adds a fast-path noop when the worker is already terminated, cutting trailing-fire token cost ~10x.
- Plugin install instructions in both READMEs now require `--scope user` (without it, directory-source plugins install as `scope: local` and the multi-window orchestration breaks).
- Slash commands invoked via `/loop` must use the namespace-qualified form `/orchestrator-loop:orch-worker-loop` (bare `/orch-worker-loop` doesn't resolve under cron-mode `/loop`).

### Removed
- `commands/orch-init.md` (collapsed into `orchestrator-protocol` skill)
- `commands/orch-handoff.md` (collapsed into `orchestrator-protocol` skill)
- Top-level duplicate `BACKGROUND.md` (kept only `orchestrator-loop-plugin/docs/BACKGROUND.md`)

### Migration from 0.1.x
- Existing orchestration roots remain compatible — file formats are unchanged.
- Replace `/orch-init <path> <count>` with the prompt: *"Scaffold an orchestrator-loop root at `<path>` with `<count>` workers"*.
- Replace `/orch-handoff <root>` with the prompt: *"Produce HANDOFF.md for `<root>` from this plan"*.
- Re-install with `/plugin install orchestrator-loop@orki --scope user`, or `/reload-plugins` if you installed from a directory source.

## [0.1.1] — 2026-05-10

Initial sharing-ready release.

### Added
- Plugin scaffold: `marketplace.json` (top-level) + `plugin.json` (`orchestrator-loop-plugin/`) + `commands/` + `agents/` + `skills/` + `docs/`.
- Slash commands: `/orch-init`, `/orch-handoff`, `/orch-dispatch`, `/orch-worker-loop`.
- Skills: `orchestrator-protocol` (file format + state machine) and `orchestrator-decision` (when to use this mechanism).
- Subagent: `orchestrator` (`claude --agent orchestrator`).
- `BACKGROUND.md` design rationale doc.
