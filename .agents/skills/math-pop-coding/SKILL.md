---
name: math-pop-coding
description: Apply TypeScript, JavaScript, Vue, game model, testing, API documentation and offline delivery conventions before authoring, editing or reviewing code and scripts.
---

# Coding conventions

Follow the kit's role boundaries and QA-first workflow. After both design decisions, follow the [bootstrap instructions](../../../team/bootstrap.md) to set up or verify the game’s own local Git repository and lint inputs. Use the [localization skill](../math-pop-i18n/SKILL.md) for language behavior.

Paths below start in `generated/game/`. Use the [handoff skill](../math-pop-handoff/SKILL.md) to record ownership, approval and evidence. The lead reviews configuration and rules that tools cannot enforce. Preserve other owners' changes and the first meaningful failure.

## One source for each configuration value

Identify who defines a value, who consumes it and who independently verifies it. Use the following sources when creating the app. Document how to read them instead of copying version tables.

| Setting | Source and verification |
| --- | --- |
| App and packages | Read `package.json`. Have npm generate `package-lock.json`. Compare the lockfile’s top-level app version and root package version against the manifest and check direct declarations and resolved versions. Declare every directly used library, plugin and CLI. Use `dependencies` for runtime and `devDependencies` for checks, tests and tooling. Verify compatible exact stable releases with the lead. |
| Toolchain | Read the reference Node.js version from `.node-version` and npm from `packageManager`. Validate them against `engines`. Allow compatible local versions. |
| Preview and compilation | Share `server.config.json` between Vite and Playwright. Derive URLs from it. Resolve aliases from `tsconfig.json` paths across Vite, worker, standalone recovery, Vitest and type checks. Contract tests inherit the compiler options and libraries. Explain isolation overrides. |
| Static analysis | Use `.oxlintrc.json` for common rules. Define type-aware Promise rules once in `.oxlint-promises.json` and reuse them for TypeScript and Vue scripts. |
| Options | Derive shared difficulty and defaults from `src/contracts/settings.ts`. Keep game options, limits, themes and speeds in the game's `model/config.ts`. Derive allowed inputs and types from the owning configuration. |

Read execution inputs from real files, including in isolated builds. Compare independently read sources for consistency. Keep independent expectations for package identity, trusted aliases, protocol fields, storage keys, ownership, product boundaries, accepted copy and asset digests. For example, test allowed targets and out-of-range values independently of the production target list. In a disposable copy, verify that consumers follow a valid change and reject inconsistent inputs. Do not couple game tests to the release version.

## Tooling and control flow

- Configure Prettier for 100 columns, single quotes and semicolons. Use Oxlint with warnings treated as failures. Enforce braces on every control-flow body including early returns, no nested ternaries, strict equality, const preference, no var and type-only imports. Include maintained scripts and tests in checks.
- Use guard clauses, explicit comparisons for zero, empty strings and null, and no empty catch blocks. Preserve causes when wrapping failures. Use `+= 1` and `-= 1` for standalone increments. Reserve increment operators for expressions that consume the value.
- Use UpperCamelCase for types, components and SFC filenames, lowerCamelCase for functions and variables, `use` for composables and UPPER_SNAKE_CASE for fixed module-level constants. Prefer meaningful boolean prefixes except natural Vue prop names.

## Types, modules and documentation

- Use strict TypeScript. Prefer interfaces for object contracts and type aliases for unions, named tuples and derived types.
- Declare explicit public return types. Keep private types local. Put game contracts in the game's `model/types.ts`. Prefer readonly inputs, immutable snapshots and typed constant tables. Validate unknown input before use. Avoid `any`, double casts and unguarded assertions. Document an established invariant beside any necessary assertion. Check exhaustive unions with `never`.
- Keep game code, styles and assets in `src/games/<game>/`. Use relative imports within a game, `@/` for shared modules and explicit `.vue` extensions. Use `import type` for types. Keep CSS side-effect order. Shared UI and services cannot depend on a game's internals.
- Use named functions for tools and composables. Keep the model free of classes, DOM, Vue and timers. Use pure functions and factory closures with explicit inputs. One game adapter advances simulation. Do not prebuild an unused plugin system.

