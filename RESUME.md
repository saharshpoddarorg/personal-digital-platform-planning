# Resume Personal Digital Platform planning

## Recovery and dependency maintenance · 2026-12-21

[Implementation #41](https://github.com/saharshpoddarorg/personal-digital-platform/pull/41)
and [planning #31](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/31)
are open against main from `docs/architecture-after-40`.
Review the latest diffs and implementation CI before a separately authorized
merge. These changes are on the review branches. The merged baseline follows.

[Discussion and verification](design/discussions/2026-12-21-architecture-review.md#local-implementation-and-walkthrough)

History checks, visit protection and dependency maintenance passed 304
tests in each of three runs from the committed implementation archive.
Existing pins and save formats remain unchanged. Both closure outcomes
passed the walkthrough. Archive support awaits personal evaluation.

## After #40 and #30 · 2026-12-21

[Implementation #40](https://github.com/saharshpoddarorg/personal-digital-platform/pull/40)
and [planning #30](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/30)
merged at 0259c01 and bc4b1c2. All 298 local tests and
[main CI](https://github.com/saharshpoddarorg/personal-digital-platform/actions/runs/50756710441) passed.
Typed pause limits, SDKMAN selection, dependency checksums, locks and
wrapper checks are on main. Windows and IntelliJ remain unverified.

[Review and verification](design/discussions/2026-12-21-architecture-review.md#after-the-merge)

## Architecture review · 2026-12-21

[Review and alternatives](design/discussions/2026-12-21-architecture-review.md)

**Merged** — capacity, destination labels, recovery validation,
package direction, CI configuration and earlier writer and parser fixes.
The clean build passed all 293 tests. The standalone study build and
installed launcher passed separately. See the [Planning stack](design/discussions/2026-12-21-architecture-review.md#work-stack).
[Implementation #39](https://github.com/saharshpoddarorg/personal-digital-platform/pull/39)
and [planning #29](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/29)
merged at 04f8be8 and 8139fb6. Both main trees matched the reviewed
heads. Linux CI passed on implementation main.

## CLI separation · 2026-12-20

**Merged** — [checkpoint commands and transition presentation](design/discussions/2026-12-20-activity-return.md#cli-checkpoint-and-presentation-separation).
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

**Merged** — [session validation and engine separation](design/discussions/2026-12-20-activity-return.md#study-activities-follow-up).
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

**Merged** — [three Gradle projects](design/discussions/2026-12-20-activity-return.md#three-gradle-projects--2026-12-20).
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

The [responsibility review](design/discussions/2026-12-20-activity-return.md#responsibility-review--2026-12-20)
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
The [sample recovery prerequisite](design/discussions/2026-12-19-session-lifecycle.md#checkpoint-availability-after-pr-31)
matters for the walkthrough. Only NON_AI runs.

**Next** — [compare completion and abandonment](design/discussions/2026-12-19-session-lifecycle.md#return-after-refactoring--2026-12-20)
with and without an earlier save. The mechanics were verified. Personal
evaluation is pending. Decide whether a read-only archive would serve a
separate need. Then review outer return with a stale draft, the 30-day
reminder and IDE behavior. O17–O20 remain open. No new retention,
archival or learning history policy was approved.

## Historical baseline

## 2026-12-18 · Checkpoint management

[Implementation #26](https://github.com/saharshpoddarorg/personal-digital-platform/pull/26) · [Planning #19](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/19) · Both target main independently.

[Reconciliation and trial](design/discussions/2026-12-18-checkpoint-management.md) on codex/checkpoint-management.
Implementation #25 merged. Planning #18 recovered from its parent branch after #17 merged.
The sample passed 183 cases twice and a four-process walkthrough. Review
the 30-day reminder, stale nested frames and explicit lifecycle transitions.
NON_AI only. Keep O17–O20 open.

## Previous baseline


In this project, type **Resume**. [Recovery instructions](AGENTS.md#resume-without-prior-chat) cover both repositories and active drafts.

Checked: 2026-12-18. Start with [START-HERE.md](START-HERE.md): repository roles, prior ideas, accepted/provisional choices and next steps.

## Current checkpoint

[Implementation #24](https://github.com/saharshpoddarorg/personal-digital-platform/pull/24) · [Planning #18](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/18)

Review the parent drafts first. Verify the base branch after their merge.

On `codex/guided-revision` above implementation #23 and planning #17.
[Guided revision](design/discussions/2026-12-17-guided-revision.md) restores
nested activities across runs with an explicit named pause. 155 cases passed
twice and two JVMs verified return. Only NON_AI runs. Review changed sources,
file retention and deletion next. Read the recovery section in the discussion.

### Prior source-isolation trial

[Implementation #23](https://github.com/saharshpoddarorg/personal-digital-platform/pull/23) · [Planning #17](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/17)

Implementation #22 merged at e322d47 and planning #16 at adec2e0.
Both repositories use `codex/recap-source-isolation` for
[independent source permissions and fresh starts](design/discussions/2026-12-17-source-isolation.md).
Both configurations passed 126 cases. Scope is one source per invocation,
with temporary objective labels. See the [iteration map](reviews/iteration-map.md).
The O20 suggestion trial supports run-wide dismissal. Question trial above. Frequency is open. Durable recovery and identity remain open.

## Baseline before the merges

Implementation [#16](https://github.com/saharshpoddarorg/personal-digital-platform/pull/16)
and [#17](https://github.com/saharshpoddarorg/personal-digital-platform/pull/17)
merged through ea69f3a. The IntelliJ checkout matched that commit and was clean
when inspected. The earlier #13 snapshot is historical. Planning #11 merged.
[Planning #12](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/12)
carries these additions. Verify live status and local changes before continuing.

**Start here** · [Session decisions and alternatives](design/discussions/2026-12-16-sessions.md)
→ [memory and objectives](design/explorations/006-session-memory.md)
→ [iteration map](reviews/iteration-map.md). The user endorsed incremental trials,
including nested exploration, fresh starts and eventual exact resume. The first
trial on implementation branch `codex/session-continuity` is opt-in and in memory.
Merged [implementation #18](https://github.com/saharshpoddarorg/personal-digital-platform/pull/18) at 48f4665. All 25 tests passed, including snapshot reuse and fresh-session isolation. No persistent storage choice yet.
User review so far was high-level. Review the example together before broadening it.
Draft publication approved. Merges require separate approval.

## Read in this order

1. [Project and idea map](START-HERE.md) and [current checkpoint](reviews/current-checkpoint.md).
2. [Implementation checkpoint](https://github.com/saharshpoddarorg/personal-digital-platform/blob/main/RESUME.md) and its iteration record; verify live Git/PR state, since snapshots age.
3. Relevant [requirements U01–U35](requirements/requirements-register.md), decisions [001](design/decisions/001-import-review.md), [002](design/decisions/002-vault-platform-boundaries.md), [003](design/decisions/003-knowledge-navigation-and-review.md), [004](design/decisions/004-workflow-interpretation-and-execution.md), and [O01–O20](reviews/open-questions.md).
4. For a forgotten idea: [inventory](discovery/source-inventory.md), [crosswalk](discovery/source-capability-crosswalk.md), [detail supplement](discovery/candidate-detail-supplement.md), [historical alternatives](design/explorations/historical-alternatives.md), [evidence guide](discovery/evidence/README.md). Coverage is bounded; no need to restart the whole audit.
5. For deeper design: explorations [workflow](design/explorations/001-workflow-architecture-draft.md), [identity](design/explorations/002-note-identity-and-versioning.md), [tooling](design/explorations/003-personal-project-tooling.md), [information model](design/explorations/004-note-information-model.md).

## Working agreement

Small executable examples and explained Java changes; one behavior at a time, roughly a screen when practical. Keep tentative choices revisable. Do not equate merged documentation with approved design. The vault must remain independently useful; authored/generated/derived material differs. Mode selection is visible and is not permission. Version-specific proposal application and separate publication approvals remain in force.

The new platform uses learning-assistant as evidence, not an architecture template. Current Java/build choices do not settle all runtime/module/API decisions. One canonical note, navigation/learning paths, review and metadata requirements remain; schemas, conflict mechanics, mobile/offline, connector fidelity, source scope and retention are still open. Keep Other/free-text in clarification; do not force suggested choices or decide source scope without examples.

## Maintaining continuity

Capture discussion-only outcomes with status, reason, origin and links in their authoritative records. Update the current checkpoint and relevant iteration; retain prior rationale as history. Private ideas/evidence stay here. Public implementation records contain only public-safe summaries/pointers. The user-approved durable continuity agreement in implementation AGENTS.md remains in force; the new framework expands its practical templates without authorizing publication or future features.

Use main links for future handoffs after publication. The old codex/provisional-identity-tooling/RESUME.md branch is a legacy link: always compare it with main and open PRs. It was not updated by this branch/PR publication; do not assume an old branch is current.

[Prior full handoff](reviews/history/2026-12-14-prior-resume.md) preserves detail and earlier proposals. Its historical next steps/permissions are superseded where current evidence differs.

> Resume
