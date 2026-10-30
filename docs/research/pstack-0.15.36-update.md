# Pstack 0.15.36 port decisions

Reviewed on 2026-10-30 against immutable upstream commit
[`4dd1d05818d19792e7cd6e818f1667f95f7e1dbe`](https://github.com/cursor/plugins/tree/4dd1d05818d19792e7cd6e818f1667f95f7e1dbe/pstack).
The previous baseline was pstack 0.15.25 at `101b274dd991f694e1f7024be2157e5f3adf07de`. The range holds 38 pstack commits and 462 changed paths, 376 of them in the statechart test corpus.

## Port policy

The port policy is the same as in [0.15.25](pstack-0.15.25-update.md): apply portable additions and removals, stay harness-neutral and agent-neutral, name sibling skills with an installed check and a complete inline fallback, and keep the solo-agent communication and Git-authority boundaries.

## New plugins

| Plugin                               | Upstream source                              | Disposition | Local adaptation                                                                                                                                                     |
| ------------------------------------ | -------------------------------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `create-formal-verification-skill`   | `skills/create-formal-verification-skill/`   | Adapt       | Host-neutral project skill root. `statechart` is optional, with a raw-trace fallback. New Authority section: no product edits, commits only with explicit authority. |
| `maintain-formal-verification-skill` | `skills/maintain-formal-verification-skill/` | Adapt       | Sibling skills named without slash commands. Verification updates stay separate and commit only with explicit authority.                                             |
| `ketchup-video`                      | `skills/ketchup-video/`                      | Adapt       | `ketchup` is read by relative path with an inline fallback. Renders in a temporary directory, embeds when the host can render video, and never posts.                |
| `statechart`                         | `skills/statechart/`                         | Adapt       | Hands charts only to the user. Documents the `TLA2TOOLS` path when mise is absent. Scripts copied; `backends/mermaid.ts` escapes its non-ASCII placeholders.         |

## Changed versions

- `adversarial-review`: 0.3.1 to 0.4.0
- `arena`: 0.3.0 to 0.4.0
- `engineering-mode`: 0.6.1 to 0.7.0
- `ketchup`: 0.1.0 to 0.2.0
- `principle-explain-the-number`: 0.1.0 to 0.2.0
- `reflect`: 0.4.0 to 0.5.0
- `sharpen`: 0.1.0 to 0.2.0
- `typescript-best-practices`: 0.4.0 to 0.5.0

`configure-agent-models`, `swarm`, and `worktree-cleanup` receive refreshed source hashes and notices without a behavior-version bump.

## Decisions for every changed path

| Upstream path                                                                                 | Decision        | Local outcome                                                                                                                                                                             |
| --------------------------------------------------------------------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `.cursor-plugin/plugin.json`                                                                  | Adapt           | Advance provenance to 0.15.36; keep independent local plugin packages.                                                                                                                    |
| `plugin.json`                                                                                 | Exclude         | Existing exclusion.                                                                                                                                                                       |
| `README.md`                                                                                   | Adapt           | New skills reach the generated catalog. Host install lines stay out.                                                                                                                      |
| `docs/harness/claude-code.md`                                                                 | Exclude         | Existing exclusion; per-host mapping.                                                                                                                                                     |
| `docs/guide/README.md`                                                                        | Adapt           | Page 05 summary names formal verification; provenance updated.                                                                                                                            |
| `docs/guide/01-setup.md`                                                                      | Adapt           | The formal verification explanation moves to page 05. The setup offer and Claude Code install lines are excluded.                                                                         |
| `docs/guide/02-poteto-mode.md`                                                                | Adapt           | `sharpen` now returns a rewritten prompt, in page 01. Custom Mode text is excluded.                                                                                                       |
| `docs/guide/03-understand.md`, `05-build-and-clean.md`, `08-principles.md`                    | Adapt           | Host command renames only; no local change.                                                                                                                                               |
| `docs/guide/04-design.md`                                                                     | Adapt           | Page 03 describes run-proven adversarial findings and why an abstract plan gives adversaries little to break.                                                                             |
| `docs/guide/06-verify-and-ship.md`                                                            | Adapt           | Page 05 gains the formal verification and statechart sections. Shipping stays excluded.                                                                                                   |
| `docs/guide/07-overnight.md`                                                                  | Adapt           | Page 06 describes the decidable `ketchup` call list and `ketchup-video`.                                                                                                                  |
| `docs/guide/09-make-it-yours.md`                                                              | Exclude         | The generator pointers it adds are covered by page 05.                                                                                                                                    |
| `docs/guide/10-recipes-and-pitfalls.md`                                                       | Adapt           | Page 08: the sharpen recipe returns a rewrite; adversarial pitfalls use run-proven findings.                                                                                              |
| `skills/arena/SKILL.md`                                                                       | Adapt           | Dropped seats keep at least two candidates. The judge never comes from the parent's family; with no other family available, phase 3 skips the judge and says so. No fixed model names.    |
| `skills/create-formal-verification-skill/SKILL.md`                                            | Adapt           | New plugin.                                                                                                                                                                               |
| `skills/interrogate/SKILL.md`                                                                 | Adapt           | `adversarial-review` rewritten: adversaries in isolated copies prove each finding with a run; the parent reruns every command; no lead-judgment buckets. Arena optional, inline fallback. |
| `skills/interrogate/references/{code-quality-review,lead-judgment,reviewer-prompt,rubric}.md` | Remove          | Deleted upstream; local references and mappings removed.                                                                                                                                  |
| `skills/ketchup/SKILL.md`                                                                     | Adapt           | Every waiting item listed with link, user impact, evidence, risk, and pick. Items are never cut to fit a word budget. Local `bro` fallback and read-only state checks kept.               |
| `skills/ketchup-video/SKILL.md`                                                               | Adapt           | New plugin.                                                                                                                                                                               |
| `skills/maintain-formal-verification-skill/SKILL.md`                                          | Adapt           | New plugin.                                                                                                                                                                               |
| `skills/make-bot-ui/SKILL.md`                                                                 | Exclude         | Existing exclusion.                                                                                                                                                                       |
| `skills/poteto-help/SKILL.md`, `references/recipes.md`                                        | Exclude         | Existing exclusion.                                                                                                                                                                       |
| `skills/poteto-mode/SKILL.md`                                                                 | Adapt           | Delegation spawns, steers, and resumes subagents in the background when the host can. The name-equals-folder fix already holds locally.                                                   |
| `skills/poteto-mode/playbooks/autonomous-run.md`                                              | Adapt           | The scoped side-work sentence has no local counterpart; step 5 already limits blockers to scope. Hash refresh only.                                                                       |
| `skills/poteto-mode/playbooks/{autopilot-full,autopilot-stack,babysit,opening-a-pr}.md`       | Exclude         | Existing exclusion.                                                                                                                                                                       |
| `skills/poteto-mode/playbooks/{multi-phase-plan,orchestrate}.md`                              | Exclude         | Existing exclusion. The agentic Orchestrate rewrite still drives remote PR work.                                                                                                          |
| `skills/poteto-mode/scripts/{check-plan.mjs,check-plan.test.ts,package.json}`                 | Exclude         | Existing exclusion.                                                                                                                                                                       |
| `skills/poteto-mode/scripts/orch/**`                                                          | Exclude         | Existing exclusion; deleted upstream.                                                                                                                                                     |
| `skills/poteto-mode/scripts/watch-pr/**`                                                      | Exclude         | Existing exclusion.                                                                                                                                                                       |
| `skills/poteto-mode/scripts/worktree-audit.sh`                                                | Extract concept | The GNU `stat` and `date` fix targets transcript scanning, which the local audit does not do. Hash refresh only.                                                                          |
| `skills/principle-explain-the-number/SKILL.md`                                                | Adapt           | Applies before measuring too: a run that starts without the result that would change a decision counts as skipping it.                                                                    |
| `skills/reflect/SKILL.md`                                                                     | Adapt           | Never edit a skill in an installed-plugin cache; edit the owning checkout or a copy in a loaded skill directory. Cursor paths excluded.                                                   |
| `skills/setup-pstack/SKILL.md`                                                                | Adapt           | The formal verification offer is excluded: `configure-agent-models` owns only model preferences, as with the existing verification-skill offer. Hash refresh only.                        |
| `skills/sharpen/SKILL.md`                                                                     | Adapt           | Follows upstream back to the four-question deeper rewrite; returns the rewritten prompt instead of doing the work.                                                                        |
| `skills/statechart/SKILL.md`, `references/render.md`                                          | Adapt           | New plugin.                                                                                                                                                                               |
| `skills/statechart/scripts/**` (except `test/` and `package.json`)                            | Copy            | Copied unchanged except ASCII escapes in `backends/mermaid.ts`. Excluded from Prettier so later ports diff cleanly.                                                                       |
| `skills/statechart/scripts/test/**`, `skills/statechart/scripts/package.json`                 | Exclude         | New manifest exclusion: development-only test suite and corpus.                                                                                                                           |
| `skills/swarm/SKILL.md`                                                                       | Adapt           | Renumbering and a dangling reference fix; the local numbering already holds. Hash refresh only.                                                                                           |
| `skills/typescript-best-practices/SKILL.md`, `references/patterns.md`                         | Adapt           | A brand comes from a verifying type guard, never from `as`.                                                                                                                               |

## Verification

- `bun run check` passes with the candidate source checkout: formatting, catalog, router index, policy, provenance hashes, notices, host-neutrality patterns, and 41 behavior scenarios with the installation fixture.
- The installed `statechart` command ran on the upstream `TwoPhase` corpus with TLC 1.7.4 (checksum verified) and Java 25. Its `chart.mmd` matches the corpus expectation. Run beside the upstream scripts with the same spec, including a chart title that goes through the escaped placeholders, the outputs differ only in TLC timestamps and seeds.
- Prompt text checks do not prove future model behavior.
