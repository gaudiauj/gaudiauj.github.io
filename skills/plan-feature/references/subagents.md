# Delegation and focused context

Prefer one implementation subagent per independently executable step, followed by a different subagent
for step verification where feasible. When this workflow is requested, use delegation if available and
permitted by the session; do not ask for a redundant blanket permission. Governing restrictions still
apply. If delegation is unavailable or prohibited, the coordinating agent performs the work and records
that fallback; never present a self-review as an independent review.

## Divide work before dispatch

Make steps independently implementable and verifiable as far as the real architecture allows. Each
step owns a coherent outcome, clear inputs/outputs and bounded file writes. Identify prerequisites,
shared contracts, fixtures, databases and environments as well as file ownership. Do not split tightly
coupled edits into artificial tasks solely to increase parallelism. Establish shared contracts in an
earlier step when that genuinely unblocks independent consumers; otherwise keep coupled work together.

Explicitly mark parallel peers and dependency waves in `plan.md`. Parallel steps must have satisfied
prerequisites, disjoint writes and compatible resource usage. Do not parallelize writers to the same
file or tests resetting the same database. Run same-file work sequentially or use isolated checkouts
with deliberate integration. Respect concurrency limits; serialize ready assignments when needed.

## Minimal task brief

Start a fresh/minimal-context agent when the tool supports it. Avoid forwarding the full conversation,
all feature documents or unrelated files. Supply only:

1. Step ID, outcome, ACs and measurable completion conditions.
2. Applicable repository instructions and relevant accepted ADR sections.
3. Necessary context/spec/source excerpts or exact file/section references and relevant code paths.
4. Inputs, prerequisite outputs, contracts/invariants and shared consumers that must remain compatible.
5. Allowed write paths, forbidden side effects, environment/test-data constraints and integration rules.
6. Difficulty, selected supported model/reasoning, checks and expected returned evidence.

A small brief must not omit governing instructions, trust boundaries or essential contracts. The delegate
may read adjacent code needed to understand those contracts; an owned write scope is not a ban on necessary
inspection. If the tool forces inherited history, state that limitation instead of claiming isolation.

Each delegate returns status, actual model if known, changed paths/diff, what and why, commands and results,
AC evidence, failures, open items and activity entries for `done.md`. Send material blockers and completed
actions promptly when messaging is available. The coordinator alone updates shared plan/conversation/journal
files, incorporating returned activity before dependents start; this avoids concurrent log writes.

## Verify each step

After integrating a step, prefer a different verification subagent with its ACs, prerequisites, expected
outcome, runnable entry point, relevant test commands, safe fixtures and the exact code state to verify.
The verifier checks behavior independently rather than trusting the implementer's summary. It should
run a focused E2E journey when the outcome is reachable. For a CLI/API/native/library project, use its
actual end-to-end entry point rather than requiring a browser.

Do not invent an E2E result for a step that cannot yet run independently. Record the missing dependency,
run the useful lower-level proof, and schedule the E2E at the first integration step that makes it possible.
For documentation or non-executable changes, record why E2E is not applicable and use appropriate checks.
If tooling/access is unavailable, record **Unavailable**, a fallback and the remaining proof gap.
Verification agents do not modify product code; return failures for an implementation agent to fix.

## Final three assignments

After all implementation steps are integrated, capture a common code revision or working-diff snapshot,
including new files. Assign three distinct subagents (or three sequential assignments if slots are limited):

| Role | Brief and expected evidence |
| --- | --- |
| Automated test runner | Plan ACs, actual required commands, integration setup and safe test resources; run the feature checks and required repository suite, report exact results |
| Full code and ADR reviewer | Full feature diff, relevant code/consumers, context/plan, applicable project and feature ADRs with statuses; report defects and decision conformance with evidence |
| Manual verifier | User journeys, acceptance expectations, runnable app/interface and safe accounts/fixtures; exercise the real interface separately from automated tests and report observations |

The full code reviewer is read-only. Test and manual agents may operate disposable test resources within
scope but must not change product code or shared feature logs. They may run in parallel only with isolated
or compatible environments, test data and code state. Otherwise serialize them. If manual access is
unavailable, record the missing access and any lower-level fallback; do not call an automated test a manual pass.

Inspect every returned result. Fix confirmed defects, integrate fixes and rerun checks/reviews affected
by the changed state. Evidence from an earlier snapshot is not a pass for later edits. Record each role's
actual executor, model, reviewed state, result and limitations in `done.md`; missing required proof remains
visible at handoff. Three unavailable agents are not three successful independent checks.
