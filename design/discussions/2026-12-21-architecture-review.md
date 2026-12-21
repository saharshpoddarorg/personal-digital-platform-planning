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
are open against main from `docs/architecture-after-40`.
Review the latest hosted checks and diffs before any separately authorized merge.
