# Known constraints — orki runtime gotchas

Living memo of platform-level constraints discovered through real runs.
Future planners writing `HANDOFF.md` §0 / §3 should consult this file
before picking models.

---

## C1 — Orchestrator MUST be opus (cannot be sonnet/haiku)

**Date discovered**: 2026-05-12
**Discovered during**: Claude-Outlook v2.0-move-email-impl run launch

**Symptom**:
Orchestrator window spawned with `--model sonnet` cannot enable Claude Code's
**auto mode** (safety classifier that judges whether a Bash command can run
without per-call permission prompt). The session falls back to manual-confirm
for every Bash call, which defeats unattended orchestration.

**Live evidence**:
Even sessions with opus available hit "auto mode cannot determine the safety"
errors when `claude-opus-4-7` is transiently unavailable — the classifier
itself runs on opus. Sonnet sessions therefore can't enter auto mode at all.

**Implication**:
- HANDOFF.md §0 `model:` field for orchestrator → **always `opus`** (or omit
  if user's session default is already opus)
- "Cheap orchestrator over expensive worker" is **not viable** in current
  Claude Code; even if reconvergence work is light, opus is required for
  unattended Bash classification
- Workers can still be sonnet/haiku when their work is mechanical (they
  rarely run free-form Bash; they're file-edit-heavy)
- "All-opus" is the safe default; downgrade individual workers only when
  their scope clearly doesn't need it

**Action items for future runs**:
1. Spawn skill should default orchestrator to opus if HANDOFF.md §0 omits the
   field (current behavior: inherits CC session default, which may be wrong)
2. Spawn skill should **warn** if HANDOFF.md §0 specifies a non-opus model
   for orchestrator
3. Handoff template should call this out in the §0 commentary

**Status**: lesson recorded; SKILL.md §0 not yet updated (out of scope for
the run that discovered this); next planner editing the plugin should fold
this into the template's §0 narrative.

---

## Template for future entries

```
## C<N> — <short name>

**Date discovered**: <YYYY-MM-DD>
**Discovered during**: <run name / context>

**Symptom**: <one paragraph; concrete observable>

**Implication**: <what this changes about HANDOFF.md / spawn / runtime>

**Action items for future runs**: <bulleted>

**Status**: <recorded | folded-into-SKILL.md | obsolete>
```
