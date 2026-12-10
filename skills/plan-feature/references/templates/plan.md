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
Prefer subagents for ready independent steps within session permissions and concurrency limits.
Shared files, contracts, fixtures or resettable resources can require serialization even within one wave.}}

| Wave | Steps / difficulty / preferred model tier | Owned paths and resources | Prerequisites | Parallel peers / reason |
| --- | --- | --- | --- | --- |
| 1 | {{step IDs; 1–5; capability/reasoning}} | {{file ownership, fixtures, environments}} | {{step IDs / none}} | {{exact step IDs, or none and why}} |

## Step {{N}} — {{Outcome}}

- **Goal:** {{behavior or state to obtain}}.
- **Covers:** {{AC IDs}}.
- **Touches:** {{EDIT existing paths / NEW proposed paths}}.
- **Dependencies / blockers:** {{step IDs; M/D IDs or none}}.
- **Readiness / difficulty / wave:** {{A/B/C}} / {{1–5}} / {{wave}}.
- **Difficulty rationale:** {{why this is 1–5; ambiguity, boundaries, failure impact}}.
- **Executor / preferred model:** {{implementation subagent; capability tier and reasoning; fallback if unavailable}}.
- **Parallel with:** {{exact ready step IDs and why writes/contracts/resources are independent, or none and why}}.
- **Inputs / outputs:** {{required prerequisite artifacts/contracts and what this step supplies to dependents}}.
- **Done when:** {{observable completion criteria}}.
- **Verify:** {{actual repository command/test level and the material failure it catches}}.
- **Browser check:** {{observable outcome/evidence, or not applicable with reason}}.
- **Review focus:** {{changed contract, consumers, security/data invariants; applicable accepted ADRs}}.

### Minimal implementation subagent brief

{{Provide the goal/ACs, exact relevant context/spec/ADR sections and code paths, inputs/contracts,
allowed write paths, applicable repository rules, safe environment constraints, checks and required
returned evidence. Avoid full chat history or the whole project document set. Preserve essential
security and shared-consumer context. A fresh agent may inspect adjacent code when needed.}}

### Step verification assignment

- **Verifier / model:** {{different subagent when feasible; independently assessed tier/reasoning; fallback}}.
- **State / prerequisites:** {{integrated step state, runnable entry point, safe fixtures and required setup}}.
- **Focused E2E:** {{journey, steps and expected observations through the actual browser/API/CLI/native entry point}}.
- **If E2E cannot run yet:** {{missing dependency, lower-level proof now, integration step that will run it; or not applicable with reason}}.
- **Returned evidence:** {{exact state, commands/observations, pass/fail/unavailable/not applicable, ACs, defects and limits}}.

## Verification and UI requirements

| Risk / AC   | Proof method / command                                            | Why this level is sufficient  |
| ----------- | ----------------------------------------------------------------- | ----------------------------- |
| {{risk/AC}} | {{repository unit / integration / end-to-end / static check}} | {{failure caught / boundary}} |

{{For UI changes: labels in the actual locale resources, supported themes, mobile/desktop, keyboard/focus,
applicable rendering/no-JS behavior, relevant SEO. Use applicable source designs or repository tokens.}}
{{New E2E: vital outcome, boundary crossed, failure caught and why lower levels are insufficient;
or no new E2E needed with reason. Preserve existing required smoke checks.}}
{{For schema changes: additive rollout, compatibility, migration verification and rollback/restore implications.}}

## Final verification assignments

{{After all steps are integrated, capture a common revision or working-diff snapshot including new
files. Assign three distinct subagents when available/permitted; run sequentially if slots or shared
resources require it. Specify the actual fallback when a role cannot run.}}

| Role | Model tier / reasoning and rationale | Minimal context and scope | Commands / journeys and expected evidence | Environment / dependencies / fallback |
| --- | --- | --- | --- | --- |
| Automated test runner | {{tier for test complexity}} | {{ACs, test config, changed boundaries, safe fixtures}} | {{feature tests and required suite; commands/results}} | {{integrated state; isolated data; fallback}} |
| Full code / ADR reviewer | {{tier suitable for hardest changed contracts}} | {{entire diff incl. new files; relevant code; context/plan; applicable project/feature ADRs}} | {{read-only defect and ADR-conformance report with paths/evidence}} | {{same state; fallback if no independent reviewer}} |
| Manual verifier | {{tier for journey complexity}} | {{ACs, user journeys, actual interface, safe accounts}} | {{manual actions and expected observations; distinct from automated proof}} | {{runnable interface; compatible resources; access gaps/fallback}} |

{{Fix confirmed findings, capture the amended state and rerun affected proof. Earlier-state evidence
cannot establish later edits. Unavailable manual or independent evidence must remain visible.}}

## Final verification and definition of done

- [ ] Each in-scope AC has a step and actual proof; blocked ACs keep the feature incomplete.
- [ ] Applicable repository lint/type/build and risk-based tests pass; docs and links are synchronized.
- [ ] Browser-observable ACs have evidence; others have a reason for non-applicability.
- [ ] Step E2E checks ran when feasible; deferred checks ran at their integration step or remain explicitly pending.
- [ ] Separate final automated tests, full code/ADR review and manual verification have results, actual executors and state references; unavailable proof is explicit.
- [ ] Step and combined diff reviews are complete; confirmed material findings are resolved.
- [ ] New significant architectural ADRs have human confirmation before dependent work; applicable accepted project/feature decisions were checked against code/tests.
- [ ] `done.md`, created when implementation starts, records actual work, deviations and checks.
- [ ] Canonical specs and the existing project progress record, if any, reflect resulting behavior and remaining gates.

## Later work

{{Explicitly deferred scope and owner; link an existing issue when available.}}
