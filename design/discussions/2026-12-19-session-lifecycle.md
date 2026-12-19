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

## Return after refactoring · 2026-12-20

Planning #20 merged at 48b4f9a. Implementation #27 delivered this trial.
[#28](https://github.com/saharshpoddarorg/personal-digital-platform/pull/28)
and [#29](https://github.com/saharshpoddarorg/personal-digital-platform/pull/29)
clarified checkpoint compatibility and separated reusable study operations
from terminal commands. The CLI still controls command entry. The study
package owns session transitions and recovery. No change to Decision 004
or approval of the proposed general workflow engine follows from the merge.

**First discussion (U31–U34, O18–O19)** — use the
[Strategy walkthrough](https://github.com/saharshpoddarorg/personal-digital-platform/blob/main/README.md#compare-completion-and-abandonment).
Pause with a draft and an answer to an open question. A successful pause
exits. Restore the same save in two fresh runs. Complete the first and
abandon the second. Compare what remains after each closure with a run
where no save was made. Both release the live state. Only the outcome
distinguishes the closed slots. Earlier saves survive either choice.

| Memory scope | What this example demonstrates | Still open |
|---|---|---|
| Session | A named save can restore an interrupted response and draft. | Should a completed session also have a read-only archive? |
| Learning | Closing a session records no lasting learning evidence. | Which attempts, if any, should count toward future progress? |
| Knowledge | The draft never edits the source note. | How should a stale draft be reviewed against a new note version? |
| Preferences | The sample resets suggestions on launch. | When should dismissal persist across sessions? |

See the [four memory scopes](../explorations/006-session-memory.md#how-the-pieces-cooperate).
A new session with the same objective label has no shared progress record.
Discuss the expected next-day experience before adding one.

**Recommendation, pending personal review** — keep explicit pause and
closure. Ask what the learner expects to see tomorrow. If they only need
to continue, a named save already serves that purpose. If they need to
look back without resuming, define an opt-in read-only archive, its
contents and deletion rules before implementing it. Automatic archiving
would conflate completion with consent to retain answers.

Next compare a changed inner note with a changed draft source. The former
can allow an outer branch. The latter blocks reuse of the draft. Consider
a separate review or explicit discard only if this blocks the real task.
Keep the original save unchanged. Review the 30-day reminder separately
from deletion, O17 feedback retention and O20 suggestion frequency.
No new feature, persistence policy or AI execution was authorized.

### Verification after implementation #30

[Implementation evidence](https://github.com/saharshpoddarorg/personal-digital-platform/blob/66259adc70898c2bb4bc03f313fa13f6eb48f914/docs/sessions/2026-12-20-return-to-lifecycle.md#java-review-after-formatting)
confirms the mechanics with fictional data. The separate completion and
abandonment runs preserved the same named save byte for byte. Restoring
it brought back the draft and open response. The next decision is whether
a learner needs a lasting record of finished work beyond that save.

### Checkpoint availability after PR #31

On 2026-12-20, both default branches contained the expected merges,
implementation #31 at `f6270b4` and planning #21 at `a2074e6`. No open
PRs or drafts remained. This reconciliation updates documentation only.

**Verified sample behavior (U32, O19)** — the JVM must provide an
absolute home path for named saves. With a missing, invalid or relative
setting, the sample keeps the current exploration in memory. It does
not write to the working directory instead. Existing files are not
deleted. See the [implementation checks](https://github.com/saharshpoddarorg/personal-digital-platform/blob/f6270b494172514b7647ac6a8c4d95d2fcf47f62/docs/sessions/2026-12-20-display-labels.md#final-review-before-merge).

For the [comparison](https://github.com/saharshpoddarorg/personal-digital-platform/blob/main/README.md#compare-completion-and-abandonment),
pause once and confirm that the process exited. Restore the same save
in two fresh runs. An unavailable save location is a setup problem.
The decision about a read-only record after completion remains open.

The local reconciliation on `docs/reconcile-pr-31` passed Markdown
whitespace checks and checks of 77 local links and anchors.
