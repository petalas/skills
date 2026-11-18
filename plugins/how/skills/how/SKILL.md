---
name: how
version: 0.4.0
disable-model-invocation: true
description: "Explain how code works: subsystem architecture, runtime flow, ownership, placement, and layering. Use why for historical motivation."
---

# How

Explore the codebase to answer "how does X work?" questions. This skill is read-only and keeps its findings in the current task.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

When the host can spawn subagents, start one read-only subagent that explores and explains in one pass. Subagents may communicate with each other, but no agent may communicate with a person. Repeat that sentence verbatim in every child prompt. Give the subagent the user's question and this brief:

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. You have read-only access to the codebase.

If the host cannot spawn subagents, follow the same brief yourself.

## 2. Present

Present the subagent's output. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.
