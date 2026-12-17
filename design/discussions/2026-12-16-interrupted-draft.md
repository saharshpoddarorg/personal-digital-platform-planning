# 2026-12-16 · Interrupted explanations

After the IntelliJ merge the user asked to reconcile code and planning and
keep local names distinct from architecture proposals. Follow the
[refresh experiment](2026-12-16-refresh.md) and [O18–O19](../../reviews/open-questions.md)
under U31–U34. See [session memory](../explorations/006-session-memory.md).

A learner drafts an explanation for Strategy, opens a different session,
and comes back after the source changed. Returning shows the earlier view.
Explicit refresh can reveal a difference. The old explanation must remain
available without silently moving its baseline to the new source.

Trial one submitted line per CLI session. A one-slot trial makes overwrite
and discard visible. A global buffer would mix independent work. A view-local
buffer would disappear when Back pops a view. Avoid storing the explanation
as visit history, learning evidence or an accepted note. Use the original
note reference and displayed recap. This comparison cannot establish file
identity, an unchanged file, permission or authority to write.

RecapSession and RecapSessions concern the current sample CLI. The proposed
session lifecycle, objective, memory providers and workflow engine remain
separate design questions. No new mode or persistence decision. Review editing,
multiple drafts and access loss before choosing a storage format. Revisit
a common coordinator only when a second real workflow needs it.

## Review and platform conventions

The implementation trial passed 88 cases with both native and simulated CRLF
output. The user asked about a common Environment class. Centralize terminal
composition in the CLI and leave canonical Markdown independent of the OS.
A broad environment abstraction is deferred until a shared need crosses adapters.
This is an implementation convention, not a decision about future clients.

The follow-up added a terminal and authored-content boundary test. All 89 cases
passed in both configurations. Actual Windows execution remains unverified.

The user corrected the initial CLI-only name. Supersede the initial location
with shared text.LineEndings for the two separator values. Keep the decision
about which one applies with the consuming formatter or Markdown reader.
This avoids coupling storage to the CLI and preserves the existing LF block.

2026-12-17 · After the rename, all 89 cases passed in the clean Gradle build and again with simulated CRLF on the test JVM. No skips.
