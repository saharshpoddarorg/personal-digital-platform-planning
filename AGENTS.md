# Planning continuity instructions

- Start with START-HERE.md, RESUME.md and reviews/current-checkpoint.md; inspect actual branch/local changes and live remote/PR state.
- This repository owns private requirements, ideas, alternatives and design rationale. The public implementation repository owns executable behavior and iteration validation; learning-assistant is historical evidence.
- Preserve requirement U, capability K/L/G/E, question O and decision IDs. Match ideas to existing records before creating new ones; record origin, status, rationale and next evaluation trigger. Inventory inclusion is not implementation approval.
- Capture meaningful discussion-only outcomes as well as code decisions. Reconcile dated status across active records; archive useful superseded rationale rather than erasing it. Keep RESUME concise and link details.
- Current explicit user instructions prevail. Do not require another historical audit, tool trial or full schema before a small runnable increment. Do not turn provisional choices into accepted decisions.
- Use branches and PRs. Commit/push and merge require applicable explicit authorization. Preserve unrelated edits and do not modify the public implementation concurrently from multiple chats.
- Before handoff, report verified work, pending questions, local-only changes, actual PR status, authorization and next action. Files are durable context, not automatically synchronized chat history.

## Interrupted work

Before coding, save meaningful discussion in design/discussions and connect it to
the owning requirements and open questions. Update RESUME with the next action,
branch and publication boundary. Record changes after decisions and verification.
On “retry”, compare live main, review branches, local edits and the implementation
checkpoint first. Resume the first unfinished action. Avoid repeating side effects.

## At every meaningful step, without a reminder

Before changing behavior, write a short dated Markdown entry in `design/discussions/`
or extend the relevant one. Describe the concrete problem and example, what
prompted the choice, alternatives considered and why each was rejected or
deferred. Label experiments and give a reason to revisit them. Include the
discussion behind a conclusion, even when the outcome is to change nothing.
After each implementation or verification step, record evidence, failures and
the first unfinished action in the linked checkpoint before starting more work.
Check the final diff against the record. Keep detailed reasoning in one place
and link to it. Respect the public/private boundary and publication permissions.
