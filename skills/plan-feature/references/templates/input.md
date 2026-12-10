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
Agent/model constraints, if any: {{available tools/models, concurrency, access; otherwise discover in session}}

Create separate proposal files in the repository’s feature-document location (default docs/features/{{FEATURE-ID}}/) using the bundled templates.
Resolve questions from documentation first, then code; write remaining questions in clarification.md
and ask me. Record facts, inferences, gaps and evidence. Plan independent steps and parallel peers,
assign difficulty 1–5 and suitable model tiers, and provide minimal subagent briefs. Plan focused E2E
verification per step where possible and three separate final test/code-ADR-review/manual assignments.
Ask me to confirm new major architectural ADRs. Log impactful chat in conversation.md and ongoing
implementation activity, reasons, results and remaining work in done.md.
In planning-only mode, finish with the proposal. For authorized implementation, continue unblocked work.
```
