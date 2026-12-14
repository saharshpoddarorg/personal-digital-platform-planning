# Resume Personal Digital Platform planning

Checked: 2026-12-14. Start with [START-HERE.md](START-HERE.md): repository roles, prior ideas, accepted/provisional choices and next steps.

## Current checkpoint

The public implementation repository exists and [PR #3](https://github.com/saharshpoddarorg/personal-digital-platform/pull/3) is merged. It provides sample Markdown title search, Application startup separation and Gradle tooling. Full note selection/recap is unfinished; JUnit and feature continuation were paused. See [current checkpoint](reviews/current-checkpoint.md) and [iteration map](reviews/iteration-map.md).

The user requested a durable framework after losing context during a break. The user authorized committing/pushing codex/restart-framework in implementation and planning and opening PRs. Publication is for review; merging remains unauthorized. No application or old learning-assistant code changed. The original IntelliJ working tree was clean and left untouched.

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

> Resume from START-HERE.md, RESUME.md and the implementation iteration record. Verify local/remote/PR state. Give me a five-minute recap of completed work, pending work and relevant ideas with their status. Read original evidence selectively when needed. Propose one next step, preserving paused-work and publication boundaries. Record useful discussions as we go.

## Publication receipt

The framework is committed and pushed on `codex/restart-framework` in both repositories:
- [Implementation PR #4](https://github.com/saharshpoddarorg/personal-digital-platform/pull/4): open for review, not merged.
- [Planning PR #9](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/9): open for review, not merged.

Use these review branches until merged; main does not yet contain this framework. The initial framework commits are implementation `fb2bb56` and planning `004cfba`; a follow-up documentation commit records this receipt. Verify live PR/commit state on resume. The original IntelliJ checkout remains untouched. No merge authorization has been given.
