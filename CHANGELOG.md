# Changelog

All notable changes to `orchestrator-loop` are documented here.
This project follows [Semantic Versioning](https://semver.org/).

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
