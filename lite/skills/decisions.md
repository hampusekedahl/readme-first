# Decisions

Record significant decisions as short ADRs (Nygard style). Human-readable, ~1 page max.

## When
A choice that is hard to reverse or affects structure: stack, storage, architecture, key libs, conventions. Not trivial choices.

## How
1. File: `docs/decisions/NNNN-short-title.md` (next number, 4 digits, kebab-case). Refer to it as `ADR-NNNN`.
2. Use the template below. Plain language, no filler.
3. Never edit an accepted decision's content. To change it, write a new one and set the old status to `superseded by NNNN`.

## Template
```markdown
# NNNN Short title

Status: proposed | accepted | deprecated | superseded by NNNN · YYYY-MM-DD

## Context
Why this came up. Forces at play. 2–4 sentences.

## Decision
What we chose. Active voice: "We will ...". 1–2 sentences.

## Consequences
What becomes easier, what becomes harder.
```
