# {{FEATURE-ID}} — Implementation plan

**Status:** {{Proposed / Agreed / In progress}} · **Date:** {{YYYY-MM-DD}} · **Baseline:** {{commit}}

Implements [context](context.md). {{Link clarification/ADR only when created.}}

## Authorization and gates

- Requested mode: {{planning only / plan and implement}}.
- Existing authorization: {{scope and actual user/instruction reference}}.
- Required unresolved decisions: {{ID, concrete proposal, owner, reason permission is needed; or none}}.
- Optional documents omitted: {{which and why}}.

## Approach and current behavior

{{Existing owner/pattern to extend, inspected contracts and consumers, smallest correct change.
For small features without clarification, include material evidence and any inline M/D/R items here.}}

## Readiness

| Group           | Steps             | Reason / referenced item                                   |
| --------------- | ----------------- | ---------------------------------------------------------- |
| A — can proceed | {{steps}}         | {{requirements and permission sufficient}}                 |
| B — provisional | {{steps or none}} | {{explicit reversible default, owner and reversal impact}} |
| C — blocked     | {{steps or none}} | {{M/D ID, required answer/permission and owner}}           |

## Dependencies and waves

{{Dependency diagram if useful. Steps in the same wave have no mutual dependency or shared file writes.
Waves express ordering; execute sequentially unless delegation is separately authorized.}}

| Wave | Steps / difficulty           | Owned paths        | Prerequisites / possible parallelism |
| ---- | ---------------------------- | ------------------ | ------------------------------------ |
| 1    | {{step IDs; difficulty 1–5}} | {{file ownership}} | {{dependencies / none}}              |

## Step {{N}} — {{Outcome}}

- **Goal:** {{behavior or state to obtain}}.
- **Covers:** {{AC IDs}}.
- **Touches:** {{EDIT existing paths / NEW proposed paths}}.
- **Dependencies / blockers:** {{step IDs; M/D IDs or none}}.
- **Readiness / difficulty / wave:** {{A/B/C}} / {{1–5}} / {{wave}}.
- **Parallel with:** {{disjoint steps if separately authorized, otherwise none}}.
- **Done when:** {{observable completion criteria}}.
- **Verify:** {{actual repository command/test level and the material failure it catches}}.
- **Browser check:** {{observable outcome/evidence, or not applicable with reason}}.
- **Review focus:** {{changed contract, consumers, security/data invariants}}.

## Verification and UI requirements

| Risk / AC   | Proof method / command                                            | Why this level is sufficient  |
| ----------- | ----------------------------------------------------------------- | ----------------------------- |
| {{risk/AC}} | {{repository unit / integration / end-to-end / static check}} | {{failure caught / boundary}} |

{{For UI changes: labels in the actual locale resources, supported themes, mobile/desktop, keyboard/focus,
applicable rendering/no-JS behavior, relevant SEO. Use applicable source designs or repository tokens.}}
{{New E2E: vital outcome, boundary crossed, failure caught and why lower levels are insufficient;
or no new E2E needed with reason. Preserve existing required smoke checks.}}
{{For schema changes: additive rollout, compatibility, migration verification and rollback/restore implications.}}

## Final verification and definition of done

- [ ] Each in-scope AC has a step and actual proof; blocked ACs keep the feature incomplete.
- [ ] Applicable repository lint/type/build and risk-based tests pass; docs and links are synchronized.
- [ ] Browser-observable ACs have evidence; others have a reason for non-applicability.
- [ ] Step and combined diff reviews are complete; confirmed material findings are resolved.
- [ ] Applicable ADR decisions are verified, or missing proof is explicitly reported.
- [ ] `done.md`, created when implementation starts, records actual work, deviations and checks.
- [ ] Canonical specs and the existing project progress record, if any, reflect resulting behavior and remaining gates.

## Later work

{{Explicitly deferred scope and owner; link an existing issue when available.}}
