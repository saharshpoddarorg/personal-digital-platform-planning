# Architecture after #38 and #28

Both PRs merged at 40552c2 and e2f21a1. The local implementation review
and source inventory are under docs/architecture/2026-12-21-*.md on
docs/architecture-review-2026-12-21. The following proposals remain open.

1. **O18 and O19.** A restored 1,024-slot collection can grow by starting
   a session or closing the active one. The next pause fails even with
   a different name. Existing saves survive. Decide whether checkpoint-enabled
   runs should refuse these operations before mutation, preserving the active
   work and ability to pause. Prefer a capacity supplied by the adapter and
   a typed workflow refusal. Keep memory-only runs independent. Automatic
   pruning would silently change history and retention. Raising the limit
   would only postpone the failure. Test all three paths after restoration.
2. **O17–O19.** Report actual configured save and export destinations or
   omit unknown labels. Validate direct recovery inputs and keep source
   checks scoped to a single restore. The normal CLI already guards recovery.
3. **O12.** Retain notes, study and app. Review public Java compatibility
   before moving RefreshResult beside RevisionResult to break the package
   cycle. Add automated build and dependency checks. Defer a shared contracts
   module and additional adapter splits until another client needs them.

The Java build passed 280 tests. The boundary probes are separate from
that suite. No implementation or publication of follow-up work was approved.

## Later authorization and local work

The user requested a persistent stack of architecture work across
iterations. Track prerequisites before parents, revisit each proposal
against current code and close it only with evidence. Implementation
docs/architecture/work-stack.md tracks the order. Capacity and destination
reporting passed 286 tests, installed launcher checks and a Java client.
Proceed through recovery contracts, package direction and continuous checks
in separate iterations. Publication remains separate.

## Work stack

Process prerequisites first, review the remaining items after each change
and move verified items into history. Align this record with implementation
docs/architecture/work-stack.md. Publication authorized separately for both PRs.

