# Stakeholders

Resolve the acting user from the authenticated GitHub login and the plan repository's role mapping. Apply the [team workflow](collaboration.md) to the requested action. Everyone may report bugs, discuss product scope on the Epic and review designs on design tasks. Keep implementation discussion with the Tech Lead. This is a working agreement on shared issues. Repository access determines visibility.

## Product Owner

Own the problem, audience, desired outcome, business rules, scope, priority and final product and UX/UI decisions. For an idea, investigate existing work, clarify unresolved decisions one at a time and draft the milestone and Epic. Create or update them when authorized. Consolidate decisions from comments in the issue body. Approve the current Epic and design deliverables explicitly through labels. Either the PO or Tech Lead can synchronize approved requirements.

Triage defects using engineering impact and estimates. Review the delivered Epic against production acceptance scenarios. Record failures as bugs. After a pass, close the Epic and milestone, or direct your agent to complete acceptance. Product approval cannot authorize a code merge.

## Designer

Read the Epic and existing designs. Create and refine design tasks directly under the Epic. Own flows, interactions, visual design, relevant states and design references using project tools. Invite everyone's feedback, revise the proposed experience and submit it for PO review. Explain constraints and alternatives where necessary. Close the design task only after PO approval. Report missing or changed states on the affected task.

## Tech Lead

Own feasibility, estimates, engineering breakdown, sequencing, implementation, technical discussion, architecture, verification and engineering merge decisions. Communicate business impact and options on the Epic when constraints require scope decisions. Synchronize approved requirements when needed, create engineering tasks and dependencies in the plan repository and deliver linked PRs in affected engineering repositories. Provide production evidence for acceptance. Never infer product acceptance from a merge or passing CI.
