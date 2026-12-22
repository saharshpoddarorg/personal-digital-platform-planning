# Iteration map and next decisions

## Checkpoint capacity · 2026-12-22

[Implementation #43](https://github.com/saharshpoddarorg/personal-digital-platform/pull/43)
and [planning #33](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/33)
merged at 46cf1ee and 7ae6b9e. Both trees matched the reviewed heads.
[Main CI](https://github.com/saharshpoddarorg/personal-digital-platform/actions/runs/50991925400)
passed for the implementation merge. Planning had no configured checks.

[Implementation #44](https://github.com/saharshpoddarorg/personal-digital-platform/pull/44)
and [planning #34](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/34)
opened from `fix/checkpoint-capacity` against their respective main branches.

In steps 3 and 4, checkpoint-enabled navigation rejects oversized permanent
fields before changing history. Failed pauses report the largest session
and distinguish history from editable text. All 327 tests passed twice.
Selected-session saving remains a proposal pending numbering, retention
and confirmation decisions. See [Capacity checks](../design/discussions/2026-12-21-architecture-review.md#checkpoint-capacity).

On main, ordinary lookup errors now leave exploration and drafts available for retry.
Confirmed denial still ends the run. Pause identifies affected sessions
when sources change or cannot be read and distinguishes name and storage errors.
The merged baseline passed 314 tests. See [Recovery review](../design/discussions/2026-12-21-architecture-review.md#exploration-recovery).

## After #41 and #31 · 2026-12-21

[Implementation #41](https://github.com/saharshpoddarorg/personal-digital-platform/pull/41)
and [planning #31](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/31)
merged at 71742ca and c98e9dc. Both reviewed trees match main.
History validation, visit protection and repeatable dependency preparation
are merged. Both clean reruns passed 304 tests. [Main CI](https://github.com/saharshpoddarorg/personal-digital-platform/actions/runs/50761844600)
passed with hosted action deprecation warnings. No open PRs at review time.

[Discussion and next decisions](../design/discussions/2026-12-21-architecture-review.md#post-merge-priorities)

Personal archive evaluation remains open.

The [current checkpoint](current-checkpoint.md) owns the long-break example and pending
work. Read [RESUME](../RESUME.md) for publication
and permissions. The following sections are historical.

## After #40 and #30 · 2026-12-21

[Implementation #40](https://github.com/saharshpoddarorg/personal-digital-platform/pull/40)
and [planning #30](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/30)
merged at 0259c01 and bc4b1c2. All 298 local tests and
[main CI](https://github.com/saharshpoddarorg/personal-digital-platform/actions/runs/50756710441) passed.
Typed pause limits, SDKMAN selection, dependency checksums, locks and
wrapper checks are on main. Windows and IntelliJ remain unverified.

[Review and verification](../design/discussions/2026-12-21-architecture-review.md#after-the-merge)

## Architecture review · 2026-12-21

[Review and alternatives](../design/discussions/2026-12-21-architecture-review.md)

**Merged** — capacity, destination labels, recovery validation,
package direction, CI configuration and earlier writer and parser fixes.
The clean build passed all 293 tests. The standalone study build and
installed launcher passed separately. See the [Planning stack](../design/discussions/2026-12-21-architecture-review.md#work-stack).
[Implementation #39](https://github.com/saharshpoddarorg/personal-digital-platform/pull/39)
and [planning #29](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/29)
merged at 04f8be8 and 8139fb6. Both main trees matched the reviewed
heads. Linux CI passed on implementation main.

## CLI separation · 2026-12-20

**Merged** — [checkpoint commands and transition presentation](../design/discussions/2026-12-20-activity-return.md#cli-checkpoint-and-presentation-separation).
CheckpointCommands receives the current sessions on pause.
ExplorationCommands binds the engine after verified restore.
StudyTransitionPresenter handles transition and recovery display.
All 280 tests passed twice, including two additional regression cases.
Fifteen CLI comparisons and two-way recovery matched the merged code.

[Implementation #38](https://github.com/saharshpoddarorg/personal-digital-platform/pull/38)
and [planning #28](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/28)
merged on 2026-12-21 at `40552c2` and `e2f21a1`. Both main trees match
the reviewed heads. No open PRs remained. The merge review passed 280
tests, 15 CLI comparisons, two-way recovery and an isolated study build.
IntelliJ and Windows remain unverified.

## Session activities · 2026-12-20

**Merged** — [session validation and engine separation](../design/discussions/2026-12-20-activity-return.md#study-activities-follow-up).
Invalid slot numbers now reject the whole outcome batch. Confirmed
restart and closure, objectives, draft changes and refresh use the
engine. All 278 tests passed twice, along with isolated study, ten
CLI comparisons and two-way restore. Exhaustive Java switches need
new cases. The earlier module review below is the merged baseline.

[Implementation #37](https://github.com/saharshpoddarorg/personal-digital-platform/pull/37)
and [planning #27](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/27)
merged at `7b906dd` and `701fed0`. The main trees matched the reviewed
heads. No PRs remained open at verification.

## Iteration 002 · Refactoring review · 2026-12-20

**Merged** — [three Gradle projects](../design/discussions/2026-12-20-activity-return.md#three-gradle-projects--2026-12-20).
Notes supplies shared contracts, study owns live workflows and app owns
the executable and local adapters. All 268 tests and compatibility checks
passed. O12 stays open for wider platform decisions.

[Implementation #36](https://github.com/saharshpoddarorg/personal-digital-platform/pull/36)
and [planning #26](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/26)
merged into main at `7794868` and `d472292`. Both trees matched
the reviewed heads. No open PRs remained at verification. The clean build
and independent test run matched all 268 cases without skips. Study built
without app. Five CLI comparisons and two-way recovery passed. GitHub
reported no CI checks. IntelliJ import and Windows launch remain unverified.

The [responsibility review](../design/discussions/2026-12-20-activity-return.md#responsibility-review--2026-12-20)
records why note contracts, session state and checkpoint encoding have
separate owners. The implementation build at `7a747c1` passed all 268
tests without skips, including every case on main. Six CLI transcripts
matched, reviewed drafts restored in both directions and compiled
dependencies were acyclic. This is evidence for the Java trial. O12 remains open.

**Deferred** — review the caller obligations for annotated Java arguments,
checkpoint writer lifetime and parser inputs. Then try `/review`, pause,
restore and return to the question with `/resume`. Only an explicit
`/apply ID` creates a copy. Source drift and decision history (O04),
personal closure and archive review (O18–O19) remain open. Only NON_AI runs.

## Earlier review

## 2026-12-20 · Iteration 002 remains in review

[Planning #21](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/21)
merged at `a2074e6`. [Implementation #31](https://github.com/saharshpoddarorg/personal-digital-platform/pull/31)
merged at `f6270b4`. The post-merge clean build passed 230 tests.
The [sample recovery prerequisite](../design/discussions/2026-12-19-session-lifecycle.md#checkpoint-availability-after-pr-31)
matters for the walkthrough. Only NON_AI runs.

**Next** — [compare completion and abandonment](../design/discussions/2026-12-19-session-lifecycle.md#return-after-refactoring--2026-12-20)
with and without an earlier save. The mechanics were verified. Personal
evaluation is pending. Decide whether a read-only archive would serve a
separate need. Then review outer return with a stale draft, the 30-day
reminder and IDE behavior. O17–O20 remain open. No new retention,
archival or learning history policy was approved.

## Historical baseline

## 2026-12-18 · Checkpoint management

[Reconciliation and trial](../design/discussions/2026-12-18-checkpoint-management.md) on codex/checkpoint-management.
Implementation #25 merged. Planning #18 recovered from its parent branch after #17 merged.
The sample passed 183 cases twice and a four-process walkthrough. Review
the 30-day reminder, stale nested frames and explicit lifecycle transitions.
NON_AI only. Keep O17–O20 open.

## Previous baseline


Updated: 2026-12-17. This is a planning-to-implementation index, not a committed delivery schedule.

| Stage | State | Evidence / next action |
|---|---|---|
| Historical extraction / planning migration | Recorded, bounded coverage | 62 K/L/G/E groups, crosswalk and source evidence. Completeness not asserted; no need to restart the audit |
| Architecture exploration | Ongoing, mixed decision status | Requirements U01–U35, decisions 001–004, explorations 001–006 and O01–O20 |
| Iteration 001: sample search → authored recap | Sample flow shipped through #15. Scope review active | [PR #3](https://github.com/saharshpoddarorg/personal-digital-platform/pull/3) merged; [implementation checklist](https://github.com/saharshpoddarorg/personal-digital-platform/blob/main/docs/iterations/iteration-001.md) covers published work. |
| Long-break continuity framework | Merged in implementation #4 and planning #9 | START-HERE, current RESUME/checkpoint, iteration record and session protocol; no automated memory service |
| Future iterations | Unscheduled | Capture/enhancement, richer navigation, guided learning, real vault and integrations remain candidates to evaluate, not approved delivery commitments |

## Iteration 002 · Implementation #22 and planning #16 merged

[Guided revision](../design/discussions/2026-12-17-guided-revision.md) builds
on #23 and planning #17. U29/O17 covers one to three voluntary checks,
immediate self-comparison and explicit pause of open responses. 155 cases passed twice.
Review refusal on changed sources and manual deletion of named checkpoints.

[Known denial](../design/discussions/2026-12-17-access-denial.md) passed 103 cases.
[Independent runs and fresh starts](../design/discussions/2026-12-17-source-isolation.md)
passed 121 cases twice. The O20 explanation hint and run-wide dismissal
bring the suite to 126 cases. Review frequency before expanding the trial. Cross-source sessions and persistence remain open.

The [refresh trial](../design/discussions/2026-12-16-refresh.md) began with 36
cases. The [IntelliJ review](https://github.com/saharshpoddarorg/personal-digital-platform/blob/main/docs/sessions/2026-12-16-class-review.md)
reconciled CLI edits, isolated command interpretation, derived choices from
typed views and clarified reference validation. All 80 tests passed at 3af55cf.
[Implementation #21](https://github.com/saharshpoddarorg/personal-digital-platform/pull/21) · [Planning #15](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/15)

The [in-memory trial](../design/discussions/2026-12-16-interrupted-draft.md)
covers session drafts under O18 and O19. The [shared behavior review](../design/discussions/2026-12-17-command-review.md) also covers O13. All 100 tests passed in the review
branch with normal and simulated CRLF output. Persistent recovery remains open.

### Earlier switching trial

[implementation #19](https://github.com/saharshpoddarorg/personal-digital-platform/pull/19) tested three isolated sessions. All 33 cases passed, including
invalid switches and restoring without another read. Historical work on `codex/exploration-restart` in both repositories. See the
[switching discussion](../design/discussions/2026-12-16-switching.md).
Personal review is deferred and can cover both steps together.

Implementation #16 reconciled the handoff. #17 documented Java conventions and added
a filename filter test. The user approved small increments and periodic combined reviews.
Review [the rationale](../design/discussions/2026-12-16-sessions.md) and [design](../design/explorations/006-session-memory.md).

1. Merged in [implementation #18](https://github.com/saharshpoddarorg/personal-digital-platform/pull/18) at 48f4665. All 25 tests passed with no skips.
   The [Strategy example](https://github.com/saharshpoddarorg/personal-digital-platform/blob/48f4665/README.md#explore-related-notes)
   restored the recap and original choices, kept both visits in history and allowed
   selection 1 again. Compare with one-shot recall. Exit discards the session.
2. Review navigation commands and limits together. Consider jump, named sessions,
   branching and direct related-note links separately.
3. Before storage, walk through a revision draft, stale source, expired permission,
   privacy/deletion and fresh session under the same objective (O17–O19).
4. Evaluate a deterministic suggestion with an explanation and dismissal (O20).
   Keep multi-mode orchestration and composer interfaces conditional on real use.

## Evidence through #15

[Implementation #14](https://github.com/saharshpoddarorg/personal-digital-platform/pull/14) raised the suite from 8 to 17.
[#15](https://github.com/saharshpoddarorg/personal-digital-platform/pull/15) fixed false misses when inspecting
a listed file fails. It placed method-level @NotNull above declarations and retained type-use annotations.
All 18 tests passed offline at 09ef1ea. The permissions case can skip on unsupported hosts.

| Priority or trigger | Pending item | Evidence to record |
|---|---|---|
| Earlier discussion | [Compare the post-recap experiences](../design/explorations/005-recap-execution-and-next-action.md) for quick lookup and study | Record the choice, reason, stop behavior and a missing-link example under O14 |
| Iteration 001 review | Confirm whether exact ref: syntax and single-note scope suffice for the experiment | User review of the two Strategy paths. Keep durable identity under O01/U30 separate |
| When using IntelliJ | Verify the current checkout, source root, wrapper, JVM and Application launch | Record what actually ran. Preserve unrelated local work |
| A second execution path | Revisit composition versus orchestration under O13/O15 | Compare required inputs, permissions, provenance, failure and cancellation behavior |
| Guided revision | Return to U29/O17 and L04 | Try one skippable question before selecting feedback and retention rules |

Other open decisions remain in [O01–O20](open-questions.md). The [inventory](../discovery/source-inventory.md)
retains 62 candidate groups. Neither this pass nor a merged implementation settles migration.

## Earlier evidence through #13

[Implementation #13](https://github.com/saharshpoddarorg/personal-digital-platform/pull/13)
merged through 8bc6514. Read the [combined guide](https://github.com/saharshpoddarorg/personal-digital-platform/blob/main/RESUME.md#review-guide).
The following supersedes December 14 naming and JUnit instructions.

- Application.createSampleWorkflow() serves Java and CLI callers. SearchNotes and SelectNote
  replace Query and Selection. NoteSearch and RecapReader share MarkdownNoteRepository.
  RecapWorkflow registers only NON_AI. Unsupported modes cannot silently fall back.
- RecapCommandParser preserves exact reference whitespace. RecapInput handles retries.
  RecapResultFormatter and RecapCliMessages separate results from diagnostics.
- Gradle remains the build tool. JUnit Jupiter and Mockito are test-only. Annotations
  are compile-only. Java stays at 25. Dependency updates require explicit application.
- Eight merged cases passed. The merged #14 follow-up added nine for conversations,
  storage failures and mode rejection at both entry points. All 17 passed offline.
  Personal review, optional IDE verification and linked-example scope remain open.

## 2026-12-14 · Historical iteration 001 review

The user asked where the three modes belong given the existing NoteSearch API, and whether an engine is needed.
[Decision 004](../design/decisions/004-workflow-interpretation-and-execution.md) remains conceptual.
The concrete Java design is provisional. Interpretation turns CLI input into Query or Selection.
RecapWorkflow takes mode separately. A future AI interpreter could still invoke deterministic execution.
The reader resolves only known sample references. A generic engine or three separate searches would
duplicate work. Revisit a shared execution interface when another implementation has real behavior
and guarantees to compare. Bounded generation from selected sources and adaptive agent-led exploration
are candidates only. Both currently stop explicitly. Neither implies permission or authored origin.

1. Review `strategy → 2` and `strategy → Other → memory → 1`. Offline Gradle and 13 temporary CLI checks passed locally.
2. Should the general recap offer the linked Java example? Review selected-note scope, missing material and provisional reference syntax.
3. Check IntelliJ launch when needed. JUnit was subsequently added in #12. PRs #5 and #10 merged. Integrations remain deferred.

## Cross-reference for iteration 001

U03 (retrieval), U05 (learning through pair programming), U24–U28 (interpretation/execution, modes, non-AI and understandable technology); K10, L04, E06. Decision 004 supplies conceptual constraints. O12–O15 retain unresolved contracts/coverage/provider questions. Implementation overlap does not decide whether to migrate or remove old learning-assistant code.
