# Step 5 — Handoff

Lead with the result and link the feature folder's context and plan. State:

1. What changed, why, and which optional documents were omitted.
2. Material open questions/decisions with IDs, owners and affected steps; recommendation where useful.
3. What can proceed under existing authorization, what uses a reversible default, and what is blocked.
4. Checks actually performed, results, material limitations and remaining risk.

For **planning-only** mode, finish with the proposal ready for review. Ask for a decision only where
one is needed; do not start implementation.

For **authorized implementation**, continue unblocked steps using [implementation guidance](implementation.md).
At final handoff, report AC coverage with evidence, material deviations, unresolved findings and deployment
status only if observed. Include the separate automated-test, full code/ADR-review and manual-verification
results, identifying unavailable evidence and actual executors. Link `done.md` with its remaining-work
checkpoint so another engineer can resume. Update affected canonical specs and the existing project progress record, if any.
Keep the response concise; the feature documents carry the detail. A feature blocked by permission
is incomplete, even if its independent steps are done.
