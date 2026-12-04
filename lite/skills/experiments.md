# Experiments

Evaluation answers: does the system provide its intended value? Not whether it meets its requirements (`skills/verification.md`). An experiment answers one question with evidence.

## When
Evaluate stage, or any time a design question can be settled by measuring instead of arguing. Structured observation of real use counts too.

## How
1. File: `docs/experiments/NNNN-short-title.md` (next number, 4 digits, kebab-case). Refer to it as `EXP-NNNN`.
2. Write Question, Hypothesis and Method **before** running. Don't edit them afterwards; note deviations in Result.
3. Change one thing at a time. Hold the rest fixed (model, data, prompts, configuration).
4. After running, fill Result. Record conclusions as findings (`skills/refinement.md`) and list their IDs.

## Template
```markdown
# NNNN Short title

Status: planned | running | done · YYYY-MM-DD
Evaluates: N-..., CAP-...

## Question
One question, answerable yes/no or with a number.

## Hypothesis
We expect ... because ...

## Method
Setup, what varies, what is held fixed, how it is measured, threshold.

## Result
What happened. Numbers, not adjectives. Deviations from Method.

## Findings
F-..., or "none" with reason.
```
