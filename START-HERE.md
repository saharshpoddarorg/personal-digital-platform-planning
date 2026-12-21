# Personal Digital Platform — project and idea map

**Resume** restores the [current handoff](RESUME.md). **PDP logout**
runs the [two-repository checkpoint routine](https://github.com/saharshpoddarorg/personal-digital-platform/blob/69eb48f63d4836840ccfcefe60f9ec136eeb48e4/.agents/skills/pdp-logout/SKILL.md). Add “commit, push
and open paired PRs” to request publication. Merge is separate.

[Activity return and refactoring review](design/discussions/2026-12-20-activity-return.md#refactoring-review), [lifecycle review](design/discussions/2026-12-19-session-lifecycle.md) and [latest status](RESUME.md).

Read this after a long break. It summarizes preserved records; it does not make every idea an approved requirement.
For dated status read [RESUME](RESUME.md) and the [current checkpoint](reviews/current-checkpoint.md).

## The purpose and the three repositories

We want a long-lived personal platform, beginning with **knowledge management and learning**, while learning software engineering through small executable increments and pair programming. Productivity and other personal tools are future candidates.

| Repository | Authority / role | What to do there |
|---|---|---|
| [personal-digital-platform](https://github.com/saharshpoddarorg/personal-digital-platform) | Public current implementation | Build/run the Java experiment; its RESUME and iteration records own implementation progress |
| This private planning repository | Current requirements, ideas, rationale and traceability | Preserve accepted/provisional/proposed distinctions; resolve only questions needed for the next increment |
| [learning-assistant](https://github.com/saharshpoddarorg/learning-assistant) | Experimental predecessor and historical evidence | Follow inventory/source-index links to specific code, prompts, backlogs and deleted-history evidence; do not inherit its whole architecture |

The canonical Git-backed knowledge vault is a separate accepted direction, not yet created by this work. Public sample notes are fixtures. The optional Obsidian tool trial can remain skipped.

## Session design and discussion history

[Discussion index](design/discussions/README.md) · [Session design](design/explorations/006-session-memory.md) · [First trial](reviews/iteration-map.md).
The user endorsed direction for incremental review. Architecture and persistence details remain provisional.

## What happened so far?

1. Earlier learning-assistant experiments accumulated code, knowledge, skills/prompts, tools and many backlog ideas.
2. A bounded extraction preserved **62 capability groups** with maturity and evidence, plus a source crosswalk and detail supplement. It does not prove every historical sentence was recovered.
3. Requirements U01–U35, four decision records, design explorations and O01–O20 separated current needs from historical proposals.
4. The user shifted from long abstract design discussions to small Java examples and pair programming.
5. The public implementation repository was created; sample title search, a separate Application entry point and Gradle tooling shipped in [PR #3](https://github.com/saharshpoddarorg/personal-digital-platform/pull/3). The subsequent recap experiment merged in implementation PR #5.
6. A long-break recovery found stale publication and “repository not created” statements. The restart framework adds a short orientation, an iteration checklist and session records without replacing the evidence library.

## What ideas did we discuss?

Use this as a topic index into the [inventory](discovery/source-inventory.md), not a second backlog.

| Area / IDs | Preserved ideas | Current treatment |
|---|---|---|
| Knowledge capture/integration K01–K07, K18 | Capture conversations, files, URLs and phone notes; provenance; overlap checks; enhance existing notes; preserve re-import conflicts | Mechanism-independent capture/review direction accepted; connector/source mechanics open |
| Organization/retrieval K08–K11, K16 | Metadata, aliases, hierarchy, related notes, one canonical note with multiple routes; lexical, semantic/hybrid, faceted search | Navigation/metadata needs desired; current search matches sample titles and returns selectable references |
| Maintenance/portability K12–K15, K17 | Web extraction, source refresh/crawling, exports, readable fallbacks, history, cross-repository reconciliation | Historical mixture of code and proposals; migration/fidelity not verified |
| Learning L01–L07, L11–L14 | Explanations, adaptive teaching, code walkthroughs, exercises/quizzes, revision, prerequisites/paths, recommendations and curated resources | Learning is initial focus; non-AI authored recap shipped for fixtures, guided-question defaults provisional |
| Books/career L08–L10 | Reading lists, annotations, progress, interviews, career evidence and skill gaps | Preserved candidates, not tasks scheduled for iteration 1 |
| Continuity and delivery G01–G14 | Durable discussions/handoffs, idea capture, scope steering, traceability, decision rationale, review approvals, templates and consistency checks | Current restart framework applies these ideas to this project's working process; no platform automation claimed |
| Integrations/agents E01–E07, E13, E15–E16 | Search core, Atlassian/GitHub, IDE context, skills/MCP/agents, portable customization, environment tools and sharing | Evaluate from concrete needs; old runtimes/providers are not assumed interchangeable |
| Productivity/adjacent E08–E12, E14 | Goals/tasks/calendar, media manager, family tree, ebook reader, developer dashboard, snippets, accounting, daily companions, work playbooks and migration | Future candidates; do not silently add to initial scope or delete |

Important detail is also in the [candidate supplement](discovery/candidate-detail-supplement.md): vocabulary lifecycle, saved/faceted queries, collaborative annotations, response formats, staged cross-assistant portability, recovery and learning feedback.
[Historical alternatives H01–H12](design/explorations/historical-alternatives.md) preserve skills vs MCP/hybrid, orchestrators, languages, taxonomy, shared-module timing, vault layouts and build-vs-adopt choices. All inventory migration dispositions remain undecided.

## What is agreed, and what is still open?

- Accepted direction: independent platform/vault repositories, independently useful notes, explicit review/application and separate publication approval. [Decision 002](design/decisions/002-vault-platform-boundaries.md).
- Accepted review behavior: meaningful checklist items, partial review/subset application, combined preview and version-specific approval. Mechanics and some workflow vocabulary remain open/provisional. [Decision 001](design/decisions/001-import-review.md).
- Desired: hierarchy, metadata, links, authored paths and dynamic collections; missing metadata must not hide notes. Exact schema and parent semantics are open. [Decision 003](design/decisions/003-knowledge-navigation-and-review.md).
- Agreed conceptual direction: interpretation and execution vary independently; visible mode and no silent AI escalation; modes do not grant permission. [Decision 004](design/decisions/004-workflow-interpretation-and-execution.md).
- Provisional: stable identity independent of path, exact reviewed versions and pausing for changed notes; up to three skippable guided questions and session tailoring. See U29/U30 in the [requirements](requirements/requirements-register.md).
- Tooling: Java and Gradle are the current experiment's setup. GitHub development/backlog direction and Obsidian vault candidacy were provisional; Jira/Confluence remained alternatives. No final vault adoption or external integration was established. [Tooling exploration](design/explorations/003-personal-project-tooling.md).
- Still open: identity/schema, source scope, offline/mobile sync, connector fidelity, derived-view freshness, retention/privacy, concurrency/rollback, API/provider/runtime contracts and learning quality. See [O01–O20](reviews/open-questions.md).

## What is pending next?

Start with the [pending product, design and engineering work](reviews/current-checkpoint.md).
The [iteration map](reviews/iteration-map.md) tracks the merged sample,
the pending personal walkthrough and the difference between resuming a
session and retaining evidence of learning.

## How to recover a specific old idea

Find its K/L/G/E ID → inspect [source crosswalk](discovery/source-capability-crosswalk.md) and supplement → follow [evidence guide](discovery/evidence/README.md) / [source index](discovery/evidence/source-index.json) to the original pinned source. Record new disposition/rationale against that ID after review. The old README's feature counts are not verification of complete runnable features; the [audit](discovery/audit-coverage.md) records limits and discrepancies.

## Keep new discussions recoverable

Update the requirement/decision/exploration/question that owns the outcome, then link it from the checkpoint and relevant implementation iteration. For a new idea, capture need/example, origin, status, related IDs, alternatives and next evaluation trigger; do not make a duplicate if an existing capability fits. If a substantive topic has no home, create a focused exploration or idea record and add a link here. Use the implementation [continuity protocol](https://github.com/saharshpoddarorg/personal-digital-platform/blob/main/docs/continuity.md) for session/iteration templates and close-out checks.
