---
name: math-pop-design-review
description: Guide new game projects, pending design decisions and explicitly requested redesigns through visible options, revisions and approval. Exclude kit maintenance.
---

# Review the interface with the user

Use this skill when someone starts a game with the kit or resumes that game's pending design review. Editing or checking the kit itself does not start a design review. Do not reopen an existing game's design unless the user requests a redesign.

The main-session `po-pm` speaks with the user and records decisions. The `game-ui-designer` creates, inspects and revises the visuals. In a single session, keep these responsibilities distinct.

## Ask about preferences

Ask once about preferred style, optional references and anything to avoid. Offer to skip and use the [brief](../../../team/brief.md) with original, friendly illustrations, clear numbers and recognizable controls. Use preferences already supplied. Wait for a reply if a choice is outstanding. Choosing defaults only settles preferences.

## Decide on a direction

1. The designer makes **two or three distinct, viewable options** under `generated/design/`. Show the same playable situation in each so the user can compare the layout, illustration style and emphasis on the task. Simply recoloring one screen is insufficient. Save editable sources and inspect each rendered preview.
2. The coordinator shows the labeled previews inline or provides working links to the actual images. Explain the differences and recommend one with a concrete reason, such as making the next action easier for a child to spot. If images cannot be viewed, resolve that before asking for a decision.
3. Invite the user to select a direction, combine elements or request changes. **Stop and wait.** A clear selection of a displayed option settles the direction only. Show any requested combination or revision before asking for confirmation again.

## Confirm the complete interface

After the direction is decided, the designer completes a coherent set showing **start, round setup, active play, pause, win and loss**. Include settings, the restart path and relevant app states. Check the actual previews with the technical lead for feasibility and QA for testability. Label them as design previews.

The coordinator shows the full set with its revision and asks the user to confirm that specific set or request changes. **Stop and wait.** A direction choice alone cannot clear this step.

## Handle revisions and delegation at either step

- Before any edit, the coordinator tells the user what will stay and what will change. Clarify conflicting requests. The designer saves a new revision without overwriting earlier previews. Show the updated result, identify the changes and repeat until the current revision is decided. Reopen any decision affected by a later change.
- Only an explicit user instruction can delegate a decision. Record the scope. For a covered step, still produce and show the previews, then record the team's choice and rationale as a delegated decision. Do not claim user approval or personal review. Ask and wait for any step outside that scope.
- Silence, elapsed time, an ambiguous response or permission to use subagents never imply approval. If feedback changes a game rule, the coordinator first resolves and updates the product requirements in the generated roadmap. Resume design against those requirements.

## Record the gate

The coordinator maintains `generated/design/review.md`. For each step record the date, revision, relative preview links, feedback, changes, decision maker and outcome (pending, user-confirmed or team-decided under explicit delegation). Summarize the scope of any delegation accurately without copying private details. Keep both previews and the record inside the generated workspace. Link the record from the roadmap and role handoffs. On resume, check the evidence and continue at the first unresolved decision.

For a new project, do not create `generated/game/`, initialize Git there, install project dependencies or write feature code until both decisions cover the current visuals. For a requested redesign, preserve the project and wait for decisions on the affected visuals before changing their implementation. Return to the [workflow](../../../team/workflow.md) at the next unfinished step. Design approval covers the interface only. It grants no permission to commit, configure a remote, push or publish.
