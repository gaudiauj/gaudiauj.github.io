---
name: plan-feature
description: Prepare an evidence-based software feature proposal with source gathering, code investigation, clarification, acceptance criteria, dependency-aware planning and review. Use for feature planning or implementation requests needing a proposal first; continue implementation when authorized using the bundled execution and verification guidance.
---

# Plan a feature

Use the [input template](references/templates/input.md) to provide the goal, any existing identifier and sources.
Prepare a proposal another engineer can review and implement without relying on chat history.

This skill includes the complete workflow and templates in `references/`; it does not depend on
other skills, a particular project, framework, tracker or model provider. Keep the whole
`plan-feature/` folder together when installing or copying it. The input template is optional:
use information already supplied rather than making the user fill it out again.

## Scope

In **planning-only** mode, change feature documentation only. Keep application code, dependencies,
external services and Git history untouched. Read connected sources without modifying them.
If the user has also authorized implementation, finish the proposal first, then continue with the
unblocked work under [authorization rules](references/approvals.md); a second blanket approval is unnecessary.

Infer the requested mode from the user's instructions. A planning request alone does not authorize
implementation. If mode is unclear, prepare the proposal and clarify only the authorization needed
before changing application code. Preserve authorization already supplied in the session.

## Sequence

Read each linked instruction before carrying out its step.

1. Read [project rules](references/project-rules.md) and perform [intake](references/asking-questions.md#checkpoint-1-intake).
2. [Gather sources](references/gather-sources.md), recording evidence and access limitations.
3. [Investigate the codebase](references/investigate-codebase.md); resolve material gaps at
   [checkpoint 2](references/asking-questions.md#checkpoint-2-after-investigation).
4. [Write separate feature files](references/write-files.md). Consult [diagrams](references/diagrams.md) and
   [authorization](references/approvals.md) where applicable.
5. [Review the proposal](references/review.md) and repair inconsistencies.
6. [Hand off](references/handoff.md). Stop after a planning-only request; otherwise continue authorized
   implementation using [implementation guidance](references/implementation.md).

Completion means each requirement has a stable acceptance criterion, an implementation step and
a verification method, or an explicit blocker with an owner. Proposed requirements stay labeled as proposals.

[Model selection](references/model-selection.md) and [subagents](references/subagents.md) are conditional guidance;
this workflow does not itself authorize model changes or delegation.
