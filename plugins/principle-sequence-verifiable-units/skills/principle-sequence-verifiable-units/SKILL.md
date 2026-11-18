---
name: principle-sequence-verifiable-units
version: 0.3.0
disable-model-invocation: true
description: "Apply to multi-step work such as sweeps, migrations, and runs of similar edits. Break work into small units that each end in a verifiable state, check each before the next, and order authorized delivery so the sequence proves itself."
---

# Sequence Work into Verifiable Units

Order work as small units that each end in a state you can check, and do not advance until the current one is green.

In a sweep, migration, or run of similar edits, each unit is a bracket: known-good state, one change, run the check, proceed. Run the per-unit check even when a tool does the edits.

Deliver in the order that proves the work: the failing test first, then the fix. The subtraction before the reshape. The baseline before the treatment. Each checkpoint stands on its own.

**Git authority:** This skill does not authorize Git mutations. Inspect Git as needed. Create a branch or worktree only when the user or repository workflow calls for it. Create a commit only when the user or invoking workflow explicitly authorizes committing. If `$commit-guidelines` is available, apply it; otherwise inspect the exact commit diff, preserve unrelated work, run repository checks, use the repository's commit-message convention, and never add AI attribution. Rebase, amend, squash, reset, force operations, push, pull-request changes, merge, deploy, issue changes, and review-thread actions each require separate explicit authorization.
