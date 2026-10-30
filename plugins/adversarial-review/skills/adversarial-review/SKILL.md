---
name: adversarial-review
version: 0.4.0
disable-model-invocation: true
description: "Send independent adversaries to break a change or design, keep only findings proven by a run, and report them without changing the code."
---

# Adversarial review

Adversaries try to break a change or a design. A finding survives only when a run proves it. Report the findings. Do not apply fixes.

This skill never changes the user's working tree. Adversaries write repros only inside their own isolated copy. They must never edit the user's checkout, submit a review, post a comment, change a pull request, create an issue, or message anyone. Subagents may communicate with each other, but no agent may communicate with a person. Repeat that sentence verbatim in every child prompt. Keep all findings and drafts local.

`code-review` remains authoritative for standards and specification review. Use this skill as an additional pass that hunts for failures a run can prove. It must not weaken that skill's scope, evidence, or authorization rules.

## 1. Frame

The scope is what the user names. Otherwise it is the branch diff from its merge base with the base branch, through the working tree. Record the exact commit and whether uncommitted changes are included.

State the intent. Use the `in-your-own-words` skill when installed. Otherwise write one paragraph from the user's message, the commits, and any local spec or PR description already in scope. Ask the user when the intent is unclear.

## 2. Fan out

Use `arena` when installed: follow its model preference and seat rules and its Generate phase, with the changes below. Otherwise apply the same rules inline:

- Read repository-documented model configuration or `.agents/agent-models.md` when present. Use the `review lenses` role. A list requests one adversary per entry, including aliases. Run at least two adversaries.
- Validate each explicit model/profile pair against the current host. For a missing role or an `auto` or `inherit-parent` entry, omit both overrides. For a missing, `auto`, or `inherit-parent` profile, omit the reasoning override. Never construct model identifiers. If the host rejects a pair, report the fallback and retry that seat once with both overrides omitted. When `engineering-mode` is installed, match each subagent's reasoning profile to the job by its Delegation rule.
- Launch every adversary concurrently when the host allows it.

Give each adversary its own isolated copy of the scoped state: a detached temporary worktree when the user or repository workflow allows one, otherwise a temporary local clone at the recorded commit. Apply the scope's uncommitted changes to each copy. Give each adversary the scope, the intent, the communication sentence above, and this brief in place of an arena task:

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own copy. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

If the host cannot create subagents, run two separate adversary passes yourself in separate copies, and say that the adversaries were not independent.

## 3. Verify

Rerun each finding's command yourself against the scoped state. Keep a finding when the output shows the failure and the failure breaks the intent. Drop the rest. Merge findings that share a root cause.

Skip arena's cross-judge, pick, and graft phases. Adversaries find different failures, so the verdict keeps every verified finding, not one adversary's list.

Remove the temporary copies when verification ends, unless the user asks to keep a repro.

## Output

- **Intent**: the restatement, the reviewed commit, and whether uncommitted changes were included.
- **Findings**: for each verified finding, the command, its output, how it breaks the intent, and the adversaries that found it. Say "no verified findings" when none survive.
- **Dropped**: for each adversary, the count of dropped findings and why.

Do not apply fixes or publish the report.