## Extractable API documentation

- Write all comments in English. Put a `/** ... */` block directly before each documented declaration. Use TSDoc for TypeScript, including Vue TypeScript script blocks, and JSDoc for JavaScript, including tooling scripts.
- Document exported functions, composables, types, configuration constants, every interface and every member, including nested members, Vue props, events and slots. Explain nontrivial internal helpers and decisions such as time units, queue ordering, stale callbacks, cache policy and fallbacks. Use short inline comments for local reasoning. Avoid restating obvious operations.
- Start with a standalone summary. Explain relevant preconditions, defaults, ranges, units, ownership, side effects, nullable values and failure modes. In TSDoc, use `@param name - description`, `@typeParam`, `@returns`, `@throws` and `@remarks` as applicable. Derive types from TypeScript signatures. In JavaScript, give JSDoc parameters and results their types, for example `@param {number} elapsedMs - Elapsed simulation time in milliseconds.`
- During review, compare the documentation to the implementation and check that a documentation tool can extract the summary and matching parameter names. Use a TypeScript-aware reader, a Vue SFC parser for setup blocks and a JSDoc-capable reader for JavaScript. Check what the generated reference actually includes, especially local helpers and Vue declarations.
- Describe behavior and design constraints. Keep private approval records and identifiers outside public code. For a justified type exception use `@ts-expect-error` with an explanation and track its resolution in the handoff. Never suppress errors just to pass checks.

## Type and module boundaries

- Enable strict checks including `noUncheckedIndexedAccess`, unused locals and parameters, implicit returns, implicit overrides and switch fallthrough. Type-check the worker separately against WebWorker libraries. Guard lookups and narrow `unknown` with predicates. Use named readonly tuple elements, literal keys and `as const satisfies` for fixed tables. Keep derived types next to their source.
- Prefer empty collections where callers treat unknown and empty identically. Normalize once at the boundary, reuse a typed readonly empty array for frequent reads and allocate mutable collections per owner. Document meaningful unknown states. Retain protocol errors and individual lookup failures.
- Use `is`, `has`, `can` or `should` for boolean variables and predicates. Vue props can use adjectives such as `disabled`. Name internal game files by responsibility, for example `GameBoard.vue`, `useFocus.ts` and `UseFocusOptions`. Reserve `Queue` for queue concepts. Name the public entry `NumberQueueGame.vue`.
- Prefer function declarations for utilities and composables, arrows for callbacks and typed options for many arguments. Order imports by package, shared alias, relative module and side effect where possible. Never reorder CSS imports for sorting. Keep the `.vue` extension for type imports, re-exports, dynamic and async imports too. Leave actual URLs and filesystem paths alone.
- Keep host-only composables such as `usePwaFocus` under `src/app/composables/` and game-specific ones under `src/games/<game>/composables/`. Extract to `src/composables/` only after independent reuse. One adapter, `composables/useGame.ts` within Number Queue, advances simulation.
- Define `GameHostProps`, `GameHostApi` and a typed `GameComponent` boundary in `src/contracts/game-host.ts`. Require compatible props and exposed capabilities at selection time. Contracts import neither side's internals. The shell selects a public entry and hosts the brand, PWA service, status controls and shared dialogs. Keep game dialogs with their game. A game yields interaction and focus to host overlays without importing host implementation, PWA UI or services.
- The shell owns settings for language, sound and difficulty. A game interprets difficulty and can contribute a local settings component, copy and draft through the contract. Commit only on save. Cancel and Escape discard edits. Shared settings must work without game-specific types, styles or messages.

## Vue and lifecycle

