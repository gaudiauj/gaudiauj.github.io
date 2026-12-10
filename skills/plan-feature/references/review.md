# Step 4 — Review the proposal

Check and fix the following before handoff:

- Every supplied requirement has a stable AC; proposed criteria and scope additions are labeled.
- Each AC maps to a step and an appropriate verification method, or an explicit blocker and owner.
- Sources have read dates, revisions where available and honest access status. Facts, inferences and
  open items remain distinguishable; conflicting sources have an explicit decision record.
- Existing paths/symbols were inspected; proposed paths are labeled NEW. Shared readers/writers,
  consumers and trust boundaries are accounted for. The smallest fitting change is considered first.
- Every step has dependencies, A/B/C readiness, owned paths, difficulty, wave, observable completion,
  verification, browser applicability and review focus. Wave assignments respect dependencies and file ownership.
- Applicable locales, light/dark, keyboard/mobile, rendering modes, security, data rights, migration/rollback and
  SEO requirements are covered without claiming implementation or proof that has not happened.
- Permission gates cite a real unresolved constraint. Existing authorization is retained. ADRs are
  conditional; no dummy approvals, historical decisions or implementation journals are created.
- Links/anchors, AC/M/D/R IDs, diagrams and tables agree. Remove placeholders from actual proposals
  and links to omitted files; reusable templates intentionally retain placeholders.
- Commands and test levels match repository configuration. No assumed tracker, test runner, translation
  compilation, model override or mandatory delegation remains.

Use the smallest sufficient proof. For documentation-only changes, check links, template coverage
and consistency plus applicable repository checks. Code changes follow [implementation verification](implementation.md#verification).
Report unavailable review/rendering/browser evidence honestly; do not convert it into a pass.
