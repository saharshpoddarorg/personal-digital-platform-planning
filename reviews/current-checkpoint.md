# Current checkpoint

## 2026-12-20 · Activity return

Draft trial on `codex/activity-return` after 8539a45 and 385b473. Main still ends at 6146bb5 and a160035. Try `/enhance Idea` from a note or revision, `/review`, then `/approve ID` or `/reject ID`. Only an explicit `/apply ID` publishes a private Markdown copy. Editing clears the decision. Source files stay unchanged.
Use `/pause NAME` and `/restore NAME` across runs, `/resume` for a suspended question and `/enhance` for the proposal. Only NON_AI executes. Java 25 passed 250 tests twice, including simulated CRLF. Six packaged runs checked restart, exact copy bytes and both AI refusals.
Next review the copy and return flow together. Decide how to reconcile source drift and retain decision history. Archive and personal closure review remain open. No merge requested.

[Implementation #33](https://github.com/saharshpoddarorg/personal-digital-platform/pull/33) · [Planning #23](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/23)

[Activity trial](../design/discussions/2026-12-20-activity-return.md) on codex/activity-return. Implementation through #32 and planning through #22 merged.
Integrated 6146bb5 and repaired four runtime validation failures. 234 tests passed twice.
Try /resume N for direct revision return or /outer NAME N without-draft for a separate branch.
Only NON_AI runs. Personal closure review remains open. Review archive needs before changing retention.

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

[Implementation #26](https://github.com/saharshpoddarorg/personal-digital-platform/pull/26) · [Planning #19](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/19) · Both target main independently.

[Reconciliation and trial](../design/discussions/2026-12-18-checkpoint-management.md) on codex/checkpoint-management.
Implementation #25 merged. Planning #18 recovered from its parent branch after #17 merged.
The sample passed 183 cases twice and a four-process walkthrough. Review
the 30-day reminder, stale nested frames and explicit lifecycle transitions.
NON_AI only. Keep O17–O20 open.

## Previous baseline


Verified: 2026-12-18 (Asia/Kolkata). Start with [project/idea map](../START-HERE.md).

## Current stage

[Guided revision](../design/discussions/2026-12-17-guided-revision.md) passed
155 cases twice on codex/guided-revision with opt-in local recovery. Previous baseline follows.

Implementation #22 and planning #16 merged. The [iteration map](iteration-map.md)
tracks [source isolation and fresh starts](../design/discussions/2026-12-17-source-isolation.md).
Both runs passed 126 cases including the suggestion trial. Only NON_AI runs. No persisted sessions.

## What remains authoritative

- Requirements U01–U35 and decisions 001–004 within their recorded statuses; explorations are not blanket architecture approval.
- 62 historical capability groups with bounded evidence coverage; dispositions remain undecided.
- O01–O20 remain visible. Resolve them as needed for increments, not as a prerequisite to any runnable work.
- Separate canonical vault remains future work. Java/Gradle are present implementation choices, not irrevocable product-wide mandates.
- Current working approach: small input/output examples and pair programming; no mandatory abstract schema sequence or optional tool trial.

## Recovery evidence and limits

Pre-framework remote heads: implementation `3cdf6f56a4f3dda75981b0195d3116a91989002b`; planning baseline `6505e63b02b3bf82ab377e48f8e5f392800918ae`; learning-assistant `73bfb9caeefaba3c06cb1ac4362f0fd9ff8e6804`.
Read linked inventory/coverage/supplement/alternatives and requirements/questions plus current implementation code/handoff. Legacy README read as descriptive evidence; old integrations not executed. This is targeted restoration, not exhaustive historical re-audit. Previously unrecoverable interrupted chat context remains a known limit.

## Next and publication

Review [interrupted explanations](../design/discussions/2026-12-16-interrupted-draft.md).
Review stale sources and deletion after the local recovery trial. Verify the branch and open reviews via [RESUME](../RESUME.md) before continuing.

## History

[Prior October checkpoint](history/2026-10-31-checkpoint.md) and [prior detailed handoff](history/2026-12-14-prior-resume.md) retain earlier rationale and conversation details. Their “repository not yet created” and pre-merge instructions are superseded by current evidence, not current prohibitions. Do not remove old requirement/alternative meaning while correcting execution status.
