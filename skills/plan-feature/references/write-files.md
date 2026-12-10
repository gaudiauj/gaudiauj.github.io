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
for a small feature. Each step names ACs, paths, dependencies, difficulty 1–5, dependency wave,
observable completion, verification, browser applicability and review focus.

Use waves to express dependencies and file ownership. Steps editing the same file run sequentially.
Waves do not authorize subagents; see [delegation rules](subagents.md).
Describe outcomes and contracts rather than writing speculative function bodies.
Include UI locales, accessibility, themes, mobile and client/server rendering and no-JS behavior where affected.
Choose tests by risk using [implementation guidance](implementation.md), preserving existing required checks.

## Decision records

Use an ADR only for a choice that is hard to reverse, surprising without context and the result of
a real tradeoff. An integration or dependency deserves inspection but does not automatically require an ADR.
Use the self-contained [ADR template](templates/ADR.md) unless the repository defines its own format.
No external decision-modeling skill is required.

A feature-specific proposal may use `ADR.md`. A project-wide decision belongs in the repository's
established ADR location; if none exists, use the next numbered `docs/adr/NNNN-slug.md` only when
needed, and link it from the feature. Record status and the actual decision-maker; never invent
retrospective acceptance. Follow existing replacement/supersession conventions. If none are defined,
preserve accepted records, add a superseding decision and cross-link them; do not erase decision
history. Update incoming links and affected canonical specs to make current guidance discoverable.

## Document lifecycle

Draft proposals can be refined as evidence arrives. After agreement or implementation begins, retain
the agreed scope and record material deviations in conversation/journal with the relevant authorization.
Update canonical specs to describe resulting behavior; the existing project progress record, if any, owns project-wide completion and gates.