- Use `<script setup lang="ts">`. Order imports, local types, generic `defineProps`/`defineEmits`/`defineSlots`/`defineModel`, composable calls, state, computed values, watchers, functions and lifecycle hooks. Use destructured defaults or `withDefaults`. Prefer semantic controls, translated visible and accessible text, stable keys and declarative templates. Separate `v-if` and `v-for`.
- On Vue 3.5 or later within Vue 3, use `useTemplateRef('modal')` for `ref="modal"`. Infer static references. For dynamic components give the minimum type, e.g. `useTemplateRef<GameHostApi>('game')`. Vue manages the value. Handle null before mount, after removal and in function refs on detach. Avoid duplicate `InstanceType` annotations and hand-written nullable refs for named template refs.
- Use `ref` for small state, `shallowRef` for wholesale snapshot or geometry replacement and `reactive` for cohesive drafts. Explicitly type nullable refs and empty arrays. Expose a typed API with `readonly` or `shallowReadonly` state unless ownership requires external writes. Use pure `computed` derivations and narrow `watch` sources for effects. Avoid `watchEffect` when inputs are known.
- Register composables, watchers and lifecycle hooks synchronously in setup before any await. Pair listeners, animation frames, subscriptions and timers with adjacent teardown. Reject stale generations and late writes after disposal.
- Enforce `typescript/no-floating-promises` and `typescript/no-misused-promises` across source and tests, including Vue script blocks. Await async assertions. Preserve Promise types in callbacks. Await, return or handle rejections. For intentional background work explain why and use `void operation().catch(handleError)`. Run independent tasks with `Promise.all` where safe. Document necessary sequential waits.

## Native CSS and visual checks

- Split native CSS by responsibility. Aggregators contain ordered `@import` rules only. Load `src/styles/app.css` independently for tokens, base, shell, controls, dialogs, PWA and landscape. Never refer to a game's selectors, files or private variables there. Import game board, HUD, piece, setup, feedback and theme styles from that game's `styles/` using relative paths. Keep overrides last.
- Make rule order, specificity and media context explicit. Nest at most two levels. Do not add preprocessors, frameworks or `!important` workarounds.
- Name variables by purpose. Reuse an existing token or define one for repeated or genuinely shared meaning. Avoid unused tokens and conflating unrelated values. Global `--mp-` variables such as `--mp-info`, `--mp-success`, `--mp-warning` and `--mp-disabled-ink` belong on `:root` in `src/styles/tokens.css`. Scope game tokens such as `--nq-accent` to the narrowest game, theme or component ancestor covering real consumers, including sibling dialogs. Preserve live calculations, theme overrides and system colors.
- Keep designer-owned logos and multicolor illustrations as files in `src/assets/` or game-local `assets/`. Use inline SVG for simple stateful glyphs. Share repeated actions in `ActionIcon.vue`. Store repeated path geometry in readonly maps. Let `currentColor` control strokes or fills and use scoped CSS variables for badges and contrast. Preserve drawing instructions such as `none` and paint servers. Avoid color literals in templates, filters on external images or plugins for individual icons. Hide decorative SVG from assistive technology and label its control. Use paired system colors in forced colors and include a non-color cue.
- Check real import order, ownership, compiled output and variable scope. Compare application screenshots with the approved designs and record browser, viewport, locale, theme, data and animation phase. Cover 320 by 568, 360 by 640, 375 by 667, 390 by 844, 768 by 1024, 1024 by 768, 1440 by 900 and 844 by 390. Test portrait and landscape, keyboard focus, disabled controls, reduced motion and forced colors. Verify all four app status states and the main screens across six themes. Report actual differences and untested states.

## Offline operation and network deadlines

Precache all required code, translations, runtime assets and data. Keep the worker independent of the app, DOM, Vue I18n and game modules. The worker may cache game asset URLs from the build manifest without importing game code. Share pure public data with standalone recovery. Trace explicit requests, library fetches and all waiting callers. Agree on new limits with the lead and QA. Use the following default budgets for the corresponding operations.

