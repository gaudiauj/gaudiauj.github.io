# {{FEATURE-ID}} — Implementation journal

Created when implementation starts. Records actual work against [the plan](plan.md), not planned success.
Append activity as implementation actions and verification occur, not just at step completion. Capture
inspections, edits, commands, delegation, integration, failures and fixes with what/why/results and
what remains. Related read-only inspections may be grouped with their paths and conclusions; do not
replace the activity record with a retrospective summary. Log material scope/permission exchanges in
[conversation](conversation.md). The coordinator maintains this shared journal from delegate reports.

## Summary

| Step         | Wave / difficulty | Executor                            | Status                                     | ACs / evidence     |
| ------------ | ----------------- | ----------------------------------- | ------------------------------------------ | ------------------ |
| {{ID/title}} | {{wave / 1–5}}    | {{main session or actual delegate}} | {{not started / partial / blocked / done}} | {{IDs/references}} |

## Setup

- **Baseline / branch:** {{actual commit and branch}}.
- **Authorization:** {{scope and observed reference; unresolved gates}}.
- **Environment:** {{relevant tool versions, disposable test setup; no credentials}}.
- **Checks actually run:** {{commands, results, date; or none yet}}.

## Activity log

| Time / actor / model | Plan step / action | What happened and why | Evidence / result | Remaining work / next action |
| --- | --- | --- | --- | --- |
| {{timestamp; actual executor/model or unknown}} | {{step ID; inspection/edit/command/dispatch/integration/check/fix}} | {{paths or exact command; purpose and observation/change}} | {{output summary, artifact/diff/state reference; pass/fail/pending/unavailable}} | {{next action, prerequisite, owner}} |

{{Append as work happens. Keep relevant commands and failures even when a later attempt succeeds.
Link verbose outputs instead of copying them; never store credentials or private payloads.}}

## Step {{N}} — {{Plan title}}

- **Status / executor / wave:** {{actual values}}.
- **Model / reasoning:** {{preferred tier, actual supported model/setting if known, fallback/escalation and reason}}.
- **Input / integrated state:** {{prerequisite outputs, base revision, returned diff and integrated snapshot}}.
- **What:** {{paths changed and resulting behavior, dependencies/config if applicable}}.
- **Why:** {{responsible pattern/decision, rejected alternative if material, AC/D/ADR reference}}.
- **Deviations:** {{none, or dated change, rationale, permission covering it / unresolved gate}}.
- **Checks run:** {{exact commands and results; unavailable checks explicitly pending}}.
- **Step verifier:** {{different agent/model or coordinator fallback; scope and exact verified state}}.
- **Focused E2E evidence:** {{journey/commands, expected versus observed, result; if deferred, missing dependency and scheduled integration step}}.
- **Browser evidence:** {{pass/fail with observation, app mode, locale/theme/device where relevant;
  or not applicable with reason; unavailable is not a pass}}.
- **Failures and fixes:** {{observed failure → cause → fix → recheck result, or none}}.
- **Review:** {{reviewer, reviewed diff/revision, confirmed findings and resolutions; main-session
  review explicitly identified if no independent reviewer}}.
- **Open:** {{remaining item and owner, or none}}.

## Combined verification

{{Checks after combining dependent steps, if needed; actual outcomes and integration fixes.}}

## Final verification roles

| Role | Actual executor / model | Verified state | Actions / evidence | Result / limits / remaining owner |
| --- | --- | --- | --- | --- |
| Automated test runner | {{agent or coordinator fallback; actual model if known}} | {{revision/diff snapshot}} | {{commands, feature/required suite results}} | {{pass/fail/unavailable; gap and owner}} |
| Full code / ADR reviewer | {{distinct agent or self-review fallback; model}} | {{same state}} | {{complete diff scope; applicable ADRs, conformance and defect report}} | {{findings/resolution; limits}} |
| Manual verifier | {{distinct agent or coordinator fallback; model}} | {{same state}} | {{real interface actions and expected/observed results}} | {{pass/fail/unavailable/not applicable with reason; access gaps}} |

{{After fixes, record the amended state and rerun affected checks. Preserve earlier findings/results
as history; identify which evidence applies to the final state. Do not equate automated proof with
manual observations or self-review with an independent reviewer.}}

## Final AC evidence

| AC    | Step / result                   | Evidence                                     | Missing proof / owner |
| ----- | ------------------------------- | -------------------------------------------- | --------------------- |
| AC-01 | {{step; pass / fail / pending}} | {{test, browser observation, path/revision}} | {{gap or none}}       |

## Final review and decision conformance

- **Scope / reviewer:** {{complete feature diff, actual reviewer}}.
- **Material findings:** {{none supported within reviewed scope, or impact/evidence/resolution}}.
- **ADR conformance:** {{applicable decision and supporting code/test, or no applicable ADR}}.
- **Limitations:** {{unavailable browser, independent review, rendering, deployment or other proof}}.

## Resume checkpoint

- **Current state:** {{branch/revision or working diff including untracked files; relevant environment state}}.
- **Completed:** {{plan step IDs and valid evidence}}.
- **In progress:** {{step ID, exact last action, partial changes, active delegate if any}}.
- **Remaining:** {{step IDs and outstanding verification; compare directly with plan.md}}.
- **Blocked:** {{question/ADR/access ID, owner, required answer or confirmation}}.
- **Next safe action:** {{concrete command or task, prerequisites, safe test-data setup}}.

{{Refresh after work and before handoff/interruption. Enough detail to resume without chat history;
reference necessary setup paths, never credentials.}}

## Handoff

{{Outcome, remaining blocked steps/owners, material risks and deviations. Link updated canonical specs
and the existing project progress record, if any, using the actual destination-relative paths. Record deployment status only if observed.}}
