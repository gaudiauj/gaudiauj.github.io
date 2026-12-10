---
name: plan-feature
description: Turn a software feature request into an evidence-based, reviewable proposal with acceptance criteria and an implementation plan. Use for feature planning or when a requested implementation needs a proposal first; continue implementation only within the user's authorization.
---

# Plan a feature

Prepare a proposal another engineer can review and implement without chat history.
This workflow is self-contained: it requires no other skills, particular framework,
external service or planning tool. Use the repository's existing conventions and available tools.

## Scope and intake

Establish the problem, beneficiaries, desired outcome, scope, non-goals, constraints,
supplied sources and any existing feature or issue identifier. Reuse an existing ID;
otherwise assign a descriptive local slug without creating a remote issue. Never use
path separators or `..` in a folder identifier.

Determine the requested mode from the user's instructions:

- **Planning only:** change feature documentation only. Leave application code,
  dependencies, external systems and Git history untouched; connected sources are read-only.
- **Plan and implement:** finish and review the proposal first, then continue unblocked
  implementation under existing authorization. Do not introduce a second blanket approval.

A planning request alone does not authorize implementation. If mode is unclear, prepare
the proposal while clarifying only the authorization needed for subsequent work.

Read applicable repository instructions, documentation indexes, relevant specifications,
existing decisions and progress records where they exist. Inspect build manifests, test
configuration and CI before selecting commands. Do not assume a language, runtime,
database, documentation layout, locale set or deployment process.

Search the request, supplied sources, repository docs, code and tests before asking questions.
Ask only about material gaps that inspection cannot resolve, explaining why the answer
changes the plan. Keep independent work moving while dependent work waits.

## Gather evidence

Read supplied requirements and relevant canonical specifications. Consult issues, designs,
API contracts and official documentation only when relevant and accessible. Tool access
and third-party reuse rights are separate facts; do not infer either from a supplied link.

Assign sources `S1`, `S2`, etc. In the proposal's source registry record exact URL or
repository path, title, version/revision where available, publication/update date if known,
read date, authority and access status: **Read**, **Partial** or **Unavailable**.
Describe access limits; a search snippet is not a full-source reading. Keep excerpts short
and attributable, and keep secrets and unnecessary personal data out of artifacts.

Distinguish **Fact** (with a user/source/code citation), **Inference** (with reasoning)
and **Open** (with an owner). Preserve conflicts between stated requirements and observed
behavior rather than silently selecting one. Label new requirements **Inference — proposed**.

## Trace current behavior

Search for and read the responsible code before proposing changes. Trace each affected
behavior from its entry point through readers, writers, contracts and shared consumers.
Inspect validation, authorization, trust boundaries, data constraints, errors and existing
tests. Include concurrency, retries, migrations, manual overrides, provenance, accessibility,
localization, themes, rendering and compatibility only where the feature affects them.

Record concrete paths and symbols as facts. Mark planned paths **EDIT** or **NEW**;
do not describe proposed symbols as existing. Identify invariants and downstream effects.
First check whether the required behavior already exists. Otherwise extend its responsible
owner, an existing pattern or installed/native capability before proposing new structure.
Choose the simplest complete change that fits the architecture without weakening safety.

Assign missing information `M1`, decisions/conflicts `D1`, and risks `R1`. For each unresolved
item record its owner, impact, affected acceptance criteria and steps, recommended option,
any reversible default and the evidence or decision needed to resolve it. Use a responsible
role when no individual owner is known; do not invent assignments or approvals.

## Write the proposal

Use the repository's established feature-document location and format. If none exists,
use `docs/features/<feature-id>/`. Check for an existing proposal before creating files;
do not overwrite unrelated work. Link canonical specifications rather than copying them.

Create these documents with the following content; no external templates are needed:

| Document | Content | When |
| --- | --- | --- |
| `context.md` | Problem, beneficiaries, scope/non-goals, requirements, stable acceptance criteria, source registry and links to canonical vocabulary/specs | Always |
| `plan.md` | Mode and authorization, baseline revision if available, current behavior, chosen approach, ordered steps, verification and completion conditions | Always |
| `conversation.md` | Chronological record of observed material questions, answers, scope changes, permissions and external inputs; link affected IDs/documents | From intake |
| `clarification.md` | Facts versus inferences, source conflicts, current behavior, consumers and unresolved M/D/R items | Material gaps, conflicts or cross-module scope; otherwise keep relevant details in the plan |
| Decision record | Status, decision-maker if known, context, options, chosen/proposed approach, consequences and links to evidence | A consequential, hard-to-reverse or surprising technical tradeoff; follow existing ADR conventions |
| `done.md` | Actual changes, commands/results, acceptance evidence, deviations and unresolved findings | Only when implementation starts |

