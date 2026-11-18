---
name: principle-foundational-thinking
version: 0.2.0
disable-model-invocation: true
description: "Apply before writing logic: choosing core types and data structures, sequencing scaffold-vs-feature work, asking what concurrent actors share. Get the data structures right so downstream code becomes obvious."
---

# Foundational Thinking

Get the data shape right before writing logic. Define core types early, trace every access pattern, and choose structures that match the dominant paths. DRY the structure, not every line.

Before sharing state between actors, ask what happens if another actor modifies it concurrently. If the answer is not "nothing", isolate.

Scaffold first. Whatever helps every later phase (CI, tests, shared types) goes first, after removing dead code. Keep increments small and single-purpose. Create commits only when the user or invoking workflow explicitly authorizes them. If `$commit-guidelines` is available, apply it; otherwise inspect each exact commit diff, preserve unrelated work, run repository checks, use the repository's commit-message convention, and never add AI attribution.
