# Activity return · 2026-12-20

Verified implementation #27 through #32 on 9a411e4 and planning #20–22
on a160035. Both IDE main checkouts match. No pending PRs. Preserve the
study package introduced during review, CLI labels and absolute home guard.
The personal comparison of completion and abandonment is still pending.
No change to closure, archives, learning evidence or retention.

U31–34, O18–19 experiment. A learner in session 2 wants the nearest open
exercise in session 1. Two separate commands can strand them in session 1
if there is no exercise. Resolve the exercise before activating that session.
Keep /switch for exact focus and /resume N for explicit detour unwinding.
Keep session selection in ExplorationSessions and navigation in study.
No second engine or replay of commands.

When a detached draft has changed, strict recovery continues to refuse it.
Offer an explicit outer branch without importing the draft. Do not silently
drop it or reveal its text. Verify every retained view. Leave the original
file intact. NON_AI only. Bounded AI would need pinned authorized results.
Agent-led recovery additionally needs pending action reconciliation.

A concurrent main update 6146bb5 removed runtime null checks. Reproduced
four failures after integration. Gradle does not enforce @NotNull at runtime.
Guard session closure before mutation, draft origin, selection, result and
request before mode dispatch. Keep the other constructor and comparison edits.

Both final Java 25 builds passed 234 tests, native and simulated CRLF.
Before the concurrent commit, seven isolated JVMs exercised the two closure
paths, direct return, stale draft omission, original save recovery and status
2 for both unavailable modes. New tests cover the command transitions.
No schema change. No archive added. Next compare whether a prior pause meets
the learner's needs and review a stale draft alongside an unchanged parent.
