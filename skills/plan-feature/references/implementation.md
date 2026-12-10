# Execute an authorized feature plan

Read context, plan, applicable clarification/ADRs and the actual authorization before changing code.
Recheck the current revision and responsible modules: a proposal may have gone stale.
Create `done.md` from [the journal template](templates/done.md) when implementation begins.

## Difficulty and dependency waves

Use the difficulty scale and model mapping in [model selection](model-selection.md). Before dispatch,
check each step's prerequisites, readiness, parallel peers, owned paths, minimal context and selected
available model. Follow [delegation and verification assignments](subagents.md).

Execute prerequisite steps before dependents. Group A proceeds; group B uses only the explicitly
recorded reversible default; group C waits for resolution, including confirmation of a new major ADR.
Prefer one subagent per step and run ready independent steps in parallel within tool/resource limits.
Do not force concurrency across shared writes or shared test resets. Use the coordinating agent as an
explicitly recorded fallback when agents or model selection are unavailable.

For each step:

1. Dispatch the bounded implementation brief and record executor/model, start state and activity.
2. Inspect and integrate its returned diff and result; record changes, reasons and deviations.
3. Assign a different verifier the focused E2E outcome where feasible. Record pass, fail, unavailable
   or not applicable with evidence. A journey blocked on later integration remains pending until then;
   run useful lower-level checks now without pretending they prove that journey.
4. Fix confirmed failures, rerun affected proof, update remaining work and unblock eligible dependents.

Keep `done.md` current after actions and delegate reports, not merely at the end of this loop.

Reuse existing behavior and extend its owner. Validate at trust boundaries, preserve manual overrides
and provenance, and keep source permissions and applicable client/server or service boundaries intact. Do not bypass
tests or data safety to simplify a change. Isolate a suspected framework or dependency issue with a minimal
reproduction and record it in the project’s existing issue/findings location. Publishing a package or
deploying a release requires authorization covering that action.

## Verification

Select the smallest proof that catches the material failure:

- Domain/query/money/validation behavior: focused unit tests using the repository’s actual runner.
- Persistence constraints, transactions, idempotence, overrides and matching: integration tests against the actual storage/service boundary.
- Critical cross-boundary user journeys, rendering modes, supported locales and accessibility: existing end-to-end/accessibility tooling where applicable.
- Documentation-only edits: links, anchors, template completeness and consistency; no new application tests.

Use scripts in the project’s manifests/build configuration and existing CI workflow. Preserve required health, rendering and
deployment smoke checks. Add E2E coverage when it protects a vital outcome lower levels cannot prove;
state that outcome and boundary in the plan. Do not add tests that merely repeat a trivial implementation.
Run affected checks, then required combined checks. Repeat broader checks only after changes/failures
justify it. Record commands actually run, their results and missing prerequisites.

Use dedicated disposable test databases/accounts/resources according to the repository's safeguards.
Check the target before running resets, migrations or destructive test setup. Never run these tests
against application or production data. Protect migration compatibility, rollout, rollback and
restore safety according to the project's deployment instructions; an irreversible migration needs
an explicit recovery plan and any required authorization before execution.

For non-browser projects, verify the actual interface: command output and exit status, API contracts,
service events, native UI or library consumers as applicable. Mark browser proof not applicable with
a reason; do not introduce a browser requirement for a backend, CLI, library or native application.

## Browser verification

For browser-observable changes, inspect the affected outcome in a real browser or the relevant
browser end-to-end journey. Check relevant locales, themes, mobile/desktop, keyboard, network/error behavior
and applicable client/server rendering behavior. Existing approved designs or repository tokens provide the visual reference.
When labels change, locate the actual translation resources and verify parity across supported
locales. Run extraction/compilation only if the project actually uses such a pipeline.

Associate final browser proof with each applicable AC. Group overlapping checks rather than creating
redundant journeys for every small step. Mark backend/config/docs-only steps **not applicable** with a
reason. If the browser or environment is unavailable, state the missing proof and do not claim a pass.
Distinguish lab accessibility/performance observations from certification or field p75 measurements.

## Final verification assignments

After implementation and integration, capture one code state including new files. Use three distinct
subagents when possible, following [the final assignment contract](subagents.md#final-three-assignments):

1. Run automated feature tests and required repository checks.
2. Review the complete feature diff and verify compliance with applicable project and feature ADRs.
3. Manually exercise the actual interface against the user journeys and ACs when access permits.

These roles are separate from step checks. Run them in parallel only when state, environments and data
are compatible; otherwise serialize. Record each executor/model, exact state, commands/observations,
AC/ADR coverage, findings and limits. If a capability is unavailable, perform the viable fallback and
leave the missing independent/manual proof visible. Never report three checks passed merely because
the same agent reran one check. Fix confirmed defects and repeat only proof invalidated by the fixes.

## Review, failures and deviations

Use [code review guidance](code-review.md) for step changes and the final combined diff. Fix confirmed
material defects, rerun affected checks and record the result. If failures recur, investigate the cause
and environment instead of blindly rerunning; ask only for a dependency the agent cannot resolve.

Keep the agreed scope as the baseline. Log material deviations, reasoning and whether existing permission
covers them; obtain any genuinely required decision before dependent work. Amend the plan with a dated
change reference rather than silently rewriting agreement. Record observed exchanges in conversation,
implementation/results in `done.md`, and update canonical specs plus the existing project progress record, if any, to reflect reality.

Done means all in-scope ACs have evidence, applicable checks and reviews are complete, material findings
are resolved and remaining gates are reported. Do not label a partially blocked feature complete.
