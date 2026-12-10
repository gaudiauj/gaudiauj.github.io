# {{FEATURE-ID}} — Clarification

**Updated:** {{YYYY-MM-DD}} · **Owner:** {{role}}

Working evidence for [context](context.md) and [plan](plan.md). Use **Fact (user/source/repository)**,
**Inference**, and **Open** labels. Source IDs refer to the registry in [context](context.md#sources).

## 1. Scope and phases

{{Inclusions, exclusions, phase boundaries. Link the authoritative context.}}

## 2. Current and proposed behavior

{{Relevant user/system flow and trust boundaries; diagram if useful. Label unknowns with IDs.}}

## 3. Existing implementation

| Behavior / invariant | Reader              | Writer / owner      | Inspected path and symbol            | Change / consumers |
| -------------------- | ------------------- | ------------------- | ------------------------------------ | ------------------ |
| {{behavior}}         | {{entry/read path}} | {{write path/role}} | {{existing path; NEW paths labeled}} | {{effect}}         |

## 4. Sources compared

{{Reference S IDs; compare requirements, code and contracts. Note partial/unavailable evidence and conflicts.}}

## 5. Facts and inferences

- **Fact (repository, {{path/symbol/revision}}):** {{observed behavior}}.
- **Inference ({{reason}}):** {{proposed interpretation, how to verify}}.

## 6. Missing information

{{For every unresolved question, record documentation checked first (initial prompt, supplied designs,
knowledge base, specs/ADRs), then code/tests checked. Summarize evidence and access gaps. Ask the human
the remaining questions; record when asked and the answer/status, linking the material conversation entry.}}

| Question ID | Documentation checked / result | Code/tests checked / result | Asked to human / answer reference |
| --- | --- | --- | --- |
| M1 | {{exact locations, findings, unavailable evidence}} | {{paths/symbols and findings}} | {{date/question or pending; conversation entry and answer}} |


| ID  | Open question / evidence gap | Owner    | Impact / ACs / steps | Resolution needed               | Default / readiness                    |
| --- | ---------------------------- | -------- | -------------------- | ------------------------------- | -------------------------------------- |
| M1  | {{gap}}                      | {{role}} | {{affected work}}    | {{specific answer or evidence}} | {{none, or reversible default; A/B/C}} |

## 7. Decisions and source conflicts

| ID  | Sources / conflict        | Options and recommendation                                | Decision owner | Status / authorization evidence          | Affected work |
| --- | ------------------------- | --------------------------------------------------------- | -------------- | ---------------------------------------- | ------------- |
| D1  | {{S IDs / repo location}} | {{tradeoff, recommendation, provisional default if safe}} | {{role}}       | {{Proposed / resolved; dated reference}} | {{ACs/steps}} |

## 8. Ownership

{{Route/UI, domain, server/data, worker, operations owners as applicable. Identify external dependencies.}}

## 9. Shared behavior and ADR need

{{Changed contracts, consumers, compatibility and authorization. Explain whether a meaningful ADR is needed;
link only to records that exist. No ADR is the normal outcome for an ordinary reversible change.}}

## 10. Risks and assumptions

| ID  | Risk / assumption | Evidence or inference   | Impact          | Mitigation / owner |
| --- | ----------------- | ----------------------- | --------------- | ------------------ |
| R1  | {{risk}}          | {{source or reasoning}} | {{consequence}} | {{action/role}}    |

## 11. AC coverage

| AC    | Phase / plan step | Verification     | Outstanding M/D/R items |
| ----- | ----------------- | ---------------- | ----------------------- |
| AC-01 | {{phase/step}}    | {{proof method}} | {{IDs or none}}         |
