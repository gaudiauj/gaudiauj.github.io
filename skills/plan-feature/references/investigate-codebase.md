# Step 2 — Trace current behavior

Start with `rg`/`rg --files` and read the responsible code before proposing a change.

For each affected behavior, trace the applicable layers; omit layers the project does not have:

- Entry points: routes, request parameters, commands, events, jobs or UI actions, and their handlers.
- Readers, writers, validation, authorization and trust boundaries between clients, servers or services.
- Domain contracts, persistence queries, migrations, constraints, transactions and data provenance.
- Source adapters, background work, scheduling, retries, idempotency, concurrency and manual override ownership where present.
- Shared consumers, supported locale dictionaries, theme tokens, accessibility, SEO and error/empty states where affected.
- Existing unit, integration and end-to-end coverage, fixtures and CI checks.

Identify existing behavior that already satisfies a requirement. Extend the responsible layer or
installed tool before introducing a helper, dependency or alternative architecture. Record concrete
paths and symbols as repository facts; label proposed paths **NEW**, existing ones **EDIT**.

Done when every planned behavior has an owner, its relevant readers/writers and invariants are
understood, and the proposed change accounts for affected consumers. Keep the trace in clarification
or, for a small feature, in the plan. Do not copy entire source files into the proposal.
