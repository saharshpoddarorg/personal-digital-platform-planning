# Session, objective and memory design

2026-12-16 · Proposed mechanics for the [endorsed direction](../discussions/2026-12-16-sessions.md).
See [Decision 004](../decisions/004-workflow-interpretation-and-execution.md) and
[identity and versions](002-note-identity-and-versioning.md). The first trial used memory only.
The [merged lifecycle trial](../discussions/2026-12-19-session-lifecycle.md)
includes explicit closure and [conditional access to named saves](../discussions/2026-12-19-session-lifecycle.md#checkpoint-availability-after-pr-31). Archive, learning evidence and a
general engine below remain proposals.

[History and closure review](../discussions/2026-12-21-architecture-review.md#post-merge-priorities)
verified outcome-only closure with recovery from an earlier named save.
Archival remains an open design question.

## How the pieces cooperate

An optional objective holds the goal, plan, target date and links to milestones.
It can group several sessions. An ad-hoc session has no objective. Start with
zero or one objective per session. Revisit many-to-many links only if needed.
A goal can show progress by reading authorized learning evidence, without storing
another copy of the answers. It can outlive every session that contributed to it.

| Memory | Owns | Reads and writes |
|---|---|---|
| Session | Focus, selected sources, stack, history, drafts, questions, pending actions and checkpoint | Read relevant preferences, source versions and permitted learning evidence. Save resumable state only under its retention policy. |
| Learning | Attempts, confidence, misconceptions and revision schedule | Use a separate consent rule for lasting evidence. Identify the attempt to avoid counting it twice on resume. In-session feedback can stay temporary. |
| Knowledge | Accepted notes, examples, relationships and versions | Read by reference. An explanation starts as a draft. Apply only the reviewed change to the reviewed version. Git publication has separate approval. |
| Preferences | Defaults for presentation, assistance, privacy and suggestions | Resolve explicit operation settings over session settings over saved defaults. Recheck current permissions and provider limits every time. A temporary override changes no saved setting. |

Example: a learner starts an interview plan, opens Strategy, answers question two,
then detours into composition and a Java example. A wrong answer can trigger
“Review composition?” with a reason and choices to open, postpone or dismiss.
Only accepting opens another frame. Returning restores question two and the draft.
Saving the attempt can update the objective's progress without saving chat text.
Saving an explanation to a note uses a distinct reviewed proposal. Starting fresh
under the same objective keeps allowed progress and preferences but starts with
an empty navigation path. Private mode can omit prior learning context.

## Recovery contract to test before selecting storage

- Support created, active, paused, resumed, completed, abandoned and archived
  states. Resume a paused session. Treat reopening or branching completed work
  as an explicit choice. Keep per-workflow waiting, approval and cancellation
  status distinct from the session lifecycle.
- A resumable checkpoint needs a schema version, session and objective references,
  revision, active and suspended frames, input drafts, stable choices, exact
  questions and outputs, source revisions, pending actions, timestamps and
  history position. Save transitions atomically and checkpoint drafts where
  permitted. A terminal cannot recover keystrokes it never received.
- Resume from the last durable checkpoint without replaying external effects.
  Use operation IDs for duplicate protection and reconcile uncertain outcomes
  before retry. Detect stale concurrent saves. Migrate older checkpoint schemas
  explicitly. Show what was recovered if a migration or backup is incomplete.
- Restore retained content only if access still permits it. Flag changed material
  and offer refresh. Block stale proposed writes pending renewed review. If a
  snapshot is unavailable or erased, explain the gap and offer a safe restart.
  Never substitute newly generated text for an original answer.
- Deleting a session can leave independently saved progress and notes intact.
  Deleting progress should invalidate derived suggestions. Review retention of
  snapshots, derived indexes and backups explicitly. Temporary sessions cannot
  promise later recovery. No automatic cross-device sync is assumed.
- Compare SQLite transactions and migrations with portable versioned files.
  Test partial writes, backups, recovery and privacy before choosing. Keep
  private runtime state outside the public repository and canonical notes.

## Responsibilities and execution

Entry adapters (CLI and Java now, possible web, mobile and external tools later)
interpret requests. A session coordinator owns focus and suspension. Reuse
single-step operations. A resumable workflow might expose start and advance,
returning a new state, output, status and available actions. Candidate types
include `Workflow<STATE, INPUT, OUTPUT>` and `WorkflowTransition<STATE, OUTPUT>`.
A common WorkflowEngine becomes useful if multiple workflows share scheduling,
checkpoint and cancellation logic. A domain composer varies a smaller operation.

Keep the three visible modes. NON_AI follows rules. BOUNDED_AI keeps application
control of steps and constrains individual model calls. AGENT_LED may propose
the next permitted operation. Internally, separate who chooses the next step
from what processing is allowed. An agent can invoke deterministic retrieval.
Keep one-operation overrides distinct from session defaults. Explain any
provider, cost and data-sharing change before sending content. Approval for a
mode cannot authorize writing or publishing notes. Only NON_AI runs today.

A separate RecommendationProvider could return action, reason, evidence source
and expiry. Rules, history, graph relationships and AI are candidates. Respect
dismissal, timing and opt-out preferences. Revalidate on acceptance. Guidance
can work in any mode. No recommendation automatically starts a workflow.

## First experiment

Compare the existing one-shot recap with an opt-in exploration. View results,
open a note, inspect another, then backtrack without repeating a search.
History should retain visits after backtracking. A new invocation starts empty.
Keep storage, objective tracking, recommendations and AI out of this first test.

[Exploration recovery](../discussions/2026-12-21-architecture-review.md#exploration-recovery) records the merged trial.
[Checkpoint capacity](../discussions/2026-12-21-architecture-review.md#checkpoint-capacity) covers the proposed changes and the open single-session save decision.
