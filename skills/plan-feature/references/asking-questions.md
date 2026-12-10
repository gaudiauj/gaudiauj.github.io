# Intake and clarification

## Checkpoint 1: Intake

Establish the goal, beneficiaries, scope, requested mode and any existing feature/issue identifier.
Use a provided issue or ticket identifier where available. For a clear local request without one, use
a labeled local identifier such as `feature-<descriptive-slug>`; this does not create or imply a remote issue.
Ask only if missing identity or intent would cause work on the wrong feature.

Search the supplied request, linked issues and change requests, canonical repository docs, code and tests
before asking. Consult other systems only when relevant and accessible. Figma, Jira, Confluence,
API specifications and browser access are not universal prerequisites.

Keep supplied acceptance criteria verbatim with stable IDs. If the goal is clear but criteria are
missing, propose measurable criteria labeled **Inference — proposed**, rather than claiming the
user supplied them. Confirm material business or security choices before dependent work.

## Checkpoint 2: After investigation

Separate statements into **Fact (user/source/repository)** with a citation, **Inference** with reasoning,
and **Open** with an owner. A source's statement and implemented behavior may conflict; retain both.

Assign missing information `M1`, decisions/conflicts `D1`, and risks `R1`. For each unresolved item,
record the owner, impact, affected ACs/steps, recommended option, any reversible default and what
would resolve it. Use [authorization rules](approvals.md) to distinguish a question from a true gate.

Ask concise, self-contained questions only about material gaps that inspection cannot resolve.
State the search already performed and why the answer changes the plan. Use the session's question
tool where available and stay within its question limits. Batch related questions; keep independent
work moving. An unanswered question or elapsed time is not approval.

## Checkpoint 3: Handoff

Report remaining items with owners and affected work. Ask only for answers needed to proceed;
a proposal with no material gaps needs no artificial approval question. For planning-only mode,
hand back the proposal without beginning implementation.

## Conversation log

Create `conversation.md` from [the template](templates/conversation.md) at intake. Record material
questions, answers, scope changes, permissions and external inputs when they happen, including
unanswered questions. Cite the affected file/section and M/D/R/AC IDs.

Append entries chronologically; correct a past entry with a new dated entry referencing it.
Maintain its timeline table. Log only exchanges actually observed; never reconstruct historical
approvals or attribute an agent's inference to the user. Keep routine checks in `done.md` once
implementation starts. Store references rather than secrets, private payloads or unnecessary personal data.
