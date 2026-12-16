# Resume Personal Digital Platform planning

Checked: 2026-12-16. Start with [START-HERE.md](START-HERE.md): repository roles, prior ideas, accepted/provisional choices and next steps.

## Current checkpoint

Verified [implementation #15](https://github.com/saharshpoddarorg/personal-digital-platform/pull/15)
merged at `09ef1ea` and [planning #11](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/11)
at `d1b11c3`. The sample recap, Gradle setup, 18 passing tests, file inspection
fix and annotation cleanup are on implementation main. Only NON_AI runs.
The separate IntelliJ checkout was still at #13 with a local RecapCliMessages edit.
Check it before switching. Chat messages and local edits do not sync automatically.

**Next conversation** · Compare the [post-recap options and engine proposals](design/explorations/005-recap-execution-and-next-action.md).
The user wants to brainstorm. No new behavior has been chosen. See the
[iteration map](reviews/iteration-map.md) for pending items, evidence and triggers.
The two documentation branches use `codex/iteration-1-reconciliation`.
Draft publication is authorized. Check live status before assuming either merged.

## Read in this order

1. [Project and idea map](START-HERE.md) and [current checkpoint](reviews/current-checkpoint.md).
2. [Implementation checkpoint](https://github.com/saharshpoddarorg/personal-digital-platform/blob/main/RESUME.md) and its iteration record; verify live Git/PR state, since snapshots age.
3. Relevant [requirements U01–U30](requirements/requirements-register.md), decisions [001](design/decisions/001-import-review.md), [002](design/decisions/002-vault-platform-boundaries.md), [003](design/decisions/003-knowledge-navigation-and-review.md), [004](design/decisions/004-workflow-interpretation-and-execution.md), and [O01–O17](reviews/open-questions.md).
4. For a forgotten idea: [inventory](discovery/source-inventory.md), [crosswalk](discovery/source-capability-crosswalk.md), [detail supplement](discovery/candidate-detail-supplement.md), [historical alternatives](design/explorations/historical-alternatives.md), [evidence guide](discovery/evidence/README.md). Coverage is bounded; no need to restart the whole audit.
5. For deeper design: explorations [workflow](design/explorations/001-workflow-architecture-draft.md), [identity](design/explorations/002-note-identity-and-versioning.md), [tooling](design/explorations/003-personal-project-tooling.md), [information model](design/explorations/004-note-information-model.md).

## Working agreement

Small executable examples and explained Java changes; one behavior at a time, roughly a screen when practical. Keep tentative choices revisable. Do not equate merged documentation with approved design. The vault must remain independently useful; authored/generated/derived material differs. Mode selection is visible and is not permission. Version-specific proposal application and separate publication approvals remain in force.

The new platform uses learning-assistant as evidence, not an architecture template. Current Java/build choices do not settle all runtime/module/API decisions. One canonical note, navigation/learning paths, review and metadata requirements remain; schemas, conflict mechanics, mobile/offline, connector fidelity, source scope and retention are still open. Keep Other/free-text in clarification; do not force suggested choices or decide source scope without examples.

## Maintaining continuity

Capture discussion-only outcomes with status, reason, origin and links in their authoritative records. Update the current checkpoint and relevant iteration; retain prior rationale as history. Private ideas/evidence stay here. Public implementation records contain only public-safe summaries/pointers. The user-approved durable continuity agreement in implementation AGENTS.md remains in force; the new framework expands its practical templates without authorizing publication or future features.

Use main links for future handoffs after publication. The old codex/provisional-identity-tooling/RESUME.md branch is a legacy link: always compare it with main and open PRs. It was not updated by this branch/PR publication; do not assume an old branch is current.

[Prior full handoff](reviews/history/2026-12-14-prior-resume.md) preserves detail and earlier proposals. Its historical next steps/permissions are superseded where current evidence differs.

> Resume from START-HERE.md, RESUME.md and the implementation iteration record. Verify local/remote/PR state. Give me a five-minute recap of completed work, pending work and relevant ideas with their status. Read original evidence selectively when needed. Propose one next step, starting with what should happen after a recap. Record useful discussions as we go.
