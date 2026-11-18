---
name: architect
version: 0.4.0
disable-model-invocation: true
description: "Design non-trivial code from types, signatures, and module boundaries before implementation, then implement against the chosen sketch when the request authorizes it."
---

# Architect

Before writing code, trace every system the change touches, then sketch two different shapes for it (types, signatures, module boundaries) and pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. Redesign instead of patching if workarounds repeat.

For a large or contested design, run the `arena` skill instead of sketching alone when it is installed. Without it, write two independent sketches yourself before comparing them, and do not let the second copy the first.

Implement only when the request asks for implementation. Commit only when the user or invoking workflow explicitly authorizes it, and then follow `commit-guidelines` when installed; otherwise inspect the exact diff, preserve unrelated work, and use the repository's commit format. Never push, open a pull request, or message anyone. Keep drafts local.
