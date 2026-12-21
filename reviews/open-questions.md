# Open questions and review gates

Status reconciled: 2026-12-16. O01–O20 remain unresolved unless individually qualified below. These are recorded design questions, not unfinished publication tasks. No item below blocks the user's next question/concern. Formal design/implementation gates remain explicit.

| ID | Question / unresolved detail | Status / next treatment |
|---|---|---|
| O01 | Exact folder taxonomy, whether one primary parent is mandatory, relationship semantics and note identity/link preservation through moves | Open; stable identity independent of path provisionally agreed (U30); representation/link mechanics open in [identity exploration](../design/explorations/002-note-identity-and-versioning.md); primary-parent direction still provisional |
| O02 | Metadata fields, conditional requirements, format/location, generated versus inferred values and review rules | Open; mandatory/optional distinction desired; whole-note-first and minimal fields proposed in [information model](../design/explorations/004-note-information-model.md), no schema selected |
| O03 | Finalization thresholds and which validation issues, if any, block platform commit/push; enforcement outside the platform | Open; retain readable content and offer reviewed repairs; no blanket blocking rule approved |
| O04 | Ordinary revision conversations leave the vault unchanged and offer enhancements | [Preview trial](../design/discussions/2026-12-20-activity-return.md) leaves notes unchanged. The merged trial supports version-specific approval for a separate copy. The [refactoring review](../design/discussions/2026-12-20-activity-return.md#refactoring-review) preserves this scope. How should later in-place conflicts and decision history work? |
| O05 | Offline/unavailable-vault capture and pending overlap assessment | Assistant proposal awaiting later confirmation; avoid promising duplicate prevention without retrieval |
| O06 | Derived-view fallback representation, freshness, refresh/commit policy and dynamic navigation UI | Open; dynamic views plus readable fallback agreed in principle |
| O07 | Learning-path representation and ordering versus query-generated sections | Both behaviors desired; mechanics open |
| O08 | Phone offline reading/search scope, downloaded subset, refresh and synchronization experience | Explicitly unanswered; priorities already recorded in Decision 002 |
| O09 | Notion/Confluence editing feasibility, identity/version mapping, fidelity and reconciliation | Desired early capability; technical investigation pending |
| O10 | Detailed concurrency/conflict handling, rollback, interrupted/failed application and proposal persistence | Open; preserve conflicts and interrupt for review accepted for now; pause/show differences after affected-note changes provisionally agreed (U30); version-check mechanisms, write races/recovery unresolved |
| O11 | Privacy/local-cloud boundaries, backups/restore guarantees, accessibility/performance and search/learning quality criteria | Open; derive measurable expectations from use cases |
| O12 | Runtime/language, modules, agent/tool composition, deployment and migration dispositions | Open. The [Java package review](../design/discussions/2026-12-20-activity-return.md#responsibility-review--2026-12-20) preceded the [three-project build](../design/discussions/2026-12-20-activity-return.md#three-gradle-projects--2026-12-20). Notes, study and app merged for the Java trial. See the [follow-up](../design/discussions/2026-12-20-activity-return.md#post-merge-architecture-review). The [session work](../design/discussions/2026-12-20-activity-return.md#study-activities-follow-up) extends the engine contract. The [CLI extraction](../design/discussions/2026-12-20-activity-return.md#cli-checkpoint-and-presentation-separation) stays inside app. Further adapter isolation, long-term runtime and deployment choices remain open. |
| O13 | Final naming, operation-request schema, capability guarantees and composition of interpreter/executor variants | Typed search and selection implemented. [Composer versus engine](../design/explorations/005-recap-execution-and-next-action.md) is proposed. Revisit when a second executable path is specified |
| O14 | Which workflows have complete non-AI variants, recap content conventions, quality limits and behavior when required material is absent | Selected-note authored recap and missing-content notice shipped for samples. Next compare stopping, hinting and opening related notes. Product scope open |
| O15 | Concrete assistant integrations/access adapters, mode overrides, future routing rules, budgets, error/cancellation and fallback behavior | Both entry points reject unavailable modes before accessing notes. Providers, session control and routing remain open |
| O16 | Whether historical shared-workspace, collaborative editing/annotation and sharing capabilities belong in successor scope | Candidate only (K02/K14/E07; BLI-077/079); preserve ideas, no multi-user or sharing approval |
| O17 | Revision experience/feedback defaults, authored question/answer conventions, and session versus saved-progress/history retention | U29 [guided trial](../design/discussions/2026-12-17-guided-revision.md) uses authored self-comparison. Review previous-answer retention. Provisional defaults accepted; immediate feedback and optional test mode proposed; see the [architecture draft](../design/explorations/001-workflow-architecture-draft.md); retention remains open with O11 |
| O18 | How do back, history, jump, branching and cross-session switching interact? | U31–U32. See [lifecycle and outer branching](../design/discussions/2026-12-19-session-lifecycle.md). Nested return and interrupted revision demonstrated across processes. Review [direct return and optional draft omission](../design/discussions/2026-12-20-activity-return.md). |
| O19 | What is saved, forgotten, migrated or invalidated across the four memory scopes and objectives? | U32–U34. Review [independent runs and fresh starts](../design/discussions/2026-12-17-source-isolation.md). [Management trial](../design/discussions/2026-12-18-checkpoint-management.md) covers scoped retention and explicit recovery. Named local saves require a [usable home path](../design/discussions/2026-12-19-session-lifecycle.md#checkpoint-availability-after-pr-31). [Compare closure and optional archive](../design/discussions/2026-12-19-session-lifecycle.md#return-after-refactoring--2026-12-20) before changing retention. Review [stale sources and deletion](../design/discussions/2026-12-17-guided-revision.md), migration and interrupted actions. See [design](../design/explorations/006-session-memory.md). |
| O20 | When should suggestions appear, expire or stop recurring? | U35. [Recap hint](../design/discussions/2026-12-17-source-isolation.md) repeats on deliberate selection. Review frequency and run-wide dismissal. |

## Remaining review gates

- Starting draft design is authorized using the captured inventory as a working baseline; no exhaustive completeness claim. Investigate targeted gaps as needed.
- Review the starting architecture draft iteratively; no full architecture is approved.
- Implementation repository and initial search/build are already created. Apply authorization boundaries to further increments, vault creation and additional tooling changes; do not re-request already satisfied creation gates.

## Completion accounting

Repository boundaries and planning migration are completed. Migration pointer PR [94](https://github.com/saharshpoddarorg/learning-assistant/pull/94) was merged at 73bfb9caeefaba3c06cb1ac4362f0fd9ff8e6804. Historical evidence remains at the pinned origin.

This register preserves unanswered questions rather than requiring premature decisions. Add answers with rationale and affected requirement/decision IDs; keep superseded reasoning recoverable.

## Holistic review follow-up

[Review findings](2026-10-28-holistic-review.md) and the [candidate supplement](../discovery/candidate-detail-supplement.md) preserve compressed historical detail. Their inclusion does not create implementation tasks or resolve the open questions above. Planning PRs 1 and 2 are merged. The October 31 architecture draft is a subsequent proposal, not part of the historical review.
