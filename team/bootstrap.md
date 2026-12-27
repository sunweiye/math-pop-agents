# Bootstrap the game project

Follow the [workflow](workflow.md). Before any setup, the lead and QA check `generated/design/review.md` for two decisions covering the current direction and full screen set. Each requires explicit user confirmation or a recorded team choice under explicit delegation. A choice of direction alone is insufficient.

## Prove the prerequisite

The technical lead names the owner and the expected files and checks. A missing file is a valid failure for this setup task only. A missing runner cannot demonstrate a failed gameplay assertion. Before setup, QA runs an independent probe from the kit root, for example `node -e "require('node:assert/strict').ok(require('node:fs').existsSync('generated/game/package.json'), 'Missing game package manifest')"`. Record the first expected failure. A passing manifest probe proves only file existence, so also perform the checks below. On a resumed project inspect the actual state and probe the next missing deliverable. Never remove work to produce a failure.

The lead reviews the evidence and authorizes only the minimum tooling for this step. Each feature still needs its own QA test and approval.

## Create the local Git boundary

The kit ignores `/generated/`. Without its own Git root the game can inherit that exclusion, causing Oxlint to report **No files found to lint**. Searches from the kit root may also miss generated files. Keep the assistant at the kit root so it can still read the kit's instructions. Search inside `generated/game/` and run npm there.

For a **new** project, the lead runs these commands from the kit root:

```sh
mkdir -p generated/game
cd generated/game
git init
git rev-parse --show-toplevel
pwd -P
```

Confirm both paths resolve to this same game directory. When resuming, reuse the game's own repository. An enclosing kit repository alone does not count. If the project contains unexpected files or Git metadata, inspect them before proceeding. Keep the kit ignore rule. This local initialization grants no permission to stage, commit, configure a remote, push or publish.

## Local commands

The lead defines the npm scripts in the game's own `package.json` as each capability is implemented. Document their prerequisites and behavior in `generated/game/README.md`. The [delivery sequence](../README.md#local-verification) requires all of them.

| Script | Purpose |
| --- | --- |
| `dev`, `preview` | Run the development server or serve the production build. |
| `lint`, `format:check`, `typecheck` | Lint with warnings denied, check formatting without rewriting, and type-check the app, tests and worker. |
| `check` | Run the three checks above and fail on any error. |
| `test` | Run Vitest once. |
| `test:foundation` | Verify the tool versions, manifest, lockfile and project configuration with Node.js. |
| `build` | Build the app, recovery entry and worker for production. |
| `test:build` | Inspect the resulting files and build identity without rebuilding. |
| `test:e2e` | Run the Playwright suites against the production build in Chromium, Firefox and WebKit. |

## Build and verify the checks

1. Follow the [coding skill](../.agents/skills/math-pop-coding/SKILL.md) for tool versions, dependency declarations and verification commands. Create the app's own manifest, lockfile, ignore rules for dependencies and generated output, compiler and lint configuration. Include a minimal compilable entry under `src/` so checks have a real input before any feature work. Check Vue, TypeScript, tests and scripts. Make `npm run check` run lint with warnings denied, formatting verification and type checks. Document local setup, tools and scripts in the game's README.
2. Rerun QA's prerequisite probe from the kit root. From the game root run `npm run check` against actual source. Inspect the lint inputs using the installed binary, for example `./node_modules/.bin/oxlint --debug=files src`. Match the configured lint paths and options, including tests and scripts once present. Verify representative files from each expected scope. Empty input, missing sources or skipped checks fail acceptance even if a command exits zero.
3. The lead temporarily creates a new file at an unused path such as `src/lint-probe.ts` containing `export const isZero = (value: number) => value == 0;`. QA independently runs `npm run check` and requires a nonzero result naming that file and the `eqeqeq` violation. The lead removes only the newly created probe. QA verifies a clean rerun. Record the paths, diagnostic and exit codes. Do not bypass ignore handling or silence unmatched inputs.
4. Hand the verified runner to QA for the first playable feature. Record missing dependencies or runner failures separately from application failures. Keep source, tests, fixtures and required scripts self-contained in the game directory.
