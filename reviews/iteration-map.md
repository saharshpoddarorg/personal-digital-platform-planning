# Iteration map and next decisions

Updated: 2026-12-14. This is a planning-to-implementation index, not a committed delivery schedule.

| Stage | State | Evidence / next action |
|---|---|---|
| Historical extraction / planning migration | Recorded, bounded coverage | 62 K/L/G/E groups, crosswalk and source evidence. Completeness not asserted; no need to restart the audit |
| Architecture exploration | Ongoing, mixed decision status | Requirements U01–U30, decisions 001–004, explorations 001–004 and O01–O17 |
| Iteration 001: sample search → authored recap | Search/build published; recap experiment awaiting review | [PR #3](https://github.com/saharshpoddarorg/personal-digital-platform/pull/3) merged; [implementation checklist](https://github.com/saharshpoddarorg/personal-digital-platform/blob/main/docs/iterations/iteration-001.md) covers published work. See review branch for recap changes |
| Long-break continuity framework | Merged in implementation #4 and planning #9 | START-HERE, current RESUME/checkpoint, iteration record and session protocol; no automated memory service |
| Future iterations | Unscheduled | Capture/enhancement, richer navigation, guided learning, real vault and integrations remain candidates to evaluate, not approved delivery commitments |

## 2026-12-14 · Iteration 001 review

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
3. Check IntelliJ launch when needed. Discuss JUnit separately. Draft PRs requested. Merge and integrations remain separate.

## Cross-reference for iteration 001

U03 (retrieval), U05 (learning through pair programming), U24–U28 (interpretation/execution, modes, non-AI and understandable technology); K10, L04, E06. Decision 004 supplies conceptual constraints. O12–O15 retain unresolved contracts/coverage/provider questions. Implementation overlap does not decide whether to migrate or remove old learning-assistant code.
