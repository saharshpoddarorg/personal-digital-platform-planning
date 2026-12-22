# Planning checkpoint · 2026-12-22

[Return here first](../RESUME.md) · [Project and idea map](../START-HERE.md) · [Iteration map](iteration-map.md) · [Open questions](open-questions.md)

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

## What is live

Implementation #41 and planning #31 merged at 71742ca and c98e9dc.
Iteration 002 remains under personal review. The sample supports authored
recaps, nested detours, guided questions, objectives, drafts, optional
suggestions, separate reviewed copies, independent sessions and named
local recovery. Closure preserves an outcome. An earlier save can restore
the previous draft and response. Recovery and recording learning progress
remain separate decisions. Only NON_AI runs. The sample is not a vault.

## First unfinished work

Verify both PR heads, checks and live defaults. Review any open PRs
before seeking merge approval. For merged PRs, confirm the reviewed changes
reached main. Step 5 proposes updating hosted CI
actions independently. Step 6 would enforce CLI storage boundaries.

The next product decision can be taken independently. Try a fictional
draft, answer one question, pause and compare completion with abandonment.
Would an explicit prior save be enough, or should a closed session retain
something else? Keep archive, learning evidence, accepted knowledge and
personal preferences separate. No implicit preservation or pruning.

## Pending work across the product

The following examples are ways to evaluate existing questions. They do
not schedule every capability. Use [U01–U35](../requirements/requirements-register.md)
and [O01–O20](open-questions.md) for the authoritative wording and status.

| Area | Established direction or working example | Unresolved choice and useful next example |
| --- | --- | --- |
| Session design and learning | U22–U23, U29, U31–U35. Guided questions, draft return, objective and suggestions work on fixtures. | O17–O20. Try a real learning detour with fictional text. Evaluate feedback, skip behavior, suggestion recurrence, closure and what should survive a new run. [Memory design](../design/explorations/006-session-memory.md) |
| Capture, import and enhancement | U02, U12–U13, U20–U22. [Decision 001](../design/decisions/001-import-review.md) separates preview, approval, application and publication. The trial writes a separate copy. | O03–O05, O10. Compare two overlapping fictional notes, approve a subset and change the source before applying. Decide conflict handling, persistence, rollback, offline inbox and conversion loss before real writes. |
| Vault, identity and redesign | U10–U11, U16–U21, U30. [Decision 002](../design/decisions/002-vault-platform-boundaries.md) keeps the canonical vault independent. No vault has been created. | O01–O02, O06. Move a note without losing links. Compare stable identity and version choices, metadata repair and readable fallbacks. [Identity](../design/explorations/002-note-identity-and-versioning.md) · [Information model](../design/explorations/004-note-information-model.md) |
| Discovery and paths | U03, U16–U19. [Decision 003](../design/decisions/003-knowledge-navigation-and-review.md) preserves multiple routes to one note. Search currently matches titles. | O01, O06–O07. Compare browsing a descendant, finding a note without metadata and following an authored learning sequence. Broader retrieval and quality measures remain open. |
| Workflow, AI and integrations | U24–U28. [Decision 004](../design/decisions/004-workflow-interpretation-and-execution.md) separates interpretation, execution and permission. No AI provider is enabled. | O12–O15. Use one recap to evaluate request contracts, non-AI completeness, cancellation, provider scope, costs and visible mode changes before adding an adapter. [Workflow draft](../design/explorations/001-workflow-architecture-draft.md) |
| Devices, privacy and sharing | U04, U14–U15. Phone reading, search and inbox capture precede editing. | O08–O11, O16. Decide offline subset, synchronization, backup restoration, local/cloud boundaries, accessibility, sharing scope and Notion/Confluence fidelity. No connector, installation or migration is implied. |
| Engineering and maintenance | Three projects and centralized Gradle policy. Local SDKMAN selection. Reviewed dependency preparation and versioned saves. | O12. Follow the [engineering priorities](../design/discussions/2026-12-21-architecture-review.md#post-merge-priorities). Revisit extra modules only with a concrete consumer. Check Windows, IntelliJ and actual upgrades independently. |

## Evidence and deferred scope

- [Capability map](../START-HERE.md#what-ideas-did-we-discuss) covers K01–K18,
  L01–L14, G01–G14 and E01–E16. Check the [62 groups](../discovery/source-inventory.md),
  [source crosswalk](../discovery/source-capability-crosswalk.md),
  [supplement](../discovery/candidate-detail-supplement.md) and
  [audit limits](../discovery/audit-coverage.md) before claiming migration.
  Career, books, adjacent productivity tools and older integrations remain
  candidates. Record a disposition when a real use case arises.
- [Alternatives H01–H12](../design/explorations/historical-alternatives.md)
  retain prior tradeoffs. [Tooling](../design/explorations/003-personal-project-tooling.md)
  remains provisional. The predecessor provides evidence, not a mandatory design.
- G01–G08 and G11. The user requested a one-phrase long-break handoff.
  **PDP logout** updates both records and **Resume** recovers their state.
  This workflow preserves decisions and pointers without assuming chat access.
- [Earlier checkpoint](https://github.com/saharshpoddarorg/personal-digital-platform-planning/blob/c98e9dcae927f8357b487e4bc1012a2ab78d0aa5/reviews/current-checkpoint.md)
  retains historical evidence and superseded next steps.
