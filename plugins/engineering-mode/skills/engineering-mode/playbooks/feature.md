# Feature

Use for new or changed behavior.

1. Read repository instructions and trace the affected subsystem yourself.
2. Name the user-visible outcome, core data shape, boundaries, and proof predicate.
3. Pick the shape. Use one direct design for a small change with a clear precedent. Otherwise sketch two shapes and keep the one with one owner per piece of state, one way to do each task, and the least for callers to know. Explore competing designs in parallel only when the design is large or contested.
4. Write the throughput checkpoint. Name blocking setup, independent workstreams, shared writes, and the smallest safe decomposition.
5. Implement in verifiable units. Give concurrent writers disjoint files or isolated worktrees.
6. Verify each unit before starting the next. Use the real user surface for behavior and focused tests for branch coverage.
7. Run repository-required validation. If a design remains contested, run an independent adversarial review.

Return what changed for the user, the chosen shape and alternatives, the throughput checkpoint, changed files, proof, and open decisions.
