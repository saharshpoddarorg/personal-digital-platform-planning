# Session lifecycle and activity return · 2026-12-19

Implementation #26 (f22469f) and planning #19 (67aacf1) reached main.
No pending PR or working changes in the active or IDE clones. Keep the
existing version-one checkpoint contract for ordinary exploration.

U31–U34 and O18–O19 trial. A switch suspends the previous session. Derive
active and suspended from one index to avoid contradictory flags. Creation
and resumption are transitions. Finishing a question leaves the enclosing
session open. Explicit completion or abandonment releases live state and
retains only a numbered outcome. Start a fresh slot instead of guessing
which other activity to open. Prior immutable saves remain independent.
Archive and learning evidence need separate policy. No implicit promotion.

If a nested note changes, offer an explicit branch at the nearest enclosing
revision. Verify its original position and remaining path. Rebuild visits
from that path only, keep a verified draft and never guess at an earlier
question if verification fails. Strict restore remains the default.
The command loop coordinates lifecycle, StudyFrame identifies activities,
and each activity owns its state. No generic engine until another transition
needs it. NON_AI alone can re-read. Bounded AI needs authorized pinned outputs
and agent-led work needs reconciliation of pending actions before resumption.
Neither may silently execute or fall back.

## Review evidence

189 tests passed twice and a three-process trial verified nested return
and closed slot refusal. The command loop still owns fresh-entry checks.
V2 stores an explicit tag per slot and no payload for closed slots.
V1 remains readable and is still written for open-only sets. Completion
and abandonment differ only in outcome. Review whether completion should
offer an opt-in archive. The trial keeps previous saves intact. No approval
for automatic archival, AI execution or learning-evidence retention.
