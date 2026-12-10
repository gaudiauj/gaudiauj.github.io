# Feature input

Copy and fill the block in a session at the repository root. Supply what is known; omit irrelevant
fields. A clear local request can use an agent-assigned local ID without creating a remote issue.

```text
Use the plan-feature skill for this software feature.

Mode: planning only [or: plan and implement within existing authorization]
Feature ID or issue/ticket: {{existing identifier/link, or assign a local feature-slug}}
Title: {{short title}}
Problem and beneficiaries: {{who needs what, and why}}
Requested outcome / acceptance criteria: {{requirements, or ask the agent to propose labeled criteria}}
Sources: {{repository docs, issue/PR links, official contracts, optional designs}}
Scope / non-goals: {{known boundaries}}
Constraints: {{locales, user roles, source permissions, deployment or data requirements}}
Authorization / unresolved decisions: {{what is already authorized and any known gates}}

Create separate proposal files in the repository’s feature-document location (default docs/features/{{FEATURE-ID}}/) using the bundled templates.
Investigate the repository before asking questions. Record facts, inferences, gaps and evidence.
In planning-only mode, finish with the proposal. For authorized implementation, continue unblocked work.
```
