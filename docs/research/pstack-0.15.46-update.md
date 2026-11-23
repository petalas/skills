# Pstack 0.15.46 port decisions

Reviewed on 2026-11-23 against immutable upstream commit
[`0b46ec399d55f2829e88822998f53b84944837d3`](https://github.com/cursor/plugins/tree/0b46ec399d55f2829e88822998f53b84944837d3/pstack).
The previous baseline was pstack 0.15.43 at `2f87c854fe3e2fcda44ca86b46ede35aad3c46b7`. The range holds three pstack commits: `e58dd043` (0.15.44, Gemini seat to Gemini 4 Neon), `dd24b670` (0.15.45, that seat at xhigh), and `0b46ec39` (0.15.46, statechart on native Windows). It changes 15 paths, 2 of them in the statechart test suite.

## Port policy

The port policy is the same as in [0.15.43](pstack-0.15.43-update.md). Upstream's Gemini 4 Neon panel defaults and the saved-rule migrations to them name fixed models and do not port.

## Changed versions

- `statechart`: 0.2.0 to 0.3.0

`arena`, `configure-agent-models`, and `engineering-mode` receive refreshed source hashes and notices without a behavior-version bump.

## Decisions for every changed path

| Upstream path                                                       | Decision  | Local outcome                                                                                                                                             |
| ------------------------------------------------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `.cursor-plugin/plugin.json`                                        | Adapt     | Advance provenance to 0.15.46; keep independent local plugin packages.                                                                                    |
| `plugin.json`                                                       | Exclude   | Existing exclusion.                                                                                                                                       |
| `README.md`                                                         | Exclude   | Only the fixed Gemini panel model changes.                                                                                                                |
| `docs/harness/claude-code.md`                                       | Exclude   | Existing exclusion; per-host model mapping.                                                                                                               |
| `skills/arena/SKILL.md`                                             | Hash only | Default runner and judge slugs move from Gemini 4 Carbon to `gemini-4-neon-xhigh`; local `arena` names no models.                                         |
| `skills/poteto-mode/SKILL.md`                                       | Hash only | The panel default slug and its level change; `engineering-mode` names no models.                                                                          |
| `skills/setup-pstack/SKILL.md`                                      | Hash only | Migrations of saved Gemini panel entries and a Gemini 4 Neon budget target name fixed models; `configure-agent-models` keeps host-confirmed choices only. |
| `skills/statechart/SKILL.md`                                        | Adapt     | Documents the POSIX launcher and the native Windows Node command.                                                                                         |
| `skills/statechart/scripts/{frontends/dot.ts,run.ts,statechart.ts}` | Copy      | Copied from the candidate: line readers split on `\r?\n`, the group kill and janitor no longer use `/bin/sh`, and java and mise start hidden on Windows.  |
| `skills/statechart/scripts/{janitor,kill}.ts`                       | Copy      | New mappings; `statechart.ts` imports `kill.ts` and spawns `janitor.ts`.                                                                                  |
| `skills/statechart/scripts/test/{cli,messages}.test.ts`             | Exclude   | Existing exclusion; development-only tests.                                                                                                               |

## Verification

- `PSTACK_SOURCE_ROOT=../plugins/pstack bun run check` passes: formatting, catalog, router index, policy, provenance hashes, notices, host-neutrality patterns, and behavior scenarios with the installation fixture. A new scenario requires `statechart.ts` to import `kill.ts` and spawn `janitor.ts`, so a port that drops either file fails.
- The installed `statechart` command ran on the upstream `Login`, `TwoPhase`, `MediaPlayer`, `LoginParallel`, and `CounterFan` corpus cases with Java 25 and a local `tla2tools.jar`. Every `chart.mmd` matches the candidate corpus, and the `TwoPhase` and `MediaPlayer` reports match too. Exit 1 is the expected verdict for specs with a broken property.
- Native Windows was not exercised; the change is copied unchanged from upstream, whose suite replays every corpus case with Windows line ends.
