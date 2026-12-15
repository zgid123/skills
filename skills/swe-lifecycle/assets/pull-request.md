<!-- For team engineering PRs, reference fully qualified plan issues. Close completed plan tasks explicitly on verified merge. For milestone delivery, open the milestone PR first on a milestone branch targeting the default branch (as a draft while tasks are in progress, when supported), include a `## Tasks` section updated with each merged task PR when that task PR merges into the milestone branch, and open each completed task PR targeting the milestone PR's branch. For task and standalone PRs, prepare one initial commit after planned work is complete; add later fixes as new commits and never amend or force-push. When squash merging is authorized, set a custom squash commit subject and body in GitHub from the complete resulting change rather than using the auto-combined commit list; for a milestone PR, write a Conventional Commit with a short, concise description of the milestone. Omit intermediate fix messages and review chronology. Replace instructions with actual evidence. No invented links, tests, approvals, or completion. Scale detail to the change. -->

<!-- Follow Conventional Commits for every commit, including the final squash message. Omit AI coauthor trailers, generated-by signatures, and agent credits from this PR and its commit messages; preserve legitimate human credits and relevant technical AI content. -->

<!-- Before merging any task PR or milestone PR, present this PR, verification results, and proposed squash commit message and obtain explicit user approval. Do not merge or enable auto-merge while approval is pending. -->

## What changed and why

<Problem, concrete before/after behavior, scope, and important choices. Link actual issues, requirement AC IDs, and designs/decisions instead of repeating them; link the milestone PR on task PRs, and track merged task PRs in the Tasks section on a milestone PR. Use closing keywords only when authorized and the issue is complete, noting that closing keywords only auto-close issues when merged into the default branch.>

## Tasks

<Milestone PRs only; remove for task and standalone PRs. Track milestone tasks and update this section with each merged task PR reference after that task PR merges into the milestone branch, for example `- [x] T1 Add game creation and listing (issue #1, PR #11)`. Never invent issue or PR numbers or mark unmerged tasks complete.>

## Verification

<Checks actually run, commands, results, acceptance coverage, and checks not run with reasons. Show how to exercise the completed behavior or maintenance outcome now; do not claim completion when verification needs unfinished tasks.>

## Documentation and history

<Link updated knowledge/guides, this PR’s contribution in the change record, and the project’s Definition of Done. A shared change may still be implementing after this PR completes. Explain policy-permitted omissions.>

## Risks and rollout

<Compatibility, deployment/migration, rollback limits, and remaining work when relevant. Remove when unnecessary.>
