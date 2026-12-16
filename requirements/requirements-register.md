# Requirements register

Status: discovery baseline, not a finalized SRS.
Accepted preferences below still need measurable acceptance criteria.
As of 2026-12-16, implementation through #15 covers sample title search,
selection, topic changes, authored recap display, missing content and read failures.
JUnit and Mockito are in use. U03 and U24–U28 have partial implementation evidence.
Broader product scope stays open. See the [iteration map](../reviews/iteration-map.md).

## Confirmed direction and boundaries

| ID | Record | Status / origin |
|---|---|---|
| U01 | Long-lived Personal Digital Platform; PKM and Learning first; Productivity and Planning evolve from real need. | User context transfer |
| U02 | Manual editing and platform-driven creation/import/organization/linking/enhancement via deterministic code/APIs, configured flows or AI agents. | Accepted mechanism-independent scope; Decision 002 |
| U03 | Rich navigation, metadata, tags, relationships and lexical/semantic/AI retrieval. | User preference; sample title search implemented, broader retrieval open |
| U04 | Desktop and mobile access, portability, privacy, backups, longevity. Windows/macOS laptops and Android/iPhone were mentioned; phone priorities are in U15. | User preference; platform parity, offline scope and measurable requirements pending |
| U05 | Learn software engineering through iterative architecture discussion and pair programming. | User preference |
| U06 | Existing repo is reference and evidence, not approved architecture; intentional review of retained/removed/rebuilt ideas. | Explicit user instruction |
| U07 | Complete extraction -> user confirms coverage -> further brainstorming/questions -> starting draft design -> authorization before new repo/IntelliJ/implementation. | Historical user sequence; subsequently shifted to small authorized executable increments, see current checkpoint |
| U08 | Save extraction and decision references for future design. | Initially stored through learning-assistant PR #91; active records migrated to personal-digital-platform-planning with user authorization on 2026-10-27 |
| U09 | User created the separate public personal-digital-platform repository for the redesign. learning-assistant remains reference material, not an inherited architecture. | Original intent 2026-10-27; repository creation and search/build subsequently completed through implementation PR #3; broader implementation not blanket-authorized |
| U10 | Independent Git repositories for the platform and canonical vault; configured vault location and usability without the platform. | Accepted planning direction, 2026-10-27; Decision 002; platform now exists, canonical vault creation remains pending |
| U11 | Authored knowledge plus dynamic derived views with readable fallbacks; underlying notes understandable without macros. | Agreed in principle; refresh/storage policy open |
| U12 | Manual local edits or explicitly authorized proposal application; commit/push requires review and explicit approval independently of permission to edit/apply. | Accepted rules, 2026-10-27; Decisions 001/002 |
| U13 | Preserve originals, expose meaningful conversion loss and resolve it explicitly; preserve conflicting edits and interrupt for review. | Loss rule accepted; conflict handling accepted for now, mechanics open |
| U14 | Notion/Confluence editing desired early with reconciliation into the authoritative vault. | Desired capability, not initially required; feasibility/fidelity open |
| U15 | Phone reading/search, remote refresh and inbox capture precede proposal review, finalized-note editing and commit/push actions. | User priority; offline-search scope open |
| U16 | One canonical note with links from elsewhere; folder-like navigation. | Working preference; exact organization open |
| U17 | Expandable descendant navigation to leaf notes, with parent overview and optional learning guidance; multiple retrieval/browsing routes. | User requirement direction; exact tree/graph UI open |
| U18 | Support explicitly ordered learning paths and automatically discovered material. | User preference confirmed; representation open |
| U19 | Mandatory/optional and applicable conditional metadata; inferred values and repairs reviewable, content stays accessible. | Agreed direction; schema/enforcement open |
| U20 | Quick capture may remain inbox material for later review/enrichment and approved commit/push. Check existing knowledge before integrating; enhance rather than duplicate useful existing material. | Agreed behavior; unavailable-vault overlap fallback not settled |
| U21 | Existing notes with problematic edits remain in place; changes/issues need review rather than moving accepted notes to inbox. | Explicit user agreement |
| U22 | Ordinary revision conversations leave the vault unchanged by default while offering useful enhancements. | Provisional only; user remains unsure |
| U23 | Initial emphasis on career/software-engineering learning, with possible personal learning, notes and finance topics. | User scope preference; broader domain detail open |
| U24 | Separate request interpretation from workflow execution, connected by an explicit operation request; variants can be chosen independently. | Agreed conceptual direction, 2026-10-28; Decision 004; naming/contracts open |
| U25 | Support non-AI, bounded-AI and agent-led approaches where useful; an AI entry point can invoke a non-AI operation. | Agreed direction; no requirement for three implementations of every capability |
| U26 | Default mode per workflow with explicit override; visible selection and no silent escalation to AI. | Agreed direction; automatic rule-based selection not selected |
| U27 | Prefer complete non-AI workflows where feasible; initially assemble existing recap material and disclose missing content rather than promise arbitrary synthesis. | User preference and initial recommendation; exact coverage and quality criteria open |
| U28 | Evaluate technology for user understandability/maintenance; Java familiarity matters without mandating Java-only implementation. | User preference; stack selection open |
| U29 | Guided revision offers a skippable understanding check, one question at a time up to three; answers tailor the current session independently of saving learning progress. | Provisional defaults accepted 2026-10-31; feedback/experience variants remain proposals in the first architecture draft |
| U30 | Stable note identity independent of filename/folder; track exact reviewed content version; pause and show differences if an affected note changes before application. | Provisional behavioral defaults accepted 2026-10-31; identity storage/schema and concurrency implementation remain open |
| U31 | Seamless workflow transitions, nested exploration, multiple sessions and return to interrupted work. | Endorsed direction. Stack plus history preferred. |
| U32 | Support fresh starts and exact long-break resume for retained sessions. | Endorsed direction. Retention, recovery and migrations open. |
| U33 | Optional objectives and plans across sessions plus ad-hoc use. | Endorsed direction. Relationships and milestone rules provisional. |
| U34 | Independently control session memory, learning evidence, accepted knowledge and preferences. | Endorsed direction. Consent and deletion semantics open. |
| U35 | Independent recommendations with deterministic support. User chooses whether to act. | Preferred direction. Timing and ranking open. |

