# Authorization and decision gates

Record the actual scope of the user's authorization and its source. Use existing permission for
routine reversible work within that scope; planning does not reset permission already given.
A planning-only invocation still ends with documentation.

Ask when a material public, security, data, billing or hard-to-reverse choice remains unresolved,
or when a new major architectural ADR needs human confirmation under this workflow.
For each gate, show the concrete proposal, alternatives, recommendation, affected ACs/steps, owner
and the exact instruction or constraint requiring a decision. Prepare independently executable work
before requesting the final action. An unresolved gate blocks its dependents, not the whole feature.

Examples include third-party reuse grants, new expenditure, destructive data changes, unresolved
security/privacy choices and publication beyond the authorized scope. Consult the project's actual
security, licensing, data and deployment instructions as applicable. A broadly authorized task cannot
confer third-party rights. This workflow itself does not authorize commits, pushes, deployment,
external messages or unrestricted model overrides. Delegation and model selection follow
[subagent guidance](subagents.md), [model selection](model-selection.md) and governing session rules.

For a new significant architectural decision, draft the ADR with options, consequences and a
recommendation, then ask the human to confirm it before dependent implementation. Keep it **Proposed**
and dependent steps in group C until explicit confirmation is recorded in `conversation.md` and the
ADR. Prior approval of that exact decision can be cited; general permission to implement is not ADR
confirmation. Existing accepted project ADRs remain authoritative and need no ceremonial reapproval.
Creating a file or leaving a question unanswered never accepts a decision.

Shared behavior changes require consumer analysis and suitable verification. Request new permission
only when the change exceeds authorized scope or leaves a material choice unresolved. Never mark
an unanswered proposal accepted. Use A/B/C groups defined in [writing files](write-files.md#plan-execution-and-proof).