Preserve supplied acceptance criteria verbatim and assign stable IDs such as `AC-01`.
If criteria are absent, propose measurable outcomes and label their inferred basis.
Keep targets distinct from measured results and proposed choices distinct from accepted ones.

Each implementation step must name:

- Outcome, covered AC IDs and owned **EDIT/NEW** paths.
- Prerequisites and unresolved M/D/R items.
- Readiness: **A** can proceed; **B** can use an explicitly stated reversible default;
  **C** needs an answer or permission. No default can substitute for required authorization.
- Difficulty from 1 (mechanical) to 5 (cross-system or sensitive), and dependency wave.
  Steps sharing file writes run sequentially; waves express ordering, not delegation permission.
- Observable completion, verification commands or methods, browser applicability and review focus.

Include applicable security, data, accessibility, compatibility and migration/rollback constraints.
For UI work, cover the repository's actual locales, themes, device sizes, keyboard behavior,
rendering and error states where affected. Select tests by the boundary and failure they protect.
Avoid speculative function bodies, dependencies and infrastructure.

Use a small inline Mermaid diagram only when it clarifies a journey, boundary, state or dependency.
Keep IDs and labels consistent with the prose, identify unknowns, and report static-only checking
if rendering is unavailable. Do not add a renderer dependency merely to illustrate a simple plan.

Record actual authorization and its source. Ask only for an unresolved material public, security,
data, billing or hard-to-reverse choice, or an explicit governing permission requirement.
Present the concrete proposal, alternatives, recommendation, affected steps and responsible owner.
Complete independent preparation first. An unresolved gate blocks its dependents, not all work;
an unanswered question or elapsed time never counts as approval.

## Review and handoff

Review and repair the proposal before implementation or handoff:

- Every requirement has an AC, an implementation step and a verification method, or an
  explicit blocker and owner. No inferred requirement is attributed to the user.
- Evidence is traceable, access limits honest, existing paths inspected and shared consumers covered.
- Dependencies, waves, readiness groups and permission gates agree; no automatic delegation,
  model changes, invented approvals or assumed external tooling remain.
- Links, anchors, tables, IDs and diagrams agree. Remove placeholders and links to omitted files.
  Explain optional document omissions briefly in the plan.
- Planned checks match repository configuration. Documentation-only work needs link and
  consistency checks plus applicable repository requirements, not new application tests.

For planning only, hand back links to the context and plan, material open items with owners,
what can proceed and what is blocked, and checks actually performed with limitations. Stop there.
Do not demand approval when no decision is needed.

## Continue authorized implementation

Recheck the current revision, proposal, responsible code and authorization before editing;
the plan may have gone stale. Create `done.md` now. Execute prerequisites before dependents:
A proceeds, B uses its recorded default, and C waits for resolution. This skill does not
authorize subagents, model overrides, commits, pushes or deployment on its own.

Reuse the responsible implementation layer and preserve trust-boundary validation, security,
concurrency, data safety and compatibility. Use disposable test data; never point destructive
tests at application or production databases. Follow repository rollout and rollback rules.

Run the smallest sufficient proof plus required repository checks: focused behavior tests,
integration tests for real data/transaction boundaries, and browser journeys for critical UI
boundaries when applicable. Inspect browser-observable outcomes in a real browser or existing
browser tests; report unavailable proof honestly. Do not install speculative test infrastructure.

Review meaningful step diffs and the combined change, including new files, against ACs and
invariants. Record the reviewed revision or diff scope. Fix confirmed material defects and
rerun affected checks. Investigate recurring failures instead of blindly rerunning them.

Keep agreed scope as the baseline. Log material deviations with reasons and authorization;
do not silently rewrite agreement or reconstruct historical exchanges. Update affected canonical
docs and existing progress records to reflect observed results. Record commands actually run,
their results, acceptance evidence and unresolved findings in `done.md`.

Completion requires evidence for every in-scope AC, required checks and review, and resolution
of material findings. A blocked feature remains incomplete. Finish with the result, links,
material deviations, unresolved gates, verification limits and deployment status only if observed.
