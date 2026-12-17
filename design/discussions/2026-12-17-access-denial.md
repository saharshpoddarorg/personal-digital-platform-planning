# 2026-12-17 · Known access denial and temporary drafts

Provisional experiment for O18 and O19 under U31–U34. See
[recovery contract](../explorations/006-session-memory.md) and
[interrupted explanations](2026-12-16-interrupted-draft.md).

If permission disappears while the learner is in another exploration, a failed
refresh can expose a previous recap via Back, a title via history, or copied
material via the draft in a different session. One CLI invocation shares one
sample directory. A denial may apply to that directory. Hiding only the current
view leaves other copies reachable. The trial ends the invocation on confirmed
denial. This sacrifices unrelated unsaved drafts too. Warn in advance.
A transient read error or missing result alone cannot establish revocation.

An alternative is to quarantine affected snapshots and unlock them after a new
permission check. Revisit with source identity, permission scope and a retention
policy for user-authored text. Automatic checking by fetching notes on every
switch would replay reads and change the snapshot contract. A separate access
check could preserve that contract. No assertion of secure erasure or continuous
authorization. Previously displayed terminal content cannot be withdrawn.

The CLI session holds navigation and one draft. Its switcher assigns numbers.
Neither is the proposed cross-workflow session coordinator. Leave objectives,
progress, recommendations, durable memory and execution modes unchanged.

The rename-only build passed 100 cases. The old retry behavior reproduced on
a temporary file with read permission removed. A second session could still
return to the first and show its draft. Next test denial separately from I/O.

## Outcome for review

The Markdown adapter distinguishes reported permission denial from ordinary
failure. On denial the CLI ends with status 1 and a path-free message. Both
native and simulated CRLF suites passed 103 cases. The temporary permission
test stopped before a queued switch could reveal the draft. The trial covers
detected denial only. O19 stays open.

Next compare two independent sources. If access to A is revoked while the
learner works on B, decide which references, history labels and explanation
text may be retained, which actions require fresh authorization, and whether
B can continue. Keep storage selection deferred until that boundary is clear.
