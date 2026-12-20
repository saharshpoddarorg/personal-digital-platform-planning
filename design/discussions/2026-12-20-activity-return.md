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

## Shared activity engine trial

Rechecked both draft heads (#33 and #23) against unchanged main branches
6146bb5 and a160035. Clean IDE clones. The user now wants a shared engine.
Decision 004 separates interpretation from execution. Three activities now
share current-session selection, mode availability, source authorization
and the need for an immutable result. Move those transitions into study.
The CLI interprets input and displays outcomes. Keep recommendation policy,
confirmation and checkpoint files outside dispatch. Reuse existing workflow,
navigation and revision state rather than introducing an engine per mode.
Do not serialize executors or replay commands on resume. Review if another
client needs streaming, cancellation or approved external actions.
The CLI now rebinds the engine after verified recovery. Keep the
engine short-lived and persist only study state. Quick lookup has no session.
Existing CLI cases passed. Verify the typed boundary independently next.

## Engine verification

238 tests passed with Java 25 in both the clean build and simulated CRLF run.
An independent Java caller restored the original comparison and visit list,
finished the exercise and returned to its note. Access denial blocked cached
navigation and response changes. Four separate JVMs verified nested return
and rejection of BOUNDED_AI and AGENT_LED with exit 2. Only NON_AI runs.
The checkpoint format and retention policy remain unchanged. The engine
covers lookup, revision, Back, new session, switch and direct resume.
Closure confirmation, refresh, drafts and persistence remain separate.
Next review these boundaries against a draft enhancement activity. Personal
closure comparison is still pending before any archive or retention change.
