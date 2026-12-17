# Command and text boundaries · 2026-12-17

The user favors OS-driven separators and responsibility-specific text classes.
The [draft experiment](2026-12-16-interrupted-draft.md) currently mixes LF
authored blocks with native terminal text under CRLF. Proposed refinement:
use the host separator throughout rendering and keep Markdown interpretation
stable across machines. Explicit LF or CRLF output policies can wait for a
real export requirement. Keep normalization, wrapping and formatting separate
when justified. No general StringUtils or Environment service is needed.

Review of O13 found that a malformed fixed action becomes a search and creates
an unintended visit under O18. First test rejecting excess arguments for
recognized actions without changing quick lookup. Separate command values,
parsing and reusable spellings to keep interpretation independent of dispatch.
Do not promote these CLI types to platform engines. The review leaves behavior
unchanged. See the implementation record for reproduction and test criteria.

## Follow-up · 2026-12-17

The user requested implementation and a review of object-based text behavior.
Keep the CLI host-driven. Bind joining and normalization to a reusable separator
instance. Preserve stable LF Markdown data and let presentation choose native
output. No user-facing format setting, generic string library or engine change.

## Broader duplication review

The requested scope includes production code, test support and build tooling.
Malformed-action tests failed before the fix. After the parser and rendering
changes a clean offline build passed 100 tests. The first local test run also
had duplicate compiled files, so verification uses an isolated tracked export.
The next shared rules are one-based display and range checks for session and
note numbers, and terminal capture in both CLI test suites. Keep error handling
local because the two selections have different failure messages.

## Implemented on the review branch

O13 and O18 intersect when a malformed command accidentally becomes a search.
After a search, /back extra now leaves the list selectable. Unknown slash
topics still work. Session switching and note selection share display numbering
and bounds while preserving distinct input rules. Visiting and restoring share
draft warnings, with history added only on visits. The LineEndings record
carries a separator, allowing testable instance operations without exposing
a CLI preference. Stable Markdown data remains separate from host rendering.

The [implementation review](https://github.com/saharshpoddarorg/personal-digital-platform/blob/codex/interrupted-draft/docs/sessions/2026-12-17-command-review.md)
records the broader production, test and tooling review, alternatives, scan
limits and checks. All 100 cases passed on native and simulated CRLF runs.
No additional execution mode, persistence decision or engine contract follows.
Next walk through access expiring while a draft and snapshot are open.
