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
are open against their respective main branches.

1. Review both PRs and check hosted CI before any separately authorized merge.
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
