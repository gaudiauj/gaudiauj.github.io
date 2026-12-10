# Model selection

Assign every implementation step a difficulty from 1 to 5, with a short reason based on ambiguity,
number of boundaries, security/data exposure and failure impact. Use this score to select a suitable
subagent tier, not just as descriptive metadata. Do not inflate difficulty to compensate for a vague
brief; investigate first. A short change with major security implications can still be difficulty 5.

## Difficulty and model mapping

| Difficulty | Typical work | Preferred agent capability | Examples when available |
| --- | --- | --- | --- |
| 1 — very easy | Mechanical edit or copy with clear ownership and a precise check | Lightweight model, low reasoning | Haiku or Luna, low reasoning if supported |
| 2 — easy | Small bounded change following an established pattern | Lightweight model with enough reasoning for local behavior | Haiku or Luna, medium reasoning if supported |
| 3 — moderate | Several related modules, clear contracts, meaningful tests | Balanced coding model, medium/high reasoning | Sonnet or Sol, medium/high reasoning if supported |
| 4 — difficult | New integration or complex failure/concurrency behavior | Strong coding model, high reasoning | Sonnet or Sol, high reasoning if supported |
| 5 — hard | Cross-system, architecture, sensitive security/data or hard-to-reverse work | Strong model at very high reasoning | Sonnet with its supported high-effort setting, or Sol in xhigh mode |

Names are examples across providers, not fixed dependencies or promises of availability. Inspect the
session's actual model choices and supported reasoning settings. Choose the closest available tier;
never invent a model ID or pass unsupported settings. If overrides are disallowed or unsupported,
inherit the session model and record the limitation rather than blocking independent work or claiming
the preferred tier ran. Respect user-specified models and governing instructions.

For each step, put the preferred tier/reasoning in `plan.md`; resolve to an actual supported model at
dispatch and record it in `done.md`. If a lightweight agent cannot resolve the task, preserve its findings,
identify the concrete failure or ambiguity, and escalate the remaining work rather than retrying blindly.
Do not change models merely because a check failed; first distinguish a code defect from an environment failure.

Score verification assignments separately from implementation. A simple smoke check may use a lightweight
agent; security-sensitive tests, architectural review or ambiguous manual results need stronger reasoning.
The final code/ADR reviewer must have enough capability for the hardest changed contracts and decisions.
A model choice cannot substitute for observable test/browser evidence or grant unavailable permissions.
