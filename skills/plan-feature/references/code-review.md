# Implementation review

Review each meaningful step diff against its ACs, contracts and invariants; then inspect the complete
feature diff for interactions between steps. Include untracked/new files. Identify the base revision
and reviewed revision or captured working diff so the review's scope is reproducible.

Use a dedicated read-only code-review subagent for the final complete diff when delegation is permitted
and available, separate from the automated test runner and manual verifier. Otherwise the coordinator
reviews and explicitly records the limitation. Follow [delegation rules](subagents.md).
Review can accompany independent checks when their environments and ownership do not conflict.

Report confirmed material defects introduced by the change: a failed AC, broken existing consumer,
data loss, unsafe migration, security/privacy regression or incorrect source/price/compatibility claim.
For each finding give file and line, triggering conditions, impact and supporting evidence. Separate
unverified concerns and evidence gaps from confirmed defects; omit stylistic preferences and speculative refactors.

Inspect applicable accepted project and feature ADRs, not just records created for this feature. Map
each relevant decision to code/tests and check for contradictions, unconfirmed new architectural choices,
missing proof or recorded exceptions. Identify the ADR and exact requirement in every conformance finding.
If no material finding is supported, report **No major issues found** with the actual review scope.
This is not a claim that unperformed tests passed.

Resolve confirmed findings within scope, rerun affected checks and review the amended diff. Keep
unresolved material findings open in `done.md`. Record the reviewer, evidence and final AC/ADR coverage;
report unavailable independent review or browser verification at handoff.