## Traceability

U31–U35 extend U05 and U24–U30. See [session discussion](../design/discussions/2026-12-16-sessions.md),
[design](../design/explorations/006-session-memory.md) and O17–O20.

- U02 maps to inventory K01–K07 and review behavior R01–R10.
- U03 maps to K08–K11.
- U04 affects all domains; offline, privacy, backup and performance targets remain unspecified.
- U06–U07 map to G06–G08 and the completeness-review gate.
- U10–U16 map to [Decision 002](../design/decisions/002-vault-platform-boundaries.md), which links related inventory IDs and historical alternatives.
- U17–U23 map to [Decision 003](../design/decisions/003-knowledge-navigation-and-review.md); unresolved details are in the [open-question register](../reviews/open-questions.md).
- U24–U28 map to [Decision 004](../design/decisions/004-workflow-interpretation-and-execution.md), E04/E16 and open questions O12–O15.
- U29 maps to L02/L04/L05 and the [first architecture draft](../design/explorations/001-workflow-architecture-draft.md); O17 preserves feedback and retention questions.
- U30 maps to K04/K05/K09/K15, Decisions 001/002 and the [identity/versioning exploration](../design/explorations/002-note-identity-and-versioning.md); O01/O02/O10 retain mechanism questions.
- [Personal project tooling](../design/explorations/003-personal-project-tooling.md) records provisional GitHub direction and Obsidian candidacy, not implementation mandates.
- Inventory candidates are not automatically accepted requirements.

## Deferred questions

- Initial concrete use cases and success criteria; product scope versus adjacent experiments.
- Agent count and orchestration; skill composition versus delegation; PKM/Learning overlap.
- Detailed vault representation, internal module organization, deployment and technology stack. Separate platform/vault Git repositories and canonical vault ownership are accepted in Decision 002; names/hosting beyond personal-digital-platform remain open.
- Manual editing, source retention, provenance, re-import, contradiction handling and cross-device concurrency.
- Granular review dependencies, rollback, interrupted/failed application and review persistence.
- Privacy boundaries, local/cloud processing and integration feasibility.
- Search quality/evaluation, learning progress/assessment and revision behavior.
- Backup/restore expectations, offline behavior, portability and accessibility.
- Which existing pieces to retain/refactor/merge/redesign/migrate/defer/intentionally remove.

See [inventory](../discovery/source-inventory.md), [review agreement](../design/decisions/001-import-review.md)
and [checkpoint](../reviews/current-checkpoint.md).
