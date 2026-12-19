# Checkpoint management · 2026-12-18

## Reconciliation

Implementation #23–25 landed on main f3f752a. Planning #17 landed on
39924c1. #18 merged into the older parent branch. Its discussion and six
related updates were missing on main and recovered from 0578b63 here.
The [integration record](https://github.com/saharshpoddarorg/personal-digital-platform/blob/f3f752a/docs/sessions/2026-12-17-integration.md)
reports 175 cases twice and v1 compatibility. Leave other clones untouched.

The integrated command loop owns lifecycle. ExplorationSessions handles
switching and RevisionCommands delegates to GuidedRevision. StudyReader
preserves the three-field recap contract and reads authored checks alongside
the note. Storage owns private file operations. CLI owns versioned decoding
and source verification. Keep these boundaries and v1 bytes. A general
workflow engine still needs another shared behavior to justify it.

## Trial for O17–O19 and U31–U34

If a question changes in session one while session two is intact, strict
restore should keep refusing the entire save. Offer inspection by number,
then let the learner recover one verified session or deliberately reopen
the current version of a saved focus as a fresh lookup. Never reattach an
answer by question number. V1 lacks old bodies, so reconstruction of the old
question requires the original source. Keep the immutable save for retry.
Do not silently drop invalid sessions, run recommendations or replay actions.

List only valid saves in the current scope. Show age and flag 30 days for
review as a trial. Long gaps are expected, so avoid automatic expiry or
bulk deletion. Require explicit confirmation per name. Removing the file
leaves live sessions, backups and learning evidence alone. No consent to
store new memory types follows. NON_AI alone supports this. Bounded AI
would require pinned model results and fresh authorization. Agent-led
recovery additionally needs effect reconciliation. Neither can fall back.

Keep stale saves manageable without matching the current question. Validate
scope and envelope for management and recheck the bytes before removal.
Age uses modification time because v1 has no creation timestamp.

## Outcome

183 tests passed under normal and CRLF settings. Four separate invocations
confirmed exact return after reverting a changed sample, isolation of an
unaffected session, fresh reopening and confirmed deletion. Only the selected
session is renumbered to one on selective recovery. Inspection reports status
by number. It grants no future permission. Recheck at recovery. No change
to decision 004 or the v1 schema. Keep O17–O20 open. Next compare recovering
an unchanged outer exercise when a nested note changes with today's safer
whole-session refusal. Consider explicit active, paused and completed
transitions before generalizing the engine. Backup removal and simultaneous
external writers remain outside this trial.
