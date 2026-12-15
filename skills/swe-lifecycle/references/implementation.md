# Implementation and completion

Read the repository instructions, relevant coding/testing skills, approved requirements, applicable designs/decisions, current knowledge, and issue context. [GitHub workflow](github-workflow.md) governs remote actions.

For delegated work, follow [orchestration](orchestration.md). Task handoffs supply evidence; the lead remains responsible for reviewing and verifying the integrated result.

## Implement or fix

Team mode uses [engineering delivery](collaboration.md#engineering-delivery) for branch selection, task closure and verification. The branch prerequisite below applies to active milestone development. For production defects after merge, use the project's release fix path. During engineering completion, knowledge obligations below cover technical guidance and evidence. The PO accepts production separately and closure triggers the [staff knowledge PR](knowledge-management.md#team-release-review), including a milestone summary.

For milestone work, ensure the milestone branch and milestone PR exist first before branching task work; follow [milestone and task PRs](github-workflow.md#milestone-and-task-prs).

1. Inspect code and tests, establish scope and acceptance, and choose verification appropriate to risk. For bugs establish observed/expected behavior and a reproducer; label suspected causes until verified.
2. Reuse authorization for agreed work. Obtain approval only for consequential changes outside it; continue independent authorized work. Approved documents can be stale and code can be wrong: resolve contradictions explicitly.
3. Make cohesive changes using existing patterns. Preserve required compatibility, migration, and rollback behavior. Test observable behavior, including relevant failure/concurrency cases; avoid implementation-mirroring tests.
4. Run focused checks and record commands/results and unrun checks. Compare actual behavior with acceptance; do not silently change requirements to match accidental implementation.
5. Update [current knowledge](knowledge-management.md) and guides where affected. Add delivery evidence to the existing [change record](change-records.md), or create a retrospective record under policy. Do not create a second history file for the same work.

## Task completion

Each task must satisfy its own applicable acceptance criteria and required checks, including the [task-boundary rules](github-workflow.md#task-boundaries). Exercise the delivered feature behavior through its intended interface with the required components integrated; isolated unit tests or compilation alone are insufficient. Infrastructure and maintenance need their own runnable outcome checks. If verification requires unfinished work, report the task as incomplete and combine or redraw the scope rather than marking a layer complete. A task or PR may complete while its wider change remains implementing; append that contribution and its evidence to the shared change record. The whole change becomes implemented only when its complete scope passes. Significant requirement/architecture deviations need approval. Knowledge, architecture/guides, and meaningful history must reflect verified scope; an allowed trivial-history skip needs a reason. Validate documents and prepare a PR/handoff with actual issues, behavior, why, evidence, compatibility, and limitations. For milestone work, open the completed task's PR against the milestone PR's branch and link the milestone PR under [milestone and task PRs](github-workflow.md#milestone-and-task-prs). Once the task PR merges into the milestone branch, update the milestone PR's Tasks section with that merged task PR. Link the project’s published Definition of Done from issues and PRs; if none exists, define it in the project documentation before relying on it.

Unresolved required checks or criteria block completion unless explicitly removed from scope by the authorized owner. Report partial work honestly. Never claim unrun tests passed or invent causes/history.

## Milestone completion

Review the integrated workflow against milestone exit criteria, not just child issue status. Confirm required combined checks, current knowledge/navigation, reproducible testing/operations guidance, change history, and remaining limitations. In solo mode avoid a duplicate milestone history document when linked change records and GitHub evidence suffice.

Creation/update/closure of remote work must be within authorization and reflect actual state. Read back mutations. Preparing a PR does not merge it; completing a task does not establish milestone completion. Once all milestone tasks are merged into the milestone branch and the integrated workflow satisfies exit criteria, confirm the milestone PR's Tasks section lists every merged task PR and update the milestone PR (marking it ready for review if draft), present the PR, integrated verification results, and proposed custom squash commit message (a Conventional Commit with a short, concise description of the milestone) for explicit user approval, and squash merge with that custom commit once approved under [commits and merge](github-workflow.md#commits-and-merge).

When preparing or creating a commit, follow the [commit-message rules](conventions.md#commit-messages) and [PR commit policy](github-workflow.md#commits-and-merge). For task and standalone PRs, finish planned work before the initial commit and use new commits for later fixes; milestone PRs start under [milestone and task PRs](github-workflow.md#milestone-and-task-prs). Inspect the changes being committed so the short subject accurately describes their scope.
