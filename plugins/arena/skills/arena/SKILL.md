---
name: arena
version: 0.4.0
disable-model-invocation: true
description: "Generate several independent candidates for the same non-trivial artifact, judge them against a concrete rubric, and synthesize one verified result."
---

# Arena

Arena never grants authority beyond the caller's task. Candidate agents may make only the local changes the user already authorized. They must never publish, push, comment, review, message, or mutate an external system. Subagents may communicate with each other, but no agent may communicate with a person. Repeat that sentence verbatim in every child prompt.

Model and reasoning preferences are optional. Read repository-documented model configuration or `.agents/agent-models.md` when present. Use the caller's confirmed candidate choices when supplied; otherwise use `design candidates`. Select one entry from `independent judge` for the cross-judge. A candidate list requests one seat per entry, including aliases. The judge list is a pool, not a panel.

Read its optional `reasoning profile` line and validate each explicit model/profile pair against the current host. For a missing role or an `auto` or `inherit-parent` model entry, omit both overrides. For a missing, `auto`, or `inherit-parent` profile, omit the reasoning override. Never require the file, construct model identifiers from effort labels, or use unconfirmed choices. If a configured choice is unavailable or the host rejects a model/profile pair, report the fallback and retry that seat once with both overrides omitted. If the retry fails, drop that seat and say so. If dropped seats leave fewer than two candidates, or one when only one was requested, add candidates until that count is met. Run each added candidate on a remaining candidate's model, or with both overrides omitted when none remain, and say so. If the host cannot run any seat, use the local fallback below. When `engineering-mode` is installed, match each subagent's reasoning profile to the job by its Delegation rule; otherwise use the configured profile.

If the host cannot run parallel subagents, produce the candidate attempts sequentially in isolated local paths. If isolation is also unavailable, keep candidates as clearly separated drafts and do not let one candidate see another before it is complete.

## 1. Frame

State:

- the exact artifact each candidate must produce;
- the shared grounding and scope;
- three to six concrete, gradeable criteria;
- the number of candidates;
- the selection rule: first passing result, rank all, or best overall.

Use host-available general workers without fixed model names. Diversity can come from different available models, reasoning settings, or explicitly different solution directions. The prompt and rubric remain identical unless different directions are the declared experiment.

Give every candidate an isolated task-specific temporary directory or artifact path by default. Use a worktree only when the user or repository workflow calls for one. Never allow concurrent writers to share mutable output.

## 2. Generate

Launch all candidates concurrently when possible. Every brief must stand alone and include the task, grounding, output path, verification requirement, and this skill's communication prohibition.

Each candidate returns the artifact and a short rationale naming alternatives considered and rejected. If one drops out, continue when enough candidates remain to compare and record the gap.

## 3. Cross-judge

After every candidate has finished writing, spawn one independent read-only judge to score all candidates against the rubric and recommend a base with rationale. The judge never comes from the parent's model family. Try only the `independent judge` entries the host confirms belong to another family, in pool order. An `auto` or `inherit-parent` entry is the parent model, so it never judges. If the host rejects an entry, try the next one. If no configured entry from another family runs, try any other-family model the host confirms is available. If none runs, skip the judge, pick the base alone in the next phase, and say so. If you cannot tell the parent's model family, try the pool's explicit entries in order and say that the family check did not run. Let the judge work while the parent reads candidates in the next phase. Do not let the judge edit candidates.

## 4. Pick

Read every candidate end to end. Score criterion by criterion, and compare with the cross-judge when phase 3 ran one. Prefer the base a future maintainer can extend without violating its invariants. When the judge and lead disagree, resolve the disagreement from evidence rather than averaging scores.

When the remaining difference is a subjective preference owned by the user, such as visual taste, product voice, workflow feel, or an unrecorded scope tradeoff, check the caller's authority. Under an explicit full-autonomy grant that covers a reversible default, apply the default, explain it fully, and say in plain words what the user could tell you to do instead. The user answers in their own words. Never offer a shorthand token to type back. Otherwise present the viable options and evidence in the current task and ask the user to choose. User-named gates and irreversible choices still require the user. Do not let agent votes, model diversity, or the cross-judge settle a preference that only the user can own.

## 5. Graft

Inspect each losing candidate for one or two ideas worth adapting. Integrate those ideas by hand so the result retains one mental model.

If candidates converge, record the agreement and keep the simplest coherent shape. If they diverge because the brief was underspecified, refine the rubric and rerun instead of blending incompatible designs.

## 6. Verify

Run the checks appropriate to the synthesized artifact. A candidate report is not proof; inspect the actual output. When verification fails, decide whether the frame was wrong or a useful candidate idea was missed, then revisit that phase.

Return one synthesized local artifact and a compact synthesis note naming the base and why, the cross-judge's verdict or that phase 3 skipped the judge, each graft with its source candidate, what was rejected and why, any convergence or dropouts, and the verification result. Do not publish either one.