[Implementation #39](https://github.com/saharshpoddarorg/personal-digital-platform/pull/39)
and [planning #29](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/29)
merged at 04f8be8 and 8139fb6. See [current priorities](#build-ownership-and-next-work).

1. Completed both PR reviews, merges and hosted CI verification.
2. Proposed O19 follow-up — distinguish oversized history, fields and payloads
   from storage failures. Preserve the last good save and private content.
3. O18–O19 personal walkthrough and optional archive decision remain pending.
   Further adapter separation and indexing need a consumer or measurements.

**Verified locally** — all five implementation steps and earlier writer,
parser and visibility items passed. The original Gradle review's fourth
item is covered by continuous verification. Recovery validates inputs and
reads fresh sources for each operation. The RefreshResult move breaks
the only package cycle and requires Java clients to update imports.
The original decision on annotation-only null contracts stands.
Clean build passed 293 tests, isolated study build, package checks and
installed sample. Two deliberate dependency violations failed as expected.
The earlier review was a baseline. The publication review repeated all 293 tests and both launcher probes.
[Linux verification](https://github.com/saharshpoddarorg/personal-digital-platform/actions/runs/50734897196) passed on implementation 4f36e87 after a Maven Central 429 on
the initial attempt. No dependency changes were needed. Windows and
IntelliJ remain unverified.

## Merge receipt

Implementation #39 and planning #29 merged at 04f8be8 and 8139fb6.
Both trees match the reviewed heads. All 293 tests passed and the final
implementation Linux check passed. Reassess the work stack including
build and third-party ownership before any further implementation.

## Build ownership and next work

The user asked whether to reproduce a corporate infrastructure module
with third_party, bld and bin or keep dependencies in a separate repository.
The company setup is a comparison, not a requirement. The implementation
review in docs/architecture/after-39.md records the actual classpaths,
alternatives and boundary probes. Linux CI passed on main 04f8be8.

1. **O19 proposed** — address misleading pause failures first. An objective
   over 65,535 modified UTF-8 bytes, 1,025 visits even after Back and a
   total payload over 1 MiB all rejected a second valid name. Preserve
   existing work. No automatic pruning or silent changes to retention.
2. **O12 proposed** — use the checked-in JDK provider for architecture
   checks. With a command-line override the compiler used 25 but jdeps
   requested 24. The ordinary check passed.
3. **O12 proposed** — keep wrapper, version registry, Gradle rules and CI
   with the application. JUnit and Mockito are test dependencies and
   annotations compile-only. Only the three project JARs ship. Trial
   verification metadata and locks separately. Distinguish artifact
   identity, resolved versions and download availability. Revisit shared
   build logic or published conventions for independent consumers, and
   a managed proxy for recurring outages or restricted networks. Avoid
   another runtime module, binary Git mirror or parallel Maven build.
4. **O18–O19 deferred** — personal walkthrough and archive decision.

These proposals were subsequently authorized for local implementation
of the five engineering items. Publication remains separate.

## Checkpoint and build follow-up

The user confirmed SDKMAN supplies the local JDK and requested all five
steps in sequence. The implementation record is
docs/sessions/2026-12-21-checkpoints-and-build.md. The active stack is
docs/architecture/work-stack.md.

- O19 now has typed pause failures. No retention policy changed. Long
  history persists after Back. Explicit archive and earlier capacity
  warnings are still open.
- O12 keeps three modules and repository-owned Gradle policy. The existing
  SDKMAN installations remain local. The compiler and jdeps use the same
  provider. CI supplies its own JDK.
- SHA-256 metadata matched 33 downloaded files. Strict locks cover twelve
  classpaths. Wrapper integrity and offline availability were checked.
  Missing state, conflicting versions and checksum mismatches failed in
  disposable copies. No separate dependency repository is needed today.
- Both clean and offline builds passed 298 tests. Hosted CI for this work,
  Windows and IDE verification were pending at the local checkpoint.
  Publication was subsequently authorized. Review and merge followed
  with separate authorization. The lifecycle walkthrough
  remains independent.

## Published review branches (historical)

[Implementation #40](https://github.com/saharshpoddarorg/personal-digital-platform/pull/40)
and [planning #30](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/30)
opened against main from `docs/post-merge-architecture-39`. The committed
implementation archive also passed 298 tests. Both PRs were subsequently
reviewed and merged as recorded below.

[Hosted Linux verification](https://github.com/saharshpoddarorg/personal-digital-platform/actions/runs/50755179191) passed on
implementation 0336ac0, including wrapper checks, standalone study,
the full build, offline rebuild and installed launcher. This handoff
update changes documentation only. Windows and IntelliJ remain unverified.

## Review outcome

Implementation #40 merged at 0259c01 and planning #30 at bc4b1c2.
The reviewed trees matched both main branches. The final Linux check and
all 298 local tests passed. The review follows below.

## After the merge

[Main CI](https://github.com/saharshpoddarorg/personal-digital-platform/actions/runs/50756710441)
passed. The dependency review of 170 production and 25 test files found
no reverse module edges. Keep three projects for this trial (O12).
Decision 004 remains unchanged. The following are proposals, in order.

1. O19. A note opened then popped still contributes a title to history.
   Changing it after the pause lookup allowed publication but broke immediate
   restore. Recheck titles at the final boundary, including inactive sessions.
   Prove that a changed body alone remains acceptable for history, while
   full retained views still require exact matches. Seek approval for this first.
2. O18 and O19. After restoring 1,024 visits, one more search followed
   by Back blocked pause of an unrelated sibling. Consider refusing new
   visits before mutation for checkpoint-enabled runs. Preserve Back, editing,
   switching and memory-only use. A notice alone leaves recovery blocked.
3. O19. Twenty popped searches caused twenty searches on each of pause and
   restore. Decide whether historical search execution is required for access
   validation before optimizing. Preserve current-view checks.
4. O12. Separate preparation of new dependency metadata from the full build
   so independent digest review can precede execution of changed libraries.
5. O18 and O19. Personal closure and archive evaluation remains outstanding.
   Keep stable slots and avoid implicit pruning.

The original review preceded implementation approval. See the subsequent
walkthrough and verification below.

Local handoff verification passed across both repositories. Checked 314
relative links in 13 Markdown files and reviewed whitespace changes.

## Dependency ownership

O12, proposed 2026-12-21. The user wants a clear home for third-party
dependencies and idempotent upgrades, drawing on a corporate infrastructure
module. Keep shared build policy, version selection and verification central.
Declare each dependency where it is consumed. Keep SDKMAN local and the
wrapper in Git. Defer a runtime infrastructure module until a concrete
adapter needs independent reuse, and a shared build repository until
independent builds need the same policy. Decision 004 is unchanged.

Refine item 4. Separate latest-release discovery, preparation of a fixed
target and verification after checksum review. The current script can skip
lock generation on retry after a pin write. Check actual outputs on retry.
Test interrupted and repeated preparations for identical results. This is
a proposal based on code inspection. No updates were executed.

## Local implementation and walkthrough

The user subsequently authorized all five steps. Steps 1–4 are implemented
locally and step 5 was evaluated with fictional data. Decision 004 stands.

- O19. Recheck historical titles while allowing body edits. Keep full checks
  for retained views. Historical searches need a valid topic and source
  permission. Inability to read unrelated search results no longer blocks
  history alone. The twenty-query probe dropped to zero repeated searches.
- O18. Refuse extra visits before mutating a checkpoint-enabled session.
  Back retains history. Sibling work remains saveable at the visit limit.
- O12. Keep centralized Gradle infrastructure and scope dependencies to
  consumers. Select individual targets or all, opt into major changes,
  prepare fixed pins on retry and verify separately after checksum review.
  No new module, shared repository or installed dependency. Simulated
  upgrades passed in isolated builds.
- O18 and O19. Confirmed both closure outcomes with the installed sample.
  A later pause kept the slot outcome only. The earlier save restored the
  draft and response intact. Defer archives pending personal evaluation
  of whether an explicit pre-closure save is sufficient.

Two clean offline runs passed all 304 tests. Architecture, launcher and
maintenance checks passed locally. Hosted CI for this work, a real upgrade,
Windows and IntelliJ remain unverified. The user authorized paired PRs.
A fresh implementation archive at 14a5256 passed all 304 tests three
times, including the separate verification command. Both repositories
require review and separate authorization before merging.

## Paired review

[Implementation #41](https://github.com/saharshpoddarorg/personal-digital-platform/pull/41)
and [planning #31](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/31)
opened from `docs/architecture-after-40` and were subsequently approved for merge by the user.

## Merged review

Implementation #41 merged at 71742ca and planning #31 at c98e9dc.
Both main trees matched the reviewed heads. No remaining open PRs.
Two clean local runs passed 304 tests each. The installed launcher,
maintenance fixtures, 428 documentation links and implementation CI
passed. Planning had no hosted checks. Reassess the work stack on main.

## Post-merge priorities

[Implementation main CI](https://github.com/saharshpoddarorg/personal-digital-platform/actions/runs/50761844600)
passed at 71742ca. The public review and 196-file inventory accompany the implementation
handoff. No runtime changes were made. Decision 004 remains in force.

1. O18 and O19. A malformed note ended exploration before a queued pause,
   even when searching for a different good note. Propose retry for ordinary
   lookup failures in exploration. Retain the [known-denial rule](2026-12-17-access-denial.md)
   and fatal quick lookup and input failures. This would change documented behavior.
2. O19. A changed recap after refresh blocked a sibling pause with the
   same advice as a duplicate name. Explain stale slots separately from
   invalid names, collisions and storage faults. Preserve verification.
3. O18. Check permanent visit fields before accepting them. A 65,536-byte
   topic stayed in history after Back and blocked a sibling save.
4. O19. A legal count of 1,024 popped 512-byte queries exceeded the shared
   payload budget. Explain which slot consumes space. Evaluate an explicit
   selected-session save only after settling numbering and retention.
5. O12. Address the hosted action warnings separately from Gradle upgrades.
6. O12. Enforce the CLI/storage boundary after moving diagnostic details
   behind the checkpoint service. The three current projects remain sufficient.

Personal archive evaluation remains open. Closed slots keep outcomes, and
pre-closure saves keep their content. No implicit trimming, automatic archive
or new infrastructure repository. Next decision is approval for items 1–2.

Validated 533 relative links across 15 changed Markdown files. The logout checkpoint supersedes this local snapshot.

## Long-break handoff

G01–G08 and G11. The user wants a short logout request that closes the
active task and preserves pending capabilities, design alternatives,
maintenance, refactoring and review decisions across long breaks. Use
**PDP logout** for the routine and **Resume** to reconstruct the live state.
A project skill and AGENTS fallback avoid relying on a machine-specific
installation. Current publication permission covers these two documentation
PRs. Future publication and any merge require their own authorization.

The [checkpoint](../../reviews/current-checkpoint.md) connects the product
questions to examples. Verified all 35 requirements, 20 open questions
and 62 capability IDs against their owning tables. No automatic promotion
of candidate ideas. Personal closure evaluation and the next implementation
decision remain outstanding. Earlier detailed handoffs are pinned in Git.

[Implementation #42](https://github.com/saharshpoddarorg/personal-digital-platform/pull/42)
and [planning #32](https://github.com/saharshpoddarorg/personal-digital-platform-planning/pull/32) opened from
`docs/architecture-after-41` against main on 2026-12-21.
Both subsequently merged with approval on December 22 at dddbd70 and 4bbf8bd.

## Exploration recovery

On December 22 the user approved steps 1 and 2 locally. For U31–U34 and
O18–O19, consider a draft followed by a search across malformed notes.
Keep the prior choices and draft and let the user retry. Silently skipping
a broken note would suggest the search was complete. Single lookup still
fails, as do broken input and confirmed access denial. Decision 004 stands.

An inactive session can block a pause. Identify its number during rebuild
and the final source check, without printing paths or draft text. Distinguish
a changed source from a read failure. Suggest a new name only for name
problems. Never trim history or overwrite another writer's save. Restore
and the checkpoint format remain unchanged.

The paired review branches carry steps 1 and 2 on `fix/exploration-recovery`.
Ordinary lookup errors now leave exploration and drafts available for retry.
Confirmed denial still ends the run. Pause identifies affected sessions
when sources change or cannot be read and distinguishes name and storage errors.
Two clean local builds passed all 314 tests. The checkpoint format is unchanged.

The user authorized paired PRs. Verify both heads and checks before
requesting merge approval. The next proposed
increment (3) checks encoded history fields before navigation changes state.
Personal review of iteration 002 remains open. Compare a prior named save
with outcome-only closure before choosing archive behavior. Windows,
IntelliJ import and live dependency upgrades remain unverified.

## Checkpoint capacity

Implementation #43 and planning #33 merged at 46cf1ee and 7ae6b9e.
The paired `fix/checkpoint-capacity` branches address steps 3 and 4.
For O18, Back cannot repair an oversized permanent topic. Check requests
and titles before navigation. Keep unrestricted memory sessions. Eight
regression cases failed before the fix and all 322 tests then passed.

For O19, 1,024 visits can exhaust the shared budget with an empty path.
Measure actual bytes before recommending edits. A separate named save of
one chosen slot could rescue a sibling while leaving the live set intact.
It cannot rescue an oversized slot. Renumbering it to 1 loses context and
placeholder slots could imply false outcomes. Defer the command pending
agreement on numbering, retention and explicit confirmation of omissions.
Keep all-session pause atomic. No automatic split, pruning or wire change.

The installed launcher reproduced the 1,024-search example with 1,061,888
history bytes in slot 1 and no editable text there. No save appeared and
the next command succeeded. A shorter path in another example allowed a
retry without losing any visits. The meter counts the whole payload even
after overflow, trading additional work for precise diagnostics. All four
layouts passed boundary checks. Two clean runs passed all 327 tests.
The publication review repeated both clean builds and checked the
visit changes independently with 322 passing tests. Paired PRs were
authorized. Merge and the next increment require separate approval.
