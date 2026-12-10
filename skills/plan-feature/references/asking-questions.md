# Intake and clarification

## Checkpoint 1: Intake

Establish the goal, beneficiaries, scope, requested mode and any existing feature/issue identifier.
Use a provided issue or ticket identifier where available. For a clear local request without one, use
a labeled local identifier such as `feature-<descriptive-slug>`; this does not create or imply a remote issue.
Ask only if missing identity or intent would cause work on the wrong feature.

Resolve questions in this order:

1. Read the initial prompt and relevant documentation: supplied designs (such as Figma), knowledge-base
   pages (such as Confluence), linked issues, canonical specifications and accepted ADRs. Use connected
   sources when supplied or relevant and accessible; no particular service is mandatory.
2. If the documentation does not answer the question, inspect the responsible code and existing tests.
   Distinguish observed implementation from intended behavior if they disagree.
3. If the answer is still missing, write the question and search evidence in `clarification.md` and ask
   the human. Do not leave an unanswered question only in a document or invent its answer.

Unavailable documentation is an evidence gap, not proof it contains no answer. Record access limits,
inspect code where possible, then ask for the specific information still needed. This research order
applies to questions discovered later in planning and implementation as well as intake.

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

Before asking the human, create or update `clarification.md` from [the template](templates/clarification.md).
Include question ID, documentation and code locations checked, what each established or left unknown,
owner, impact, affected steps and the exact answer needed. A resolved item retains the human's answer
and its source/status; update context, plan or ADR where that answer changes the work.

## Conversation log

Create `conversation.md` from [the template](templates/conversation.md) at intake. Record material
questions, answers, scope changes, permissions and external inputs when they happen, including
unanswered questions. Include information that materially changes context, requirements, the plan,
clarification, an ADR or implementation. Omit acknowledgements, routine progress chatter and repeated
facts with no decision impact. Cite the affected file/section and M/D/R/AC IDs and explain the impact.

Append entries chronologically; correct a past entry with a new dated entry referencing it.
Maintain its timeline table. Log only exchanges actually observed; never reconstruct historical
approvals or attribute an agent's inference to the user. Keep routine checks in `done.md` once
implementation starts. Store references rather than secrets, private payloads or unnecessary personal data.
