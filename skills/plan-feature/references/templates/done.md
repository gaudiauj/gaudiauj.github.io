# {{FEATURE-ID}} — Implementation journal

Created when implementation starts. Records actual work against [the plan](plan.md), not planned success.
Append entries as work and verification occur. Log scope/permission exchanges in [conversation](conversation.md).

## Summary

| Step         | Wave / difficulty | Executor                            | Status                                     | ACs / evidence     |
| ------------ | ----------------- | ----------------------------------- | ------------------------------------------ | ------------------ |
| {{ID/title}} | {{wave / 1–5}}    | {{main session or actual delegate}} | {{not started / partial / blocked / done}} | {{IDs/references}} |

## Setup

- **Baseline / branch:** {{actual commit and branch}}.
- **Authorization:** {{scope and observed reference; unresolved gates}}.
- **Environment:** {{relevant tool versions, disposable test setup; no credentials}}.
- **Checks actually run:** {{commands, results, date; or none yet}}.

## Step {{N}} — {{Plan title}}

- **Status / executor / wave:** {{actual values}}.
- **What:** {{paths changed and resulting behavior, dependencies/config if applicable}}.
- **Why:** {{responsible pattern/decision, rejected alternative if material, AC/D/ADR reference}}.
- **Deviations:** {{none, or dated change, rationale, permission covering it / unresolved gate}}.
- **Checks run:** {{exact commands and results; unavailable checks explicitly pending}}.
- **Browser evidence:** {{pass/fail with observation, app mode, locale/theme/device where relevant;
  or not applicable with reason; unavailable is not a pass}}.
- **Failures and fixes:** {{observed failure → cause → fix → recheck result, or none}}.
- **Review:** {{reviewer, reviewed diff/revision, confirmed findings and resolutions; main-session
  review explicitly identified if no independent reviewer}}.
- **Open:** {{remaining item and owner, or none}}.

## Combined verification

{{Checks after combining dependent steps, if needed; actual outcomes and integration fixes.}}

## Final AC evidence

| AC    | Step / result                   | Evidence                                     | Missing proof / owner |
| ----- | ------------------------------- | -------------------------------------------- | --------------------- |
| AC-01 | {{step; pass / fail / pending}} | {{test, browser observation, path/revision}} | {{gap or none}}       |

## Final review and decision conformance

- **Scope / reviewer:** {{complete feature diff, actual reviewer}}.
- **Material findings:** {{none supported within reviewed scope, or impact/evidence/resolution}}.
- **ADR conformance:** {{applicable decision and supporting code/test, or no applicable ADR}}.
- **Limitations:** {{unavailable browser, independent review, rendering, deployment or other proof}}.

## Handoff

{{Outcome, remaining blocked steps/owners, material risks and deviations. Link updated canonical specs
and the existing project progress record, if any using the actual destination-relative paths. Record deployment status only if observed.}}