| Operation | Deadline and outcome |
| --- | --- |
| Worker-controlled navigation | Share 8 seconds across cache inspection, repair, alternate HTML and its entry validation. Fall back to local recovery without resetting the deadline. |
| Runtime precache miss | Allow 8 seconds per network read. End the read on failure and allow a fresh request. |
| Registration | Allow 15 seconds total for lookup and registration. If no active worker exists after registration, allow 60 more for first install. Leave the user a retry path. |
| Install, update and manual repair | Allow 45 seconds per resource including the body. End a timed-out repair batch while keeping valid cached entries. |
| Worker messaging and activation | Allow 7 seconds for an ordinary reply. Wait up to 15 seconds separately for approved activation, then offer retry. |
| Manual repair progress | Allow 60 seconds of inactivity. Renew only on validated, increasing completion counts. A progressing batch can take longer. Require final success for the current build before showing readiness. |
| Initial language registry download | Allow 10 seconds for headers and body together. Use a verified offline source if unavailable. |

- Keep offline copies usable during background checks. Exclude time spent awaiting a user's install choice. Abort cancellable requests with `AbortController`, carrying the caller signal through clones and plugins. Bound the caller's wait even if cancellation is ignored. A promise race alone does not stop a download. Read, validate and recheck ownership before writing a file or cache entry.
- Browser-managed registration may finish late. Isolate old callbacks, check the worker and operation phase before retry and avoid duplicate submissions or listeners. For an approved activation already in progress, retry only the wait. Accept a late activation only for that worker and reload once when safe.
- Release timers, listeners and ports after completion, cancellation or disposal. Provide a visible recovery path without unbounded retries. Test slow success, immediate failure, offline mode, stalled headers and bodies, cancellation, stale replies and retry on the actual affected paths.

## Tests and fixtures

- Collect Vitest `*.test.ts` only in `tests/unit/` and Playwright `*.spec.ts` only in `tests/e2e/`, including smoke tests. Use behavioral names without stage IDs or versions. Put shared unit tests in `app/`, `i18n/`, `pwa/`, `architecture/` or `tooling/` as appropriate. Put host browser tests in `tests/e2e/app/`. Under either runner place game tests in `games/<game>/`, even when launched through the shell.
- Maintain one copy of each sample or helper. Use `tests/fixtures/shared/` for game-independent fixtures and `tests/fixtures/games/<game>/` for game expectations, selectors, themes or mixed data. Game fixtures may depend on shared fixtures only across this boundary. Public fixtures must stand alone. Preserve independently verifiable local digests and expected data. Exclude private paths, approval metadata, task IDs and hashes of unavailable designs.
- Keep tests outside production code. Derive expected results from the brief, approved examples and independent calculations. Never copy the tested algorithm or use its output as the expected answer. Test allowed and rejected paths, including absence of unwanted effects. Check focus restoration without stealing manually moved focus, background suppression of falling, update-close guards and rejection of same-build or incomplete shells. Report measured coverage scope and branches alongside behavior evidence.

## Browser timing

