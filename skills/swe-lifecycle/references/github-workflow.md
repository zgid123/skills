# GitHub delivery workflow

This reference owns work-item planning and remote operations. GitHub is authoritative for milestones, issues, epics/sub-issues, dependencies, PR status, and delivery tracking. Local specifications and knowledge remain authoritative technical documents. Load the relevant milestone, epic, feature-issue, bug-issue, chore-issue, or pull-request template from `../assets/` as needed.

## Inspect capabilities and authorization

Read available connected GitHub tools or authenticated CLI context before selecting a mechanism. Prefer the connected integration when it supports the operation. Read existing milestones, issues, and PRs to avoid duplicates and preserve context. Do not infer authentication or feature availability.

Explicit authorization is required before creating, modifying, or closing remote work items. A request to “create the milestone and issues” can authorize those operations; a request to “plan this feature” alone does not automatically authorize remote publication. Reuse authorization already clearly given in the session. Prepare concrete drafts and links before asking for any missing authorization. Do not request it again for an unchanged authorized operation.

If access, tooling, authentication, or authorization is unavailable, produce structured drafts in the response or a temporary handoff artifact outside the repository's permanent docs. Label them unpublished. Include no invented issue numbers, URLs, dates, assignments, or remote status. Do not maintain local issue mirrors or a task-state database. Once drafts are published, GitHub owns their tracking.

Use an existing issue when one already tracks the work. Prepare a new unpublished bug/issue draft when the user asks for tracking or it materially helps an implementation handoff; a small standalone fix does not need a draft issue merely to satisfy this workflow.

## Titles and numbering

Task issue titles start with `T<number>`, for example `T1 Add expansion management`. Milestone titles start with `M<number>`, for example `M1 Game catalog`. A parent issue representing that milestone uses the same `M<number>` prefix. Keep the remaining title short and concrete.

Preserve established project numbering. Otherwise use repository-wide task and milestone sequences, inspecting both open and closed work before assigning the next unused number. Use `M0 Foundation` when planning the initial foundation milestone. These title prefixes are planning identifiers, separate from GitHub-assigned issue and milestone numbers; use actual GitHub identifiers for API calls and relationships. Keep draft numbers provisional until publication and check for collisions before creating work.

## Issue labels

Apply the exact GitHub label `task` to feature and chore task issues, including task sub-issues. Apply `bug` to bug issues; being a sub-issue does not make a bug a task. Set the label through GitHub issue metadata, not merely in the body. Reuse existing repository labels, preserve unrelated labels on updates, and verify the required label after publication. If the required label cannot be applied, report that limitation rather than claiming labeling is complete.

## Plan delivery

1. Read approved requirements, relevant changes, designs, architecture, and existing delivery objectives. Identify unresolved decisions and dependencies.
2. Define a milestone by its goal, scope/exclusions, and verifiable exit criteria. Explain what useful result remains if later milestones never happen; a user story may express the goal without adding a duplicate section. Link detailed specifications; include dependencies and delivery details only when useful. A milestone may include several requirements; a requirement may span milestones. Avoid inventing artificial one-to-one mappings.
3. Default to a native GitHub milestone with task issues assigned directly to it. Keep the delivery goal, scope, and exit criteria in the milestone description; do not create a parent issue that repeats the same scope and task list. Add an epic only when it provides a distinct, useful grouping, such as a subset of work within a larger milestone, or when the user explicitly requests one. Parent-issue naming conventions do not require creating a parent issue. Use native sub-issues for those epics and native dependencies between task issues when supported and authorized. When unavailable, use accurate checklist links or explicit blocking relationships in issue bodies; do not build a local dependency database.
4. Create independently actionable feature, bug, or chore issues. State problem, scope, relevant specification/design paths, verifiable acceptance criteria, verification, dependencies, and documentation obligations. Reference authoritative requirement AC IDs with a brief summary and add only task-specific criteria. Link the project’s Definition of Done without duplicating its checklist. If it has not been documented, establish it in project documentation; do not publish a broken link or rely on an inaccessible skill as the team’s only definition. Apply the task boundaries below; each task must deliver an outcome verifiable when it finishes.
5. Associate the relevant milestone and known parent/dependencies using actual remote identifiers. Check resulting state after mutations and report created/updated links. On partial failure, report what succeeded before retrying; inspect for duplicates first.

