# Recap execution and what follows a note

2026-12-16 · Discussion draft. The user asked where the three modes belong and
whether an engine interface is needed. After implementation #15 the user requested
brainstorming before choosing the next behavior. No option below is selected.

[Decision 004](../decisions/004-workflow-interpretation-and-execution.md) governs interpretation
and execution. See [requirements U03, U05, U24–U30](../../requirements/requirements-register.md)
and [questions O01, O12–O15, O17](../../reviews/open-questions.md). Related ideas include
K10 search, L04 revision and E04 agent integration. See the [inventory](../../discovery/source-inventory.md)
for original evidence and maturity.

## What runs today

At [implementation #15](https://github.com/saharshpoddarorg/personal-digital-platform/pull/15),
`strategy → 2` displays the general Strategy note's authored recap and source, then exits.
The Java example is linked under Related material, outside that recap. The user can
already retrieve it separately with `ref:strategy-pattern-java.md`.
`strategy → Other → memory → 1` finds a note without a recap and prints its source.
An unknown reference permits retry. A blocked read reports a technical failure.

The CLI interprets a number against the latest displayed list. A Java caller passes
a typed SearchNotes or SelectNote directly. RecapWorkflow.prepare accepts the mode
separately. Its private RecapHandler map registers NON_AI only. NoteSearch finds
references. RecapReader resolves one. MarkdownNoteRepository implements both.
References last within this fixture convention. Replacing content under a filename
can change what a later selection reads. Stable identity and reviewed versions
remain provisional under U30.

## Where to put variation

| Trigger | Proposed design | What to verify first |
|---|---|---|
| Today, one executable mode | Keep the concrete workflow and private dispatch. A public engine duplicating prepare, supports and availableModes adds no current caller capability. | Both entry points reject unavailable modes before accessing notes. |
| User wants to follow a related example | Keep navigation separate from composing the recap. A selected related reference can reuse SelectNote. | How to expose only allowed links, preserve the original reference and return to the first note. |
| Only recap production varies | Consider RecapComposer for authored and bounded generation within the same workflow. | RecapReader currently returns a recap and source description. Full text would need an approved source contract. Distinguish generated output, citations, missing input and cost limits. |
| Multiple implementations own the whole operation | Consider RecapEngine if independent implementations can honor the same typed requests, results, failures and permissions. | Compare two real implementations before extracting. Avoid one search interface per mode. |
| A session controls its next question or action | Explore separate agent-led orchestration over permitted operations. | Clarification, cancellation, budget, source limits, and which progress survives the session. |

An AI interpreter could still choose deterministic execution. Mode selection
never authorizes a write. A generated draft needs separate review before it
can become accepted knowledge. No mode may silently escalate.

## Brainstorm with one concrete example

After the two authored lines in the Strategy note, what would help the reader most?

| Option | Example experience | Cost or risk |
|---|---|---|
| Finish immediately | Leave the terminal ready for another command. | Fast for recall and scripts. Readers can overlook the linked example. |
| Show a reference hint | Display “Java example · ref:strategy-pattern-java.md” separately, then exit. | Preserves one-shot input. Opening it takes another invocation. |
| Offer a choice | “Open Java example, choose another result, or finish?” Open a second sourced recap only after selection. | More convenient for exploration. Requires EOF, back, stop and stale-choice rules. |
| Include the example inline | Display both recaps with distinct sources in one response. | Broader reading scope, more output, and a policy for missing or circular links. |
| Offer a quick check | “Which part can the caller swap?” Allow skip or finish. | Different learning goal. Needs authored questions and feedback rules under U29/O17. |

Suggested comparison first: a reference hint versus an explicit choice. Try both
as a quick lookup and as a study session. If interaction is preferred, compare
a separate opt-in study command with changing the default CLI. Keep the first
recap usable if a linked note disappears. Decide whether an absent recap should
offer the same navigation. Do not follow arbitrary links or infer related content
from search similarity without choosing a source policy.

Record the selected behavior and reasons in the [iteration map](../../reviews/iteration-map.md)
and the affected questions. Leave the alternatives here for future review.
