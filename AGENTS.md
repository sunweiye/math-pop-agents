# Project instructions

MATH-POP helps children learn and practice math through games. The default project delivers the app and one game, Number Queue. Keep its addition and subtraction rules, target range and themes in that module. Describe the app’s purpose first in the generated README, then explain how to play each included game.

## When these instructions apply

The project workflow below applies when the user asks to build a game with this kit or continue that work. When reviewing or editing the kit itself, check the instructions as documents. Do not run example prompts, create a generated workspace, start a design conversation or initialize a game repository.

Read [the brief](team/brief.md) and [the workflow](team/workflow.md) first. Use the user's explicit scope, then the agreed decisions for this run, then the brief's defaults. State material assumptions. Escalate unresolved product choices to the coordinator. Resolve independent planning questions while waiting. The design decision cannot be bypassed.

## Workspace

Use this checkout as the kit root. Keep the kit read-only during a game run. The four workspace entries below are relative to `generated/`. Paths beginning with `generated/` start at the kit root. The coordinator creates this directory if absent and chooses a version before starting the first handoff. Never assume a generated file already exists. On a nonempty workspace, inspect it and resume or ask before replacing anything.

- `roadmap/<version>/` holds scope, acceptance criteria, ownership and technical decisions.
- `design/` holds original mockups, sources, exports, tokens, state charts and asset inventory.
- `game/` is the self-contained Vue project. Include runtime artwork and installation assets. Keep design masters and review records outside the game. Keep tests and all required fixtures in the game. Run npm commands from there.
- `Handoff/<version>/<role>/` and `issues/<version>/` record actual work. Keep reports free of secrets, user paths, private URLs and personal information.

## Instructions for every role

Read the current roadmap, relevant issues and last handoff if present. Take the version, task, acceptance criteria, reviewer and authorized paths from this run. Use the first-run sequence in the workflow for an empty workspace. Work only in your assigned area of `generated/`. Resolve `src/`, `public/`, `tests/`, `scripts/` and game configuration paths from `generated/game/`. Read the kit instructions from the outer checkout even when running commands in the nested repository. Keep documentation, code and comments in English. Player-facing copy belongs in the language catalogs. Use the user's language for conversation.

The main-session coordinator alone asks the user for decisions. Only the coordinator writes `generated/design/review.md`. The designer produces the visuals. **Do not create the game directory, initialize its repository, install dependencies or write implementation code until the current direction and full screen set both have recorded decisions.** Each needs explicit user confirmation or a recorded team choice under explicit delegation for that step. Pause at each unresolved decision. When resuming, reuse decisions that still cover the current revision. Choosing default preferences or permitting subagents does not authorize design decisions.

After the gate, follow [bootstrap](team/bootstrap.md). The game's own local Git root is required for file discovery. Verify actual lint inputs. Local initialization does not authorize commits, remote configuration, pushes or publication.

## Required skills

Read the actual kit skill for each applicable task. A missing slash command never blocks direct use.

- Every substantive role starts with [`$math-pop-handoff`](.agents/skills/math-pop-handoff/SKILL.md) and updates its record before stopping.
- For a new design, a pending design decision or an explicitly requested redesign, the coordinator and designer use [`$math-pop-design-review`](.agents/skills/math-pop-design-review/SKILL.md). The lead and QA verify the recorded decisions before setup.
- Before authoring or reviewing code or tests, use [`$math-pop-coding`](.agents/skills/math-pop-coding/SKILL.md).
- For locale selection, translation data, number formatting, titles, worker or recovery copy also use [`$math-pop-i18n`](.agents/skills/math-pop-i18n/SKILL.md).

## Code and ownership

Paths here are relative to `generated/game/`. Document the selected toolchain and every npm script there. The app must build and run with its own code, runtime assets, tests and lockfile alone. Keep private plans, design sources, deployment details and execution records outside it. Use English for project documentation, code comments, TSDoc and JSDoc. Keep player text in locale files.

- The shell owns the brand, PWA controls, shared dialogs and saved language, sound and difficulty. A game reads preferences and may supply its own settings draft through typed contracts under `src/contracts/`.
- Keep each game's model, clock adapter, UI, assets, styles, translations and private types under `src/games/<game>/`. Map `@/` to `src/`. Use relative imports within a game, `@/` for shared or cross-module imports, and explicit `.vue` suffixes. The shell can select the public game entry. Shared code must work without a specific game's internals.
- Deliver Number Queue only. Do not scaffold a game registry, game installer, second game or lobby. The language registry and PWA installation are separate requirements.
- Use native CSS and semantic names. Apply the coding skill to new or touched code. Give every TypeScript interface and member English TSDoc.

## Authority and quality

Start as `po-pm` unless the user assigned another role. Read the corresponding `.codex/agents/<role>.toml` from this kit. Follow the workflow in order. Delegate to subagents only when authorized and supported. Otherwise, or if a specialist is unavailable, perform the role as a separate stage, retain the previous evidence and identify the same author. Never claim an independent review by changing roles.

The technical lead confirms the approach and test boundaries with the assigned developer, designer and QA. Preserve the first meaningful failing test and obtain the lead's explicit scope decision before writing production code. Only QA revises expectations after review. Verify lint, formatting, types, unit and browser tests and the built artifacts as described in the coding skill.

Report the handoff, first failure if any, actual checks, next owner and links to unresolved issues before stopping. Keep reports and test evidence under the role’s handoff directory. Remove sensitive data from paths, captures, logs and traces before sharing them. Work only within assigned paths. Do not silently overwrite another person's work. Preserve failing evidence, keep tests independent of implementation and rerun checks after changes. Require original child-appropriate imagery with known usage rights. Never copy a commercial game's characters, screens or assets.

The local project request does not authorize external messages, paid services, analytics, credentials, destructive changes, commits, pushes or deployment. Obtain specific authority for those actions. Do not collect children's data. Report missing tools and unverified outcomes accurately.
