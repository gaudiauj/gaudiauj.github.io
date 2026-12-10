# Conditional delegation

This document describes how to delegate **after** explicit authorization from the user or applicable
instructions. Installing skills, reading this workflow, planning waves or having a delegation tool
does not itself authorize subagents. Without authorization, the main session executes the plan sequentially.

When authorized, independent research, read-only review and disjoint implementation steps may run
in parallel. First identify dependencies and file ownership. Two writers to one file belong in
different waves or a single task. The coordinating session owns shared plan/journal updates.

Each brief contains the goal, relevant sources, ACs, allowed paths, read-only versus write scope,
contracts/invariants, completion evidence and required checks. Include only relevant context and
observe the current session's model-selection restrictions.

Inspect each returned diff and result before integration; run combined checks once dependencies are
complete. Browser tasks use separate ports/profiles and disposable test data. Report reviewer identity
accurately; a main-session review is not an independent review.
