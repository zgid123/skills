# Bootstrap

Inspect existing instructions, tools, documentation and remote work first. Preserve the current layout unless migration is requested. Reuse settled answers. Resolve missing decisions [one at a time](../SKILL.md#missing-context-at-any-stage). Follow [publication rules](github-workflow.md#inspect-capabilities-and-authorization) for all remote operations.

## Solo

Keep one repository as the documentation and delivery root. Existing projects without a team configuration retain solo behavior. For new solo projects record `Mode: solo` under Collaboration in AGENTS.md. Prepare a useful docs/README.md and [project brief](../assets/project.md), architecture and guides as warranted. Use M0 only for requested foundation work. No team setup is required.

## Team

1. Start from the shared plan repository. Inspect Git remotes and user instructions to establish repository relationships. Record confirmed values in its AGENTS.md using the following example. When starting in an engineering checkout, follow its plan pointer and resolve roles there before applying any solo defaults. Replace examples, add engineering rows only as needed and omit unresolved optional settings. Never store credentials.

```markdown
## Collaboration

- Mode: team
- Plan repository: example/plan
- Engineering repositories:
  - example/app
- Product Owner: @alice
- Designer: @sam
- Tech Lead: @lee

Use the plan repository for lifecycle documentation and issue tracking. Apply the swe-lifecycle skill here when working across repositories.
```

2. Make swe-lifecycle and grilling available in the plan workspace using project installation conventions. Keep existing engineering instructions and add a pointer to the plan repository where useful. Do not require engineering checkouts for product planning. Record project-specific design tools, automation provider and review policies only when established.
3. Create the index, project brief and Definition of Done in the plan repository. Link the role mapping. Build out [documentation](conventions.md#responsibilities-and-paths) as content exists. Keep repository setup and generated references with code.
4. Inspect existing issue templates and labels before creating missing ones. Adapt [Epic](../assets/epic.md), [design](../assets/design-task.md), [engineering](../assets/feature-issue.md) and [bug](../assets/bug-issue.md) into Markdown issue templates in the plan repository's .github/ISSUE_TEMPLATE/ with GitHub template frontmatter for name, about and type labels. Retain optional chore support. Include the team checklists, replace drafting instructions with user prompts, and configure [team labels](collaboration.md#discovery-and-approval). Check that mapped users have the required access and report gaps. Do not change permissions implicitly.
5. Configure the [release workflow](knowledge-management.md#team-release-review) with the project's chosen AI integration. Verify the event, required repository access, workflow syntax and review destination. If configuration is unavailable, prepare an inactive draft and identify the missing integration. Do not install a broken workflow or claim it runs.
6. Validate the plan root and inspect the resulting files and remote state. Report what was configured, skipped or remains unpublished. Reruns should preserve customizations and avoid duplicate resources.