For `M0 Foundation`, plan runtime/tooling, repository conventions, configuration, CI, basic testing, and essential operations as needed. Do not add feature specs or issues for capabilities the user did not request.

## Task boundaries

Split feature work into complete behavior slices, each with a concrete acceptance scenario the user can exercise as soon as the task is complete. Include the database, backend, interface, and tests needed for that scenario. Do not create separate layer tasks when several must finish before any feature behavior can be tested. Compilation, isolated unit tests, or mocked future components alone do not establish a working feature slice.

For example, “create and retrieve a draft” can be one task spanning storage, API, and UI where required. “Add draft table”, “add draft endpoint”, and “add draft form” are implementation steps within that task if none independently delivers the intended behavior. Later tasks can add complete behaviors such as publishing or deleting drafts.

Dependencies on already completed work are valid. Planned dependencies must be explicit and satisfied before dependent work begins; no task's acceptance may require an unfinished later or sibling task. If a proposed slice cannot be exercised without that work, combine the work or redraw the boundary. Prefer a larger cohesive task over artificially small tasks that postpone verification.

Infrastructure and maintenance may be separate tasks when they deliver useful outcomes with their own runnable acceptance checks, such as a working CI pipeline or a migration verified against a test database. Do not relabel unfinished feature layers as chores to bypass the behavior-slice rule.

Before accepting a plan, identify each task's verification entry point, prerequisites, actions or commands, and expected observable result. Confirm that everything needed for that check exists by task completion. Internal implementation steps or delegated assignments may be smaller, but they are not independently complete delivery tasks; verify their integrated parent slice.

## Bug issues and PRs

Bug issues capture observed versus expected behavior, reproduction, environment, impact, investigation evidence, and regression criteria. Label suspected causes as hypotheses. A bug restoring approved behavior generally links an existing requirement instead of generating a new one.

Apply the [authorship attribution rule](conventions.md#authorship-attribution) to all authored GitHub content. PRs describe concrete behavior changes, scope, specification/design links, verification actually performed, knowledge/change-record updates or an explicit skip rationale, and remaining limitations. Use real issue references; closing keywords imply closure on merge and require authorization for that closure. Preparing a PR description does not mean a PR was created, merged, or its issue completed.

Remote item publication does not establish implementation completion. Follow [implementation](implementation.md) for the Definition of Done, and report blocked or unverified work honestly.

## Commits and merge

Every PR requires one explicit user approval before merging. Approval to implement, commit, push, or create a PR does not authorize its merge. First finish the work and required checks, then present the PR link, verification results, and proposed squash commit message for approval. Explain that this skill requires approval before merging. Never merge or enable auto-merge while approval is pending; silence, passing CI, and an agent review are not approval. Reuse approval for the unchanged PR rather than asking twice. If the PR's changes materially change afterward, obtain renewed approval for the updated result.

Prepare one initial commit per PR after completing its planned implementation, required checks, and documentation. If fixes are needed after committing, add new commits. Do not amend existing commits, rewrite the PR branch to reduce its commit count, or force-push, including with `--force-with-lease`.

When merging is authorized, use squash merge so the PR produces one commit on the target branch. Follow [commit-message conventions](conventions.md#commit-messages) for the initial commit, follow-up fixes, and final squash commit. A PR may contain several commits after fixes; preserve that review history until squash merge.

Before confirming the squash merge, set the final commit message from the complete resulting change, as if the work had been authored in one commit. Review the final diff and PR scope rather than concatenating individual commit messages. Ensure the final subject follows Conventional Commits, even when the PR title does not. Remove AI coauthor trailers and other AI credits from the proposed squash message, preserving legitimate human credits. Replace any automatically combined title/body; omit intermediate fix messages, commit lists, and review chronology. For example, `feat: add expansion management` followed by upload and validation fixes becomes one `feat: add expansion management` commit. Add a short body only for useful final rationale, compatibility, migration, or required trailers. If the original title no longer describes the final scope, rewrite it.
