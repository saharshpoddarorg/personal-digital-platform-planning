# Discussion index

Start with [RESUME](../../RESUME.md) for current work. Keep a dated record here
when a discussion changes a boundary or leaves alternatives worth revisiting.
Link the outcome to its requirement, decision, exploration and iteration.
Preserve the user's intent and objections in plain language. Keep implementation
evidence in the implementation repository. Never include credentials or real session data.

| Discussion | Outcome | Revisit |
|---|---|---|
| [Architecture after CLI separation](2026-12-21-architecture-review.md) | Merged in #39 and #29. [Checkpoint and build review](2026-12-21-architecture-review.md#checkpoint-and-build-follow-up) merged in #40 and #30. [Merged follow-up and next proposals](2026-12-21-architecture-review.md#post-merge-priorities) | Session capacity, recovery and dependency direction |
| [CLI checkpoint and presentation separation](2026-12-20-activity-return.md#cli-checkpoint-and-presentation-separation) | Verified after #37 and #27, merged in #38 and #28 | Decision 004 and recovery ownership |
| [Session activities](2026-12-20-activity-return.md#study-activities-follow-up) | Session invariant fix and engine separation verified | Decision 004 and client responsibilities |
| [Hybrid architecture audit](2026-12-20-activity-return.md#hybrid-architecture-audit--2026-12-20) | [Three Gradle projects](2026-12-20-activity-return.md#three-gradle-projects--2026-12-20) merged. [Follow-up](2026-12-20-activity-return.md#post-merge-architecture-review) | O12 and Decision 004. Further separation deferred |
| [Activity return](2026-12-20-activity-return.md#refactoring-review) | Merged trial and #34 refactoring, [responsibility review for #35](2026-12-20-activity-return.md#responsibility-review--2026-12-20) | Decision 004 shared engine, O04 and O18–O19 cross-session resume, detached drafts and version-specific enhancement approval |
| [Session lifecycle](2026-12-19-session-lifecycle.md) | Merged trial | O18–O19 completion versus archive, stale drafts and outer return |
| [Checkpoint management](2026-12-18-checkpoint-management.md) | #25 integration and #18 recovery | O17–O19 retention and changed sources |
| [Guided revision](2026-12-17-guided-revision.md) | Trial | U29, nested study activities, feedback and named recovery across runs |
| [Independent sources and fresh starts](2026-12-17-source-isolation.md) | Trial | O18–O20, permissions, fresh starts and suggestion dismissal |
| [Known denial and drafts](2026-12-17-access-denial.md) | Trial | O18–O19, review retention before persistence |
| [Command and text boundaries](2026-12-17-command-review.md) | Implemented on #21 | Review shared behavior and verification |
| [Interrupted explanations](2026-12-16-interrupted-draft.md) | One draft per CLI session | Review access loss and editing before storage |
| [Explicit refresh](2026-12-16-refresh.md) | Provisional comparison of snapshots with fresh reads | Revisit before storing private snapshots |
| [Switching sessions and recording rationale](2026-12-16-switching.md) | Trial isolated in-memory sessions | Review switching before storage |
| [Sessions, objectives and memory](2026-12-16-sessions.md) | Direction accepted for incremental trials | Review the first nested return and the restart scenario before selecting persistence |

For each new record include date, origin, examples, accepted and provisional points,
alternatives with reasons, unresolved questions, next experiment, evidence and links.
When a correction arrives, date it and identify what it supersedes. On interruption,
save the next unchecked action in RESUME and update the iteration map.

[Exploration recovery](2026-12-21-architecture-review.md#exploration-recovery) records the merged trial.
[Checkpoint capacity](2026-12-21-architecture-review.md#checkpoint-capacity) covers the proposed changes and the open single-session save decision.
