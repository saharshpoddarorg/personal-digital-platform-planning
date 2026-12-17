# Guided revision · 2026-12-17

U29, U31–U35 and O17–O20. The user requested guided revision with seamless
detours, resumption and all three modes considered. See [session design](../explorations/006-session-memory.md)
and [execution boundaries](../decisions/004-workflow-interpretation-and-execution.md).

A learner explains Strategy, compares an authored answer, inspects the Java
example, possibly starts a nested check, and returns. Keep each question,
response and reveal phase with its own frame. A global current question
would collide across detours. A session's free-form explanation draft must
survive the exercise. History titles should not contain learner responses.

Use a specific revision activity with explicit actions. Only NON_AI can
present authored material today. BOUNDED_AI could request scoped feedback
under application control. AGENT_LED could propose another permitted action.
Neither may silently take over, trigger a provider or replay a call on return.
Keep shared navigation and permission checks outside feedback generation.
Defer a shared engine until scheduling, cancellation or checkpoint mechanics
are duplicated. No provider installation, stored assessment or automatic
progress record. Exact return is in memory within this run. A cold restart
requires consent, migration and current source permissions.

Provisional feedback is an immediate side-by-side self-check. Free text has
no objective score. Missing or incomplete pairs never require generation.
Use the next question or skip voluntarily. Review adaptive depth and delayed
feedback after trying the authored fixture.

The first 131-case run covered the reader, three-question cap, skipping,
optional response and unavailable modes. A check uses the note snapshot
already read, so the authored pair and recap cannot come from different
reads. Question edits can now change snapshot equality on explicit refresh.
The next trial checks nested return, restart and source revocation.

## Outcome and open review

The trial passed 144 cases twice. A nested check and switch restored question
two, its submitted response and original answer. Reopening a changed note
does not rewrite an older check. The permission hook gates resume. An explicit
denial still ends that source run. The sample has no background permission
monitor. The two AI modes returned unsupported without fallback.

Back from a check abandons it. Resume unwinds ordinary detours to the closest
check. A completed question is dropped on advance. This bounds retained
responses. Session history stores titles and activities only for these checks.
There is no previous-question review, adaptive grading or durable save. Review
whether prior responses should remain available. Before cold restart consider
separate consent, versioned identity, permission revalidation, deletion and
a no-replay migration test. Keep that choice separate from learning progress.

## Recovery review and next experiment

One recap workflow resolves read requests. The conversation coordinates the
run, the switcher owns session identity within it, and each activity owns
its progress. Keep the sealed frame boundary while there are two behaviors.
A universal engine or a generic transition API would obscure which requests
are safe to repeat. Revisit when another activity needs the same transitions.
Keep answer comparison inside revision and recommendations outside navigation.

Try explicit named, immutable pauses in the local sample CLI. Rebuild all
sessions together from verified reads, never a command log. Preserve each
live question, reveal state and current response. Forget advanced answers
to limit retention. Restart replaces live state only. Saved snapshots need
separate deletion. Require matching source scope and NON_AI. Bounded AI would
need pinned output and renewed permission. Agent-led recovery also needs an
action ledger and reconciliation of uncertain effects before continuation.
Neither may silently run a provider or fall back. These are proposals.

### Recovery evidence and remaining choices

155 cases passed under normal and CRLF settings. Separate JVMs restored
two sessions, nested questions, the original comparison, draft and history.
The conversation controls fresh entry. A revision position validates its
question and reveal status. The switcher is reconstructed before exposure.
Only deterministic reads repeat. No previous commands or suggestions run.

One immutable name per pause prevents concurrent replacement. A version,
real sample root, ordered visible field digests and a file checksum detect
accidental mismatches. A path is a trial scope, not a durable vault ID.
Source reads can race external edits. No transactional directory snapshot,
cross-machine migration, encryption or crash autosave is promised.
The local file holds session memory only. Preferences reset, learning
evidence is never promoted, accepted knowledge remains read-only. Objectives
remain labels. Restore creates a fresh live copy. Completion of an exercise
pops just that frame. Restart and exit leave prior files untouched.

Review one changed question in an inactive session. Refusing all protects
against misleading partial recovery but strands unrelated work. Compare
an explicit review of differences with starting fresh. Decide how to list,
expire and delete saves before using private data. Archive and abandonment,
stable identities across moves, and recovery of external actions remain open.
