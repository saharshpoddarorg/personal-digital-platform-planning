# Planning continuity instructions

## Before every increment, including ongoing chats

Reconcile both repositories before coding, even when the prompt only says
proceed. Fetch both default branches, inspect local clones, stashes, active
branches, merged and open PRs and compare code and tests with both handoffs.
For stacked PRs check the base and actual contents on main. A merged child
can still be absent there. Preserve concurrent edits. Record unresolved
access gaps and recover missing records on a review branch.
Update affected architecture discussions, decisions and alternatives,
iteration map, open questions, current work and RESUME links before moving
on. Distinguish proposals, experiments, merged behavior and unfinished work.
Capture verification and the next action after each meaningful step.

## Resume without prior chat

Treat “Resume”, “retry”, “continue” or a project link alone as a request to
restore this project. Use the repositories as the durable source of truth.
Work as an architecture partner and pair-programming mentor. Explain one
small example, implement the next authorized step, verify it and checkpoint.
Keep deferred reviews visible. A resume request grants no new permissions.

1. Inspect local work, untracked files, stashes, upstream and recent commits.
   Verify both live default branches and open PRs, including drafts. Compare
   the last checkpoint with merged PRs. Read relevant in-progress records from
   the PR head even when the editor is on main. Check for pushed branches
   awaiting a PR after an interruption. Do not treat every old branch as active.
   If offline, state what is unverified. Preserve concurrent work.
2. Read AGENTS.md, START-HERE.md and RESUME.md in both repositories. In
   [implementation](https://github.com/saharshpoddarorg/personal-digital-platform)
   also read README.md, docs/work/current.md, docs/continuity.md and the linked
   active iteration and session. In [planning](https://github.com/saharshpoddarorg/personal-digital-platform-planning)
   read reviews/current-checkpoint.md, design/discussions/README.md, the relevant
   discussions, design/explorations/006-session-memory.md, reviews/iteration-map.md
   and reviews/open-questions.md. Verify access before drawing conclusions.
3. Give a short recap of what works, what changed, unfinished work, decisions,
   alternatives and the recommended next action. Distinguish main, review
   branches and local work. Confirm side effects before retrying. If no action
   is authorized, identify the decision needed. Never require a chat transcript.
4. Update the owning records at each meaningful step. Before stopping, check
   that someone with only these repositories can locate the current example,
   rationale, verification, unresolved decisions and first unfinished action.
   Include links to any work still on a branch and disclose local-only changes.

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

## PDP logout

When the user says **PDP logout**, follow [the project skill](https://github.com/saharshpoddarorg/personal-digital-platform/blob/69eb48f63d4836840ccfcefe60f9ec136eeb48e4/.agents/skills/pdp-logout/SKILL.md).
If skill discovery or the link is unavailable, use the implementation
continuity protocol and both repositories' instructions. Finish authorized
work or record the interruption, reconcile live Git and active branches,
resolve handoff conflicts, and check both the engineering stack and the
planning checkpoint across product, redesign, capabilities and open decisions.
Keep private material in planning. Verify both restart paths, state what is
local or published and give the prompt **Resume**. This shorthand alone
grants no commit, push or merge permission and does not sign out of accounts.
