# MATH-POP AI team kit

Design and build an offline math game for children aged 4–9 with a coding assistant. The [product brief](team/brief.md) starts with **Number Queue**, a game about finding pairs that add up to a target or differ by that amount. The app supplies shared settings and offline play.

This kit draws on the development of [MATH-POP Game](https://github.com/sunweiye/math-pop-game) with Codex. The original game predates this kit. You can use this kit on its own, without the game's files, previous conversations or design assets.

## Get started

You need Git, a coding assistant that can read and write local files and run commands, and a way to view rendered images. Development also needs a shell, compatible stable Node.js and npm, access to the package registry or a suitable cache, [IANA language data or a verified local copy](.agents/skills/math-pop-i18n/SKILL.md#first-registry-build), and the Playwright browsers and their system dependencies. The technical lead records the chosen versions in the generated project. No package installation is needed for the design conversation.

Clone the kit and enter its directory:

```sh
git clone https://github.com/sunweiye/math-pop-agents.git
cd math-pop-agents
```

Open the kit root as the assistant's workspace. Keep hidden directories available. Use the first prompt for a new game or the second to resume an existing workspace. Neither prompt is needed to review the kit itself.

### Start a new project

```text
Read AGENTS.md, team/brief.md and team/workflow.md. Act as po-pm in this
session. You may use subagents for the assigned roles if supported.
Keep user decisions in this main session. If subagents are unavailable,
perform each role in sequence and label self-review honestly.
Start a new local project under generated/ with Number Queue as the only game.
Use the design review skill. Ask me about visual preferences and offer defaults.
Wait for my reply unless I already provided those preferences or skipped them.
Show me two or three distinct, viewable proposals. Wait for my direction.
Restate my requested changes before revising. Show the complete screen set
and wait for my final decision. I may explicitly delegate a design decision.
Do not start engineering until both decisions are recorded.
Then follow the bootstrap guide, including local Git initialization in
generated/game/, QA-first tests and proof that lint reads real files.
Deliver a playable slice before completing the rest of the brief.
Report evidence, failures and missing checks. Do not commit, configure a
remote, push or publish.
```

You can choose an option, combine ideas or request changes. Skipping preferences uses defaults. It does not approve any design. Permission to use subagents does not delegate design choices. The coordinator records your feedback and the exact revisions in `generated/design/review.md`. A choice delegated to the team is recorded separately from personal confirmation. Visual approval covers the interface only.

### Continue previous work

```text
Read AGENTS.md, team/brief.md and team/workflow.md. Resume as po-pm in
the existing generated/ workspace. You may use subagents if supported.
Otherwise work through roles sequentially and identify self-review.
Inspect the roadmap, generated/design/review.md, previews, handoffs,
issues and actual files that exist. Preserve existing work and the first failures.
Tell me the last verified step. Ask only about unresolved decisions.
Show the relevant previews again if a design decision is pending.
Never infer approval from silence or reopen a confirmed design by default.
Wait for both decisions before engineering. If setup is incomplete,
follow team/bootstrap.md after approval. If setup is already complete,
verify the game Git root and lint inputs. Resume the first unfinished
task using the recorded scope and QA evidence.
Report actual results. Do not commit, configure a remote, push or publish.
```

## Roles, skills and tool coverage

The [seven roles](team/workflow.md) use the [shared instructions](AGENTS.md). In Codex, [role definitions](.codex/agents/) are project TOML files and [skills](.agents/skills/) use `SKILL.md` with optional display metadata. See the Codex guides for [subagents](https://developers.openai.com/codex/subagents/) and [skills](https://developers.openai.com/codex/skills/). In Claude Code, `CLAUDE.md` and `.claude/skills` are symbolic links to the same shared instructions and skills. The files in `.claude/agents/` register the same seven roles as subagents and point to the TOML definitions, which remain the single source of role instructions. When adding, renaming or removing a role, update both directories. On Windows, enable Developer Mode and Git's `core.symlinks` before cloning, or the links become plain text files. If discovery is unavailable, read the role's `developer_instructions` and the applicable skill files directly.

Codex was used to develop the reference game. A complete run from an empty clone of this kit through final delivery has not been verified. Automatic discovery of all roles and skills is unverified. Other assistants have not been tested. Reading the same files manually is a possible fallback, not a compatibility guarantee. A single author cannot certify independent review.

| Skill | Purpose |
| --- | --- |
| [Handoff](.agents/skills/math-pop-handoff/SKILL.md) | Record each assignment, decisions, evidence and unresolved issues. |
| [Design review](.agents/skills/math-pop-design-review/SKILL.md) | Gather preferences, compare visible options and confirm revised screens. |
| [Coding](.agents/skills/math-pop-coding/SKILL.md) | Build and test the Vue app, game, local tools and offline experience. |
| [Localization](.agents/skills/math-pop-i18n/SKILL.md) | Select languages and number formats and package offline translations. |

## Local verification

The kit ignores `generated/`. A search from the kit root can miss all generated files. Keep the assistant in the kit workspace and run game commands from `generated/game/`. Follow [project setup](team/bootstrap.md) after final design review. The game needs its own local Git root or Oxlint can report **No files found to lint**. Verify both the file list and a deliberate violation. Initialization grants no permission to commit, set a remote or push.

After setup, see `generated/game/README.md` for the installed tools, browser prerequisites and local run instructions. For delivery, run these checks in a clean standalone copy of the game with its lockfile. Install the matching Playwright browser binaries and system dependencies as documented in the generated README before the browser suite:

```sh
npm ci
npm run check
npm test
npm run test:foundation
npm run build
npm run test:build
npm run test:e2e
```

Record Chromium, Firefox and WebKit results separately from device installation, offline reopening and update checks. A playable slice does not establish full acceptance. Save the ignored workspace separately before deleting a checkout.

## License

The kit is available under the [MIT License](LICENSE). Keep the copyright and permission notice when distributing copies or substantial portions of the kit. The kit does not assign ownership of generated code or art, guarantee exclusive rights or automatically license separate outputs under MIT. Check the terms of the tools and the rights attached to inputs, fonts, libraries and assets before choosing a license or distributing your game.
