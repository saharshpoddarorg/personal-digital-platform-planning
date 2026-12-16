# Iteration map and next decisions

Updated: 2026-12-16. This is a planning-to-implementation index, not a committed delivery schedule.

| Stage | State | Evidence / next action |
|---|---|---|
| Historical extraction / planning migration | Recorded, bounded coverage | 62 K/L/G/E groups, crosswalk and source evidence. Completeness not asserted; no need to restart the audit |
| Architecture exploration | Ongoing, mixed decision status | Requirements U01–U30, decisions 001–004, explorations 001–004 and O01–O17 |
| Iteration 001: sample search → authored recap | Search/build published; recap merged in #5 | [PR #3](https://github.com/saharshpoddarorg/personal-digital-platform/pull/3) merged; [implementation checklist](https://github.com/saharshpoddarorg/personal-digital-platform/blob/main/docs/iterations/iteration-001.md) covers published work. |
| Long-break continuity framework | Merged in implementation #4 and planning #9 | START-HERE, current RESUME/checkpoint, iteration record and session protocol; no automated memory service |
| Future iterations | Unscheduled | Capture/enhancement, richer navigation, guided learning, real vault and integrations remain candidates to evaluate, not approved delivery commitments |

## 2026-12-16 · Integrated changes and next review

[Implementation #13](https://github.com/saharshpoddarorg/personal-digital-platform/pull/13)
merged through 8bc6514. Read the [combined guide](https://github.com/saharshpoddarorg/personal-digital-platform/blob/main/RESUME.md#review-guide).
The following supersedes December 14 naming and JUnit instructions.

- Application.createSampleWorkflow() serves Java and CLI callers. SearchNotes and SelectNote
  replace Query and Selection. NoteSearch and RecapReader share MarkdownNoteRepository.
  RecapWorkflow registers only NON_AI. Unsupported modes cannot silently fall back.
- RecapCommandSyntax preserves exact reference whitespace. RecapInput handles retries.
  RecapResultFormatter and RecapCliMessages separate results from diagnostics.
- Gradle remains the build tool. JUnit Jupiter and Mockito are test-only. Annotations
  are compile-only. Java stays at 25. Dependency updates require explicit application.
- Eight merged cases passed. The implementation follow-up adds nine for conversations,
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
3. Check IntelliJ launch when needed. Discuss JUnit separately. PRs #5 and #10 merged. Integrations remain deferred.

## Cross-reference for iteration 001

U03 (retrieval), U05 (learning through pair programming), U24–U28 (interpretation/execution, modes, non-AI and understandable technology); K10, L04, E06. Decision 004 supplies conceptual constraints. O12–O15 retain unresolved contracts/coverage/provider questions. Implementation overlap does not decide whether to migrate or remove old learning-assistant code.
