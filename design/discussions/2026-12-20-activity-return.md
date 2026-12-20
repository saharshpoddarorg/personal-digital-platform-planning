# Activity return · 2026-12-20

Verified implementation #27 through #32 on 9a411e4 and planning #20–22
on a160035. Both IDE main checkouts match. No pending PRs. Preserve the
study package introduced during review, CLI labels and absolute home guard.
The personal comparison of completion and abandonment is still pending.
No change to closure, archives, learning evidence or retention.

U31–34, O18–19 experiment. A learner in session 2 wants the nearest open
exercise in session 1. Two separate commands can strand them in session 1
if there is no exercise. Resolve the exercise before activating that session.
Keep /switch for exact focus and /resume N for explicit detour unwinding.
Keep session selection in ExplorationSessions and navigation in study.
No second engine or replay of commands.

When a detached draft has changed, strict recovery continues to refuse it.
Offer an explicit outer branch without importing the draft. Do not silently
drop it or reveal its text. Verify every retained view. Leave the original
file intact. NON_AI only. Bounded AI would need pinned authorized results.
Agent-led recovery additionally needs pending action reconciliation.

A concurrent main update 6146bb5 removed runtime null checks. Reproduced
four failures after integration. Gradle does not enforce @NotNull at runtime.
Guard session closure before mutation, draft origin, selection, result and
request before mode dispatch. Keep the other constructor and comparison edits.

Both final Java 25 builds passed 234 tests, native and simulated CRLF.
Before the concurrent commit, seven isolated JVMs exercised the two closure
paths, direct return, stale draft omission, original save recovery and status
2 for both unavailable modes. New tests cover the command transitions.
No schema change. No archive added. Next compare whether a prior pause meets
the learner's needs and review a stale draft alongside an unchanged parent.

## Shared activity engine trial

