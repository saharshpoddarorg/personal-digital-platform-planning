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
