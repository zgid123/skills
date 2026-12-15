# Team delivery

Start in the plan repository. Read its AGENTS.md, [stakeholders](stakeholders.md) and the [GitHub workflow](github-workflow.md). Use the request, authenticated identity and existing state to choose the next action. Users can speak in ordinary product language. Verify the actor before role-specific writes. For a configured release automation identity, limit writes to the release documentation PR and its branch. For missing identity, ambiguous mappings or insufficient access, continue with inspection and unpublished drafts. Route decisions to the responsible person. A role alone never authorizes publication.

## One project, one documentation root

Keep all GitHub milestones, Epics, design and engineering tasks, bugs and lifecycle docs in the plan repository. Use [canonical paths](conventions.md) and a single ID space across the project. Run documentation validation there. Keep project architecture, ADRs, technical designs and cross-repository guides alongside requirements, change records and business knowledge. Link repository-specific architecture from the system overview when useful.

Usually one engineering monorepo contains the code. Treat packages as parts of that repo. For multiple repositories inspect only affected ones and their instructions. Keep source, tests, generated contracts, setup instructions and code-specific conventions local. Reference external source with verified repository URLs pinned to relevant revisions. Avoid links depending on sibling checkout paths. One cross-repository outcome can share a requirement, design and change record.

## Discovery and approval

1. The PO starts one outcome-based milestone with one Epic of the same M number. Allow discovery before formal specifications. Link the Epic from the milestone, keep detail and product discussion on the Epic, and assign it and all scheduled direct sub-issues to the same milestone. No intermediate feature level. Preserve project task numbering.
2. Use `epic`, `design`, `task` and `bug` as issue type labels. Reuse the feature or chore template for engineering tasks. Use [design task](../assets/design-task.md) for UX/UI. Keep feedback and links to identifiable design versions on that issue. Record real parent and dependency relationships, falling back to explicit links when needed.
3. Checkboxes indicate readiness. For Epics and design tasks, use one approval label at a time once submitted. Set `approval: pending` for review. The PO can request revisions with `approval: changes-requested` or apply `approval: approved`. Preserve other labels. Confirm the latest active approval event's actor against the PO mapping, timestamp and scope against the current content and design version. A checked list, closed issue, comment or unverified label is insufficient. Resolve missing or conflicting evidence before relying on it.
4. Either PO or Tech Lead can synchronize approved behavior. Inspect existing REQs and CHGs, update affected clauses once, preserve IDs and record issue, approver, date, scope and evidence. Repeating a sync must produce no duplicate records. PO approval covers product intent only.
5. For material changes within the same outcome, preserve the previous decision and approved specification, revise the issue and reset affected approvals to pending. Reopen affected design work as needed. Reassess dependencies and pause only affected work. Update specifications and history after renewed approval. A different outcome belongs in a future milestone.

## Engineering delivery

- Split approved scope into independently testable tasks. Link blocking design tasks and wait for current PO design approval on dependent work. Continue independent work that meets [task boundaries](github-workflow.md#task-boundaries).
- Follow the milestone branch and PR sequence in each affected engineering repository. Link the plan milestone and Epic from each milestone PR. Use fully qualified plan issue links on task and fix PRs. Track the required PRs for a shared task on its issue. Avoid automatic closing keywords that could close work prematurely.
- After verifying a task PR merged, update the corresponding milestone PR's Tasks list and explicitly close the plan task or bug immediately within authorization. For a task spanning repositories, close after its last required PR merges. Read back state and retry only missing updates. A closed PR without a merge does not count. Where a human merges outside the session, reconcile on the next run or use project automation.
- Verify integrated behavior across affected repositories and follow explicit per-PR merge approval. Apply pre-merge checks to engineering scope. Production acceptance and the knowledge PR happen later. Keep technical docs and change evidence current during implementation. Reserve staff knowledge updates for [release review](knowledge-management.md#team-release-review).

## Production acceptance and defects

The PO checks the Epic against deployed production behavior. On failure create a bug sub-issue under that open Epic, keep the milestone open and retest after deployment. Use the current target branch for fixes after milestone PR merge unless the project specifies a release branch. Preserve closed tasks. Treat new expectations as scope changes.

On successful production testing the PO closes the Epic then the milestone. When the PO delegates acceptance closure, verify the pass, close and confirm the Epic, then close and confirm the milestone in the same operation. If interrupted, resume from observed state. A manual Epic closure alone does not instruct another role to close the milestone.

Keep accepted Epics and milestones closed. Anyone can report later regressions. Link the original requirement or Epic when known. The PO assigns relevant work to the active Epic and milestone, leaves unscheduled bugs in the backlog, or creates a dedicated hotfix milestone and Epic for independent urgent delivery.
