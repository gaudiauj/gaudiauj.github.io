---
name: plan-feature
description: Prepare an evidence-based software feature proposal with source gathering, code investigation, clarification, acceptance criteria, independent implementation steps, difficulty-based subagent assignments and review. Use for feature planning or implementation requests needing a proposal first; continue implementation when authorized using the bundled execution and verification guidance.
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

## Deliverables and execution contract

- `context.md` explains what will be built and why, with links to the requirements and documentation.
- `plan.md` lists every implementation step, prerequisites, parallel peers, difficulty 1–5,
  model tier, minimal delegate context, verification and the final three verification assignments.
- `clarification.md` records unresolved questions after documentation-first, code-second research;
  ask the human those questions rather than leaving them buried in the file.
- An ADR is conditional on a significant architectural choice. Draft it and obtain explicit human
  confirmation before implementing that decision; ordinary changes do not need an ADR.
- `conversation.md` records chat information that materially changes the feature or its decisions.
- `done.md` records implementation activity as it happens, why it happened, evidence and what remains.

Prefer an implementation subagent for each independently executable step and a separate verifier
for its focused E2E outcome when feasible. After integration, assign three distinct final roles:
automated tests, full code/ADR review and manual verification. Use available, permitted agents and
models; document a concrete fallback when capabilities are unavailable. Planning-only mode describes
these assignments without executing implementation or its verification.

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

Read [model selection](references/model-selection.md) and [delegation](references/subagents.md)
when designing step assignments and before dispatch. This workflow requests delegation where the
session permits it; it cannot override governing restrictions or make unavailable models available.
