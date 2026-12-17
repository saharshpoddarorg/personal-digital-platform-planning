# Guided revision · 2026-12-17

U29, U31–U35 and O17–O20. The user requested guided revision with seamless
detours, resumption and all three modes considered. See [session design](../explorations/006-session-memory.md)
and [execution boundaries](../decisions/004-workflow-interpretation-and-execution.md).

A learner explains Strategy, compares an authored answer, inspects the Java
example, possibly starts a nested check, and returns. Keep each question,
response and reveal phase with its own frame. A global current question
would collide across detours. A session's free-form explanation draft must
survive the exercise. History titles should not contain learner responses.

Use a specific revision activity with explicit actions. Only NON_AI can
present authored material today. BOUNDED_AI could request scoped feedback
under application control. AGENT_LED could propose another permitted action.
Neither may silently take over, trigger a provider or replay a call on return.
Keep shared navigation and permission checks outside feedback generation.
Defer a shared engine until scheduling, cancellation or checkpoint mechanics
are duplicated. No provider installation, stored assessment or automatic
progress record. Exact return is in memory within this run. A cold restart
requires consent, migration and current source permissions.

Provisional feedback is an immediate side-by-side self-check. Free text has
no objective score. Missing or incomplete pairs never require generation.
Use the next question or skip voluntarily. Review adaptive depth and delayed
feedback after trying the authored fixture.

The first 131-case run covered the reader, three-question cap, skipping,
optional response and unavailable modes. A check uses the note snapshot
already read, so the authored pair and recap cannot come from different
reads. Question edits can now change snapshot equality on explicit refresh.
The next trial checks nested return, restart and source revocation.
