# 0001 Seven-stage method, per work item

Status: accepted · 2026-12-05

## Context
Readme First was a folder template with a single README status. We want a way of working for humans and agents that runs on evidence without turning into a waterfall or extra paperwork. Verification, evaluation, learning and refinement kept blurring together.

## Decision
We will define seven stages (Define, Design, Implement, Verify, Evaluate, Learn, Refine) that apply per work item. README `## Focus` shows the current work, and Markdown IDs reference upstream only. Templates ship only the files most projects need; skills create the rest on first use.

## Consequences
Easier: several items can move in parallel; you can trace from need to evidence with grep and no tooling; lite stays small. Harder: no single project state for the overview layer to show; nothing enforces that the IDs stay consistent; skills are duplicated in `full/` and `lite/` and can drift. Whether any of this improves outcomes is unproven (EXP-0001).