1. Identify the trigger, observation window and event that closes it. For example, observe an immediate empty-queue refill before a distance-based birth. Read count, IDs and actionability in one page evaluation. Wait for observable conditions rather than sleeps or separate cross-frame queries.
2. Install Playwright Clock before navigation for brief entry, closure, input lock and feedback windows. Pause only the relevant phase. Advance with `runFor` in steps and inspect actual DOM frames. Derive scheduling inputs from configuration but assert timing boundaries, counts and identity relationships independently. Do not edit engine state, disable animation or jump over the frames under test.
3. Resume real time for normal play, distance births, natural loss, pause and resume, native focus and animation playback. Keep separate clock-free tests where needed. A DOM `click()` cannot prove pointer hit testing. Verify actual mouse, touch and keyboard input without dropping behavior assertions.
4. Choose pairs in the same frame and save stable IDs such as `data-ball-id` and their values. Reacquire by ID. Reserve `first()` and `nth()` for initial selection or positional assertions. Remeasure after movement, scrolling or scaling. To prove continuous survival check the same node's connection, visibility, ID and value on every relevant frame.
5. Install observers before the action. Record start, critical intermediate and final frames. Read related geometry, colors and enabled state together. Keep screenshot coordinates and phase aligned. Check transient feedback before and after expiry. Use events, computed styles or pixels for native CSS animation. Verify static reduced-motion cues and their removal separately.
6. Preserve the first failure trace, snapshots and event order. Audit related tests and shared fixtures. Reproduce timing failures in the affected browser with a temporary input delay such as `slowMo` and verify the fix under the same conditions. Remove the delay and run the complete Chromium, Firefox and WebKit suites. Record build, timing, input, concurrency, test lists and results. Do not conceal races by increasing timeouts, retrying, skipping or weakening thresholds.

## Engineering checks

- Use Node.js ESM `.mjs` under `scripts/checks/` and the npm commands in [bootstrap](../../../team/bootstrap.md#local-commands). Keep manual tools in `scripts/manual/`. Lint and format these files. Prefer built-ins. Do not require another runtime, undeclared transitive tools, global installations, temporary downloads or files outside the app. Parse embedded HTML, JavaScript and Vue code statically without executing it.
- Reuse a report helper for foundation and artifact checks with stable `id`, `expected`, `actual` and `passed` fields. Identify invalid paths, types and parse failures. Continue independent checks. Exit 0 on success, 1 for check failure and 2 for environment mismatch. Embedded lint reports source, line, rule and cause and fails with nonzero status.
- Enumerate real files or manifests for changing inputs. Fail clearly when required inputs are absent, unreadable or yield no useful checks. For the build-time leakage check, enumerate all `src/games/*/i18n/locales/*.json` and `src/i18n/locales/*.json`. Distinguish shared names from game-only keys, qualifying by group when needed. Parse built worker and recovery scripts independently. Report leaked keys without matching unrelated substrings or variables. Never import game messages into shared runtime code for a check.
- For negative cases involving structured reports, require a normally completed subprocess with non-null, nonzero exit status and the intended diagnostic ID, failed result, expected and actual values. Avoid assuming a single exit code, failure order or local environment. Assert exact codes only in isolated tests of that contract.
- Prove each check with valid input, one deliberately broken condition in a temporary copy and a restored passing run. Automate important counterexamples.

## Delivery checks

- Trace actual consumers from all entries, including the worker, recovery, scripts and collected tests. Check same-file uses, aliases, re-exports, callbacks, templates, dynamic keys and documented public contracts. Inspect HTML, CSS URLs, manifests, public paths, theme maps, globs, data URLs, inline SVG, bundles and precache lists. A hash assertion, automatic copy, missing filename or search count alone proves little. Retain uncertain items and record the reason.
- Check for unused code and assets before delivery. Keep production helpers in their module and test-only wrappers, builders and assets in the appropriate fixtures. Never import fixtures in production or expose internals solely for tests. Verify both runners collect the intended cases.
- Run `npm run check` (lint with warnings denied, `format:check` and type checks) and `npm test` during development. Fix only authorized files. For delivery, use a clean standalone copy with the lockfile and the required browser binaries available. Use the script definitions in [bootstrap](../../../team/bootstrap.md#local-commands). Run the following from the game root:

```sh
npm ci
npm run check
npm test
npm run test:foundation
npm run build
npm run test:build
npm run test:e2e
```

Identify the build automatically in artifact checks. Run Chromium, Firefox and WebKit. Verify offline resources and recovery on the production build. Record commands, results, open issues and untested environments in the handoff.
