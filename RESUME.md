# Resume Personal Digital Platform planning

Checked: 2026-12-14. Start with [START-HERE.md](START-HERE.md): repository roles, prior ideas, accepted/provisional choices and next steps.

## Current checkpoint

The restart framework merged in [implementation #4](https://github.com/saharshpoddarorg/personal-digital-platform/pull/4)
and [planning #9](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/9).
The user resumed iteration 001. The [iteration map](reviews/iteration-map.md)
records the mode discussion, verified non-AI example and pending review.
Both isolated checkouts are on `codex/recap-workflow` based on
implementation `734f20b` and planning `1139c81`. Draft PRs requested. Merge requires separate approval.
Check the [implementation review](https://github.com/saharshpoddarorg/personal-digital-platform/pulls?q=is%3Apr+head%3Acodex%2Frecap-workflow) and [planning review](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pulls?q=is%3Apr+head%3Acodex%2Frecap-workflow) before resuming. Use the review branches until merged.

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
