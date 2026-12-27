---
name: math-pop-handoff
description: Record real work, decisions, checks, unresolved issues and the next owner for a game project. Use during a game project, not for kit-only review.
---

# Record one execution

## Start before doing the work

Every role records substantive planning, research, design, review, implementation, testing and delivery. A simple answer or status question needs no ticket. Read the [project instructions](../../../AGENTS.md), [workflow](../../../team/workflow.md), assigned role and, when available, the current roadmap, most recent related handoff and relevant open issues. Do not invent past executions.

1. Confirm the role, task ID, goal, acceptance criteria, allowed paths and version. On first use the coordinator chooses the version and a planning task ID, creates the workspace, then opens the first handoff before writing the roadmap. Use `unversioned` only when there is no agreed version.
2. Start from the [handoff template](assets/handoff-template.md). Create `generated/Handoff/<version>/<role>/handoff_<timestamp>_<slug>_<suffix>.md` exclusively. Make missing directories for a new local project. Check permissions and the intended location before writing. Report unavailable storage with the intended path and a draft.
3. Use a unique ID with a short random suffix, independent of shared counters. Record `in_progress`, actual ISO timestamps with UTC offsets, time zone, baseline, prior decisions, approved items and related IDs. Match the directory to `target_version`. Link a new assignment or retry to the preceding record.

## Keep the record accurate

- Update the same record as scope, decisions, results, issues or ownership change. Separate confirmed, proposed, rejected, deferred and undecided items from execution status. Use not started, in progress, implemented but unverified, verified or not implemented. Mark empty categories explicitly.
- Link `generated/design/review.md` for design decisions. Preserve the actual feedback, revision and whether the user confirmed or explicitly delegated a choice. On resume, an unanswered request is still pending.
- Compare against the starting workspace. List additions, edits and removals attributable to this assignment, including assets, configuration, tickets and the record itself. Preserve existing changes.
- Record the actual build or revision when available, environment, commands, exit codes, first failure, later results, skipped checks and links to evidence. Distinguish design review, implementation, self-check, independent verification and release. Use project-relative paths and redact credentials, personal contact details, private URLs and session identifiers from shared evidence.
- Only edit your own records. Preserve both sides of any conflict. Have the issue owner serialize concurrent updates. On a closed record append dated corrections with reasons. Never overwrite an earlier failure.

## Track problems

Record symptoms, impact, precautions and whether each problem is fixed, unresolved or mitigated. Supply regression evidence for a fix. A pending design choice is a normal checkpoint. Record a partial handoff with the next question. For every unresolved problem, partial remedy or missing prerequisite that blocks the task, search by symptom and module first. Reuse an existing issue or create `generated/issues/<affected-version>/issue_<timestamp>_<slug>_<suffix>.md` from the [issue template](assets/issue-template.md). Use relative Markdown links in both directions and check they resolve.

Give the issue a unique ID, discovery time and role, severity, type, affected version, owner, task, expected and actual outcomes, reproduction or blocker, evidence, remedy and acceptance criteria. The coordinator triages unknown ownership, maintains the index and assigns a target version or `unassigned`. Use `open` for deferred problems with a recorded decision, `in_progress` for an unverified fix, `duplicate` with a link to the primary issue and `closed` only after successful regression. An unstarted feature or an unapproved suggestion does not automatically warrant a defect report.

## Finish, pause or transfer

Update your handoff with the outcome, remaining work, next owner, allowed scope and prerequisites. Give the coordinator the evidence to update the roadmap overview. The technical lead updates the technical plan. Record `completed` and `completed_at` only when this assignment's goals are met. For `partial`, `blocked` or `cancelled` record `handed_off_at` and keep `completed_at` null. Append the actual time, transition and reason. Link the handoff and any unresolved issues in the final report. Give future proposals their value, provisional version, approval state, dependencies and verification plan.

Recording work grants no additional permission to change product rules, edit other owners' files, contact external parties, commit or deploy.
