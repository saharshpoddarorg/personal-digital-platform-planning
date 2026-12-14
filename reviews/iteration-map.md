# Iteration map and next decisions

Updated: 2026-12-14. This is a planning-to-implementation index, not a committed delivery schedule.

| Stage | State | Evidence / next action |
|---|---|---|
| Historical extraction / planning migration | Recorded, bounded coverage | 62 K/L/G/E groups, crosswalk and source evidence. Completeness not asserted; no need to restart the audit |
| Architecture exploration | Ongoing, mixed decision status | Requirements U01–U30, decisions 001–004, explorations 001–004 and O01–O17 |
| Iteration 001: sample search → authored recap | Search/build published; full flow incomplete, continuation paused | [PR #3](https://github.com/saharshpoddarorg/personal-digital-platform/pull/3) merged; [implementation checklist](https://github.com/saharshpoddarorg/personal-digital-platform/blob/codex/restart-framework/docs/iterations/iteration-001.md) is included in the companion implementation PR; use its review branch until merged |
| Long-break continuity framework | Documentation prepared at user request | START-HERE, current RESUME/checkpoint, iteration record and session protocol; no automated memory service |
| Future iterations | Unscheduled | Capture/enhancement, richer navigation, guided learning, real vault and integrations remain candidates to evaluate, not approved delivery commitments |

## Order to propose after this recovery

1. Re-orient and demonstrate the implemented search. Explain Application startup separation.
2. Verify current IntelliJ source-root/Application launch and effective Gradle JVM/Wrapper if still unresolved.
3. Ask whether to resume the paused selection/Other-input step; use concrete examples to settle only the needed reference contract.
4. Add authored recap/source and missing-content behavior in an authorized increment. Show selected-note scope limitations rather than deciding broad source policy abstractly.
5. Discuss JUnit and appropriate acceptance tests separately; then review the complete iteration and its remaining limitations.

These are recommendations with dependencies, not new authorization or estimates.
Link each actual iteration to requirements/capabilities, decisions, acceptance evidence and PRs.
Do not label iteration 001 complete because the search-only PR merged.

## Cross-reference for iteration 001

U03 (retrieval), U05 (learning through pair programming), U24–U28 (interpretation/execution, modes, non-AI and understandable technology); K10, L04, E06. Decision 004 supplies conceptual constraints. O12–O15 retain unresolved contracts/coverage/provider questions. Implementation overlap does not decide whether to migrate or remove old learning-assistant code.