Rechecked both draft heads (#33 and #23) against unchanged main branches
6146bb5 and a160035. Clean IDE clones. The user now wants a shared engine.
Decision 004 separates interpretation from execution. Three activities now
share current-session selection, mode availability, source authorization
and the need for an immutable result. Move those transitions into study.
The CLI interprets input and displays outcomes. Keep recommendation policy,
confirmation and checkpoint files outside dispatch. Reuse existing workflow,
navigation and revision state rather than introducing an engine per mode.
Do not serialize executors or replay commands on resume. Review if another
client needs streaming, cancellation or approved external actions.
The CLI now rebinds the engine after verified recovery. Keep the
engine short-lived and persist only study state. Quick lookup has no session.
Existing CLI cases passed. Verify the typed boundary independently next.

## Engine verification

238 tests passed with Java 25 in both the clean build and simulated CRLF run.
An independent Java caller restored the original comparison and visit list,
finished the exercise and returned to its note. Access denial blocked cached
navigation and response changes. Four separate JVMs verified nested return
and rejection of BOUNDED_AI and AGENT_LED with exit 2. Only NON_AI runs.
The checkpoint format and retention policy remain unchanged. The engine
covers lookup, revision, Back, new session, switch and direct resume.
Closure confirmation, refresh, drafts and persistence remain separate.
Next review these boundaries against a draft enhancement activity. Personal
closure comparison is still pending before any archive or retention change.

## Note enhancement • 2026-12-20

Before implementation, choose a reversible recap addition as the first enhancement. Reuse the one session draft so an explanation can become a proposal without copying text. Opening a preview adds a return point. Editing changes the shared draft, so every return to that proposal shows the latest edit. Back and resume retain it. Discard removes its return points and keeps visit history. Separate sessions can hold independent proposals.

Compare against the pinned recap. A preview grants no write permission. Applying changes later requires a fresh version check and explicit approval of the exact change. Defer multiple proposals per session, automatic suggestions and provider calls. Both AI modes must reject unsupported work before access. Verify nested return, changed sources, old saves and a restart with edits before review.

The first build exercised switching, discard and changed-source rejection. The previous unknown-header test reserved v3. Move its unsupported example to v4 and add a v3 guard against a preview with no draft. Explicit outer recovery without a draft drops dependent previews only after locating the enclosing question.

### Verified preview trial

Use `StudyActivity.Enhance` with an addition to start on a note or revision, or empty to reopen the session draft. `EditEnhancement` requires preview focus. The immutable view exposes the original recap and proposed addition separately. The CLI renders both, including a missing recap. A comparison is against the captured version. Use /recap then /refresh to check for drift. Exact restore still rejects a changed source.

Version 3 adds a preview marker pointing to the session draft and a title-only enhancement visit with the note request. The visit survives discard. Older layouts remain in use for histories without enhancement. No new retention policy. Exact return requires a successful pause and unchanged verified sources. Unsaved input and abandoned sessions are outside that guarantee.

Java 25 clean build and simulated CRLF each passed 244 tests. Separate packaged processes verified a question 2 answer across edit, pause, restore, resume and reopen. BOUNDED_AI and AGENT_LED each exited 2 without executing. Next review whether to surface a live difference directly beside the pinned comparison. Any future write needs a separately approved exact version and conflict handling.

## Review and approval trial · 2026-12-20

Implementation #33 at 8539a45 and planning #23 at 385b473 still match the local branches. Main remains 6146bb5 and a160035. No concurrent edits seen. Earlier stash left intact.

Apply only after the user reviews the displayed addition and explicitly approves that version. A second explicit action publishes a private Markdown copy. Overwriting a sample would invalidate other sessions and earlier snapshots. A copy preserves them and avoids conflating approval with a Git operation. Keep whole-note change detection through publication, including source sections outside the recap. Refuse stale versions and existing output names. Editing returns to a draft. Rejection retains text for amendment. Resume must restore the decision without replaying a write. Provider suggestions cannot bypass the same checks. Defer in-place writes, automated merging and a complete decision journal.

Decision state now belongs to the session draft. The v4 reader carries status, review ID and content version even while another activity is focused. Reuse earlier formats when no decisions remain. Next verify the Markdown copy adapter and CLI.

The first compile identified missing handling of the new transition in the CLI switch. Added the decision handler and explicit ID prompts. Approval alone has no file effect.

The CLI transition handler restored the green 244-test baseline. Sample publication uses the existing private no-overwrite store. Bind approval to a digest of source path, full original bytes and generated bytes. Parse the result and verify that only the displayed recap addition changed. Next test interrupted approval, stale IDs, source drift, denied access and no-clobber behavior.

249 tests passed after adding restart, rejection, stale version, missing recap, no-overwrite and malformed input cases. Added a mixed-session check, fixed stable decision identifiers in v4 and reused the CLI save directory label. Next verify both line-ending configurations and packaged runs.

### Trial verification

250 tests passed on Java 25 with normal and simulated CRLF separators. Six isolated JVM invocations exercised review, restore, approve, switch, restore, apply, resume question two, restore the applied state and reject both unavailable modes. Verified the exact copy bytes, 0600 permissions and unchanged original. No real user note or vault was used.

Try rejection then edit. The earlier ID cannot authorize that edit. A previous save is an independent snapshot and can still contain its original decision. No global revocation ledger exists. Copies outlive saves and require separate deletion. Revisit conflict handling, feedback history and copy management before wider use.

## Refactoring review

2026-12-20 · Implementation #33 and planning #23 merged. The earlier draft
labels and verification steps describe the path to that baseline. The
[implementation review](https://github.com/saharshpoddarorg/personal-digital-platform/pull/34)
separates parsing, study actions, Markdown insertion and checkpoint encoding.
The writer and reader each own one payload. Shared layout rules preserve
the version chosen for an inactive reviewed draft. Keep the serializer as
the reusable Java entry point. This illustrates Decision 004 without
selecting a remote API or changing the accepted product direction.

For this Java refactoring the user chose compile-time non-null contracts
over explicit runtime guards and null-exception tests. A caller violating
the closure contract can discard active work. Domain checks still cover
blank content and both valid closure outcomes. This is an implementation
choice, with no new retention, publication or learning-history policy.
Review direct writer and parser preconditions before using these helpers
outside the sample. O04 and O18–O19 remain open.

### Top-level Java types · 2026-12-20

The requested follow-up to #34 replaces nested Java types with named
contracts and variants grouped by responsibility. Distinguish the CLI
command from the study activity and its result even when all three
describe lookup. Keep sealed variants together. Duplicate aliases would
complicate exhaustive switches. Consumers will need new imports and a
rebuild. Decision 004 and O04, O18 and O19 retain their current scope.
The user asked to rename generic types as needed. LookupCommand,
LookupActivity and LookupTransition now name distinct roles. Locally
verified all 267 tests including checkpoint fixtures and a pause and
restore in separate JVMs. No product decision changed. Next review
the names before publishing with authorization.

### Responsibility review · 2026-12-20

Implementation #34 and planning #24 merged before local package work.
Following the verified extraction, review the whole application by behavior.
A terminal asks for a save. Sample wiring chooses the destination, the
checkpoint service verifies live material and the codec handles bytes.
Preserve Decision 004 and the unresolved O04 and O18–O19 product questions.
The local Java trial groups conversation, grammar and terminal output
separately from retained state, navigation, authorization and persistence.
Keeping execution modes with the dispatcher caused a cycle through its
result types. Shared workflow contracts remove that cycle. A single Gradle
project still suffices. Keep O12 open. There is no new module decision.
The sample now resolves a single optional destination for both writers
and continues to serve notes without a usable home. Verified 268 tests,
six matching CLI scenarios, two-way checkpoint exchange and no compiled
package cycles. [Implementation PR #35](https://github.com/saharshpoddarorg/personal-digital-platform/pull/35)
contains the migration guide and the verified code at 7a747c1. Compared
with main at 44d5ebf, all 267 existing tests remain and the new case
checks reading when neither writer is available. The new public session
methods expect validated state. Prefer the checkpoint service for recovery.
Review those access changes and the Java names before any merge.

### Contract compilation · 2026-12-20

O12 remains open. A separate interfaces_src tree could mean another
folder in main or a separate compilation. Its name alone cannot tell
us which. A temporary Java 25 experiment compiled the recap workflow
and Markdown reader independently against shared note contracts,
including value types, access failures and validation. The adapter
also needed its insertion helper. This covers the read path only.
Proposed for now: keep one Gradle project. Revisit when an independent
consumer needs a smaller classpath or the build must enforce isolation.
Prefer cohesive library boundaries and one owner for each Java package.
No module decision or change to Decision 004.

The user clarified that the example uses separate interface, framework
and logic modules. Factories supply implementations, but their location,
registration mechanism and artifact boundaries are unknown. A likely
pattern is shared contracts with external wiring. The sample already
does this with constructor injection. Mirrored packages are optional.
Prefer a narrow capability contract over a single dependency shared by
unrelated consumers. Revisit O12 if a specific forbidden dependency
must fail compilation. Both baseline PRs have merged.

**Proposed hybrid, 2026-12-20.** Keep one Gradle project and organize
by capability. A global API would expose unrelated contracts. Splitting
every capability into API and implementation artifacts would create
maintenance work without a consumer for each artifact. Extract a small
contract only when a consumer needs independent compilation. Keep
concrete assembly in the application. The read-path probe supports this
for note lookup. StudyCheckpoints still constructs StudyFileStore directly.
Revisit that dependency if storage-independent study code becomes a goal.
No build or implementation change was requested.

### Hybrid architecture audit · 2026-12-20

Hybrid direction selected for analysis. Decide the actual module proposal
using evidence across the whole sample, including tests. Compare shared
contracts, capability modules and simpler alternatives. No implementation,
publication, module count or deployment choice approved. O12 stays open.

**Recommendation after verification.** Use notes, study and app as the
first proposed Gradle projects. The shared contracts and external object
creation preserve the useful dependency direction of a layered approach.
Keep reading interfaces, values, access errors and text helpers in notes.
A global interfaces module would need the study model and source service
through EnhancementTarget. Per-capability API pairs would expose much of
study without a second release consumer. The existing application can
assemble the concrete implementations without a service registry.

Tested the unchanged Java sources on isolated classpaths. All 268 cases
passed on the baseline and in both the three- and six-group experiments.
The smaller design keeps CLI and local storage off the engine classpath.
Later split files, markdown and checkpoints from app if a second client
needs a single adapter or sibling isolation becomes a requirement. Keep
the real-storage engine integration test in app. Five CLI transcripts
and two-way exchange of reviewed saves agreed with the baseline. No
Gradle subproject or distribution migration was tested. The implementation
checkout holds the source-linked review in docs/architecture/module-review.md,
class-inventory.md and class-dependencies.md. See Decision 004 and O12.
First unfinished action is a separate decision to approve or defer the
three-project migration. No deployment or publishing change is implied.

### Three Gradle projects · 2026-12-20

The user authorized local implementation and regression review of the
three-project recommendation. Keep one application, delegate note
access through contracts and isolate the live engine from storage.
Further adapter separation remains deferred. Publication was initially deferred.

**Verified locally.** Gradle 9.9.4 and Java 25 passed after each move.
The clean build retained all 268 baseline identities across notes (7),
study (28) and app (233). The engine builds without app. Real-storage
integration stays in app. Five installed-command scenarios and two-way
reviewed draft restoration matched main. Select the owning project for
filtered tests because Gradle checks each selected suite for matches.
See implementation docs/sessions/2026-12-20-gradle-modules.md for
reproduction and limits.

**Publication follow-up.** The user authorized commits and PRs in both
repositories for this migration. Merge requires separate authorization.

The final review repeated the clean build, all 268 cases, five CLI
comparisons and two-way draft restore successfully. Only the source
locations changed across the 179 Java files.

[Implementation #36](https://github.com/saharshpoddarorg/personal-digital-platform/pull/36)
and [planning #26](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/26)
were opened against main. Commit `9d084be` contains the build and moves,
`0386549` the implementation guides and `697e99c` the planning rationale.
Review both branches before any separately authorized merge. Reconcile
the main trees and restart records after a change in PR status.

### Post-merge architecture review

On 2026-12-20 both PRs merged. Implementation main at `7794868` and
planning main at `d472292` matched the reviewed trees. Two full runs
matched 268 tests each. Isolated study build, launcher parity and
cross-version restore passed. No remaining PRs at verification.

**Proposed.** Protect the active session invariant inside study first.
A standalone Java caller recorded a completed outcome for a future slot
and then activated that slot by creating the next session. The file
reader already constrains numbers to existing slots. Add a failing
study test first and require atomic validation. Then consider routing
confirmed restart through the engine, separating checkpoint dialogue
inside app and adding automated build checks. Leave O12 open. Extra
modules would not prevent invalid session state. See the implementation
session 2026-12-20-gradle-modules.md for the example and acceptance checks.
No implementation or follow-up publication authorized.

### Study activities follow-up

Steps 1 and 2 authorized locally. Validate session outcomes as a unit,
then route session mutations and refresh through the study engine. Keep
confirmation and rendering in the client. Verify against merged #36.
Additional modules and publication were initially deferred.

**Implementation review.** Baseline 7794868 reproduced the invalid zero
and future slot cases. The study layer now checks all slots before applying
any outcome. Confirmed restart, closure, objective changes, draft start
and discard, and refresh share the engine's access and mode checks.
The client retains preview, confirmation, read-only display and checkpoint
binding. This preserves a single decision about each mutation for future
clients without promising an external service API. Exhaustive Java clients
need new activity and transition cases.

The full suite grew from 268 to 278 passing cases, with all originals
retained. Isolated study build, ten CLI comparisons, byte-identical
session saves and two-way restore passed. See implementation
docs/sessions/2026-12-20-study-activities.md.

**Publication review.** Commits and PRs for the verified session work
are now authorized. Merge and the next architectural change remain separate.
The publication rerun passed 278 cases twice, the independent study
build and all ten transcript comparisons. Both versions restored each
other’s saves. No change to the three-project decision.

[Implementation #37](https://github.com/saharshpoddarorg/personal-digital-platform/pull/37)
and [planning #27](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/27)
opened against main. See the current checkpoint for review order.
Verify both PR states and reconcile the main trees after any merge.

### CLI checkpoint and presentation separation

Implementation #37 and planning #27 merged at 7b906dd and 701fed0.
Both main trees matched the reviewed heads. The user authorized local
extraction of checkpoint commands and transition presentation. Keep
the restore window in the loop, binding in ExplorationCommands, and
verification in StudyCheckpoints. Pass current sessions into pause so
a restored answer survives another save. A run-scoped presenter handles
snapshot notices and suggestions without retaining a mutable session set.
The focused tests passed before each move. All 280 cases passed after
both. No module change was needed.

**Verified locally.** Clean build and separate rerun each passed all
280 cases, retaining all 278 originals. Fifteen CLI comparisons and
two-way recovery matched the merged implementation. Recovery management
left identical save files. The presenter reuses revision notices in cli.
Keeping it there avoids making cli.output depend on the command layer.
See implementation docs/sessions/2026-12-20-cli-presentation.md.

**Publication review.** Commits and PRs are authorized for both
repositories. Merge and further architectural changes remain separate.
The publication review repeated the full suite twice and verified the
two intermediate code states independently. All four runs passed 280
cases. Fifteen CLI scenarios and two-way save comparisons passed again.

[Implementation #38](https://github.com/saharshpoddarorg/personal-digital-platform/pull/38)
and [planning #28](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/28)
opened against main. See the current checkpoint for review order.
Reconcile the main trees and restart records after any merge.
