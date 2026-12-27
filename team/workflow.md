# Team and operating sequence

The coordinator owns scope, priorities, the version roadmap and the issue index. The technical lead owns the implementation plan and integration. Design and QA report their findings directly to the coordinator. Engineers agree on interfaces through the lead. Use role names, never machine-specific chat IDs.

| Role | Owns | Hands off to |
| --- | --- | --- |
| [po-pm](../.codex/agents/po-pm.toml) | Product scope, version, acceptance and issue triage | Designer, lead and release engineer |
| [game-ui-designer](../.codex/agents/game-ui-designer.toml) | Original mockups, interactions, assets and visual review | Coordinator and engineers |
| [tech-lead](../.codex/agents/tech-lead.toml) | Technical decisions, build tooling, shared contracts and test approval | QA and implementation owners |
| [qa](../.codex/agents/qa.toml) | Acceptance tests, independent fixtures, regressions and quality evidence | Lead and coordinator |
| [game-engine](../.codex/agents/game-engine.toml) | Pure model, game rules, geometry, simulation and clock adapter | Frontend and QA |
| [frontend-ui](../.codex/agents/frontend-ui.toml) | Vue, controls, visual feedback, localization and host integration | Designer and QA |
| [release-engineer](../.codex/agents/release-engineer.toml) | Worker, install metadata, recovery delivery, artifacts and release procedure | QA and coordinator |

## First run

1. **Plan.** Start with [the brief](brief.md). The coordinator chooses the agreed version (default `v0.1.0`), opens the planning handoff and creates `generated/roadmap/<version>/README.md` and `generated/issues/<version>/README.md`. Include a checklist with ID, outcome, dependencies, owner, allowed paths, tests, reviewer, state and evidence. Record unresolved product decisions. Plan design, tooling, a playable slice, complete rules and themes, offline support and verification in that order. For the slice, demonstrate a real start, selection, match, mistake, pause and restart with a playable route in the browser. Label any missing rules, themes or offline checks.
2. **Design and wait for two decisions.** Follow the [design review skill](../.agents/skills/math-pop-design-review/SKILL.md). The main-session coordinator asks about style, references and exclusions. Wait for preferences or an explicit choice of defaults if these are still unknown. The designer supplies two or three distinct, viewable proposals to the coordinator, who presents them to the user. Explain differences and a recommendation, then wait. Restate requested edits before revising and show a new revision. Repeat until the direction is decided. Complete start, setup, play, pause, win, loss, settings and relevant app states. The lead reviews feasibility and QA reviews testability. Show the complete revision and wait again for a final decision. Only the coordinator writes `generated/design/review.md`. Link the previews, version, feedback and decision maker from the roadmap. Explicit delegation applies only to its stated scope. Record a team decision as such. Silence never counts as consent. Update the product requirements before making any gameplay change.
3. **Bootstrap only after both decisions.** Confirm the records cover the current visuals. Until then, no game directory, tooling setup, dependency installation or feature code. Follow the [bootstrap instructions](bootstrap.md). QA first demonstrates a missing deliverable. The lead approves the failure and sets up the minimum project, including a separate local Git repository under `generated/game/`. Prove that checks read actual files. Local initialization grants no remote or commit permission.
4. **Develop each feature with TDD.** The lead records the observable contract, designer input, owner, dependencies and test boundary under `generated/roadmap/<version>/technical/`. QA writes tests first, runs them and records an expected, reproducible failure. The lead reviews the failure and approves the exact implementation scope. Developers implement the minimum change, rerun the tests and refactor only while green. If the requirement changes, retain the first failure, obtain a product decision, then let QA revise the expectation and the lead review it again.
5. **Integrate.** Connect the model and interface through one clock. Add real assets and translations. Verify the approved artwork against the actual UI. Connect the install manifest, cache, update and recovery path. Keep source artwork and planning documents outside the game.
6. **Verify and deliver.** Run the [local delivery commands](../README.md#local-verification). Use a clean standalone copy of `generated/game/` including hidden project configuration, without the kit, existing dependencies or build outputs. Exercise the preview with a browser where available. Record exact commands, versions, exit codes, failed cases, unknowns and evidence. Each role updates its own handoff. The coordinator updates the roadmap from those reports. The coordinator distinguishes a playable slice from a complete game and reports what can be played locally, what remains unverified and how to start it. Public deployment requires a separate target and explicit permission.

## Minimum acceptance evidence

For the default project, verify the shared MATH-POP app and its first game, Number Queue. The arithmetic, moving pieces and round controls below belong to Number Queue.

- Run tests for all 20 rule choices, invalid inputs, arbitrary valid pair orders, finite stock, stable survivor values, gap closure, motion limits, penalties, pause, replay and both outcomes. Include deterministic random inputs and at least one full interactive round.
- Verify the restart flow in team/brief.md with non-default options. Check the first dialog after a single press, the preselected values, the cancel destination and a fresh start.
- Check keyboard and touch, visible focus, narrow screens, reduced motion, readable numbers, all themes and translation fallback. Distinguish visual mockups, DOM tests, real browsers and physical devices.
- Verify manifest icons and scope. Load a production build, wait for the worker, stop the origin, reopen offline, test a missing main bundle and stage a second build for safe update. Check that running play is never forcibly refreshed. Verify static retry without scripts, the independent Vue recovery entry, and the fault scenarios in the [coding skill](../.agents/skills/math-pop-coding/SKILL.md#offline-operation-and-network-deadlines).
- A blocked environment leaves the affected item open. Preserve the observed failure and a reproducible next step. A solo run can deliver local work, but cannot certify its own independent review.

## Resume at the first open decision

Read the roadmap, handoffs, issues and design record. If preferences, a revision or a final decision is outstanding, show any relevant current previews and ask only for what is missing. Do not silently delegate, reset the workspace or skip a gate. If both decisions are recorded but setup is missing or incomplete, resume [bootstrap](bootstrap.md) at the first unmet prerequisite. For an existing setup, confirm the nested Git root and actual lint inputs still exist. Resume the next unfinished task without asking for completed decisions again.

## Handoff protocol

Every role records what changed, which version and inputs it used, the next owner's allowed scope and the evidence path. A reviewer reads the current files and the last relevant handoff before proceeding. A new task gets a new record. Follow the [handoff skill](../.agents/skills/math-pop-handoff/SKILL.md) for status, issue links and reporting. The coordinator maintains `generated/issues/<version>/README.md` and the roadmap overview. The lead maintains technical plans. Other roles submit status and evidence through their handoffs. For overlapping technical work, the lead assigns one writer per file and sequences the rest. The coordinator resolves conflicts over shared records.
