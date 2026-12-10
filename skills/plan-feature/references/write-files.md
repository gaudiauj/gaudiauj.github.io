# Step 3 — Write separate feature documents

Create a folder in the repository’s feature-document location (default `docs/features/<FEATURE-ID>/`) only for an actual feature. Use a safe identifier without path
separators or `..`; do not overwrite an existing folder for unrelated work. Replace template placeholders
and adjust relative links for the destination. Link canonical specs instead of duplicating them.

## Files and responsibilities

| Output             | Answers                                              | Template                                    | When                                                  |
| ------------------ | ---------------------------------------------------- | ------------------------------------------- | ----------------------------------------------------- |
| `context.md`       | What changes for whom, and why?                      | [Context](templates/context.md)             | Always                                                |
| `clarification.md` | What exists, what is uncertain, who owns the answer? | [Clarification](templates/clarification.md) | Material gaps, source conflicts or cross-module scope |
| `plan.md`          | Which ordered steps produce and verify the outcome?  | [Plan](templates/plan.md)                   | Always                                                |
| `ADR.md`           | Why choose this consequential technical approach?    | [Decision](templates/ADR.md)                | A meaningful ADR trigger applies                      |
| `conversation.md`  | Which observed exchanges changed the work?           | [Conversation](templates/conversation.md)   | From intake                                           |
| `done.md`          | What was actually implemented and proved?            | [Journal](templates/done.md)                | Only when implementation starts                       |

For a small fully specified feature, omit clarification and the ADR; record why in the plan/handoff.
Remove links to omitted files. Refer to a future `done.md` as code text until it exists.
Template sibling links resolve within the template set; check them again after copying.

## Context: requirements and evidence

Describe the problem, beneficiaries, user stories, functional/non-functional requirements, non-goals
and stable `AC-01` criteria. Preserve supplied wording and label proposed criteria. Map phases if needed.
Keep the source registry here. Link domain definitions in the data model or an existing glossary.
Add a journey diagram when it clarifies the behavior, following [diagram guidance](diagrams.md).

## Clarification: facts and decisions

Compare source claims with implemented behavior, using [evidence labels](asking-questions.md#checkpoint-2-after-investigation).
Record relevant code paths, readers/writers, shared consumers, owners, missing M items, D decisions,
R risks and AC coverage. Explain the scope and downstream effect of a change to shared behavior.
Assign unresolved questions to a real role; keep decisions explicitly proposed until resolved.

## Plan: execution and proof

Group work as **A** (can proceed), **B** (reversible provisional default, explicitly stated), or
**C** (requires an answer/permission). Link every blocker to its clarification item, or inline it
for a small feature. Each step names ACs, paths, prerequisites, parallel peers, difficulty 1–5 with reasoning, preferred
model tier/reasoning, minimal delegate context, dependency wave, observable completion, step verification
assignment, browser/E2E applicability and review focus. Use [model selection](model-selection.md) and
[delegation](subagents.md) when assigning executors and verifiers.

Design independently executable steps wherever feasible, with explicit input/output contracts. Mark
which exact step IDs can run in parallel and why; respect shared files, test data and environments as
well as dependencies. Keep genuinely coupled work together. Use waves to express ordering and file
ownership. Steps editing the same file run sequentially. Prefer a subagent for each step within
[delegation rules](subagents.md), with only the context that step needs.

Plan a different verifier after each executable step when possible. Specify its focused E2E journey
and expected observation, or the reason E2E must wait for an integration dependency/is not applicable.
End the plan with three separate assignments for automated tests, full code/ADR review and manual
verification of the integrated feature; state models, inputs, environments, proof and capability fallbacks.
Describe outcomes and contracts rather than writing speculative function bodies.
Include UI locales, accessibility, themes, mobile and client/server rendering and no-JS behavior where affected.
Choose tests by risk using [implementation guidance](implementation.md), preserving existing required checks.

## Decision records

Use an ADR only when the feature introduces a significant architectural decision with a real tradeoff:
for example, a new technical approach or package that changes core architecture, a major change in
how a capability is used, or a new testing/tracking strategy with broad consequences. Adding an
ordinary package, test or tracking event within established patterns does not automatically require
an ADR. Reuse an existing accepted decision if it already covers the choice; explain a borderline
omission in the plan rather than generating ceremonial records.

For an ADR-worthy choice, create the proposed ADR and ask the human for confirmation before dependent
implementation. Record the actual confirmation and date, or leave it proposed and its dependent steps
blocked. See [authorization](approvals.md) for this explicit decision gate.
Use the self-contained [ADR template](templates/ADR.md) unless the repository defines its own format.
No external decision-modeling skill is required.

A feature-specific proposal may use `ADR.md`. A project-wide decision belongs in the repository's
established ADR location; if none exists, use the next numbered `docs/adr/NNNN-slug.md` only when
needed, and link it from the feature. Record status and the actual decision-maker; never invent
retrospective acceptance. Follow existing replacement/supersession conventions. If none are defined,
preserve accepted records, add a superseding decision and cross-link them; do not erase decision
history. Update incoming links and affected canonical specs to make current guidance discoverable.

## Implementation journal ownership

Create `done.md` when implementation starts and update it throughout execution, not only after a step
finishes. Capture each implementation action or closely related inspection batch, what changed or was
learned, why, commands/checks and results, errors/fixes, delegation/integration, and remaining work by
plan step. The coordinator incorporates delegate activity and maintains a current resume checkpoint.
Do not apply the conversation log's materiality filter to this work journal; it must support continuation
without chat history. Keep verbose outputs in referenced artifacts and never store credentials.

## Document lifecycle

Draft proposals can be refined as evidence arrives. After agreement or implementation begins, retain
the agreed scope and record material deviations in conversation/journal with the relevant authorization.
Update canonical specs to describe resulting behavior; the existing project progress record, if any, owns project-wide completion and gates.
