# Learn and refine

Learn: what does the evidence show? → findings. Refine: what do we change? → improvements. Keep them apart: a finding stays true whether or not anyone acts on it.

## Findings (Learn)
`docs/findings.md` (create on first use):

| ID | Finding | Evidence | Confidence | Status |
|----|---------|----------|------------|--------|
| F-001 | Agent picked the right tool in 3/20 runs when descriptions omitted the action verb, 17/20 with it. | EXP-0002 | high | open |

- A conclusion, with numbers where they exist. No recommendations here.
- Evidence: `EXP-`, `VER-`, a test, a commit, an issue link, or "observed in use: <where>".
- Confidence: low (one observation) · medium · high (controlled and repeated).
- Status: open · addressed (`IMP-`) · dismissed (reason).

## Improvements (Refine)
`docs/improvements.md` (create on first use):

| ID | Improvement | From | Affects | Revisit | Priority | Status |
|----|-------------|------|---------|---------|----------|--------|
| IMP-001 | Name the action in every tool description. | F-001 | FR-004, SPEC-0002 | Implement | P1 | planned |

- From: `F-` IDs. No finding behind it → write `—` so it's visible as an idea, not evidence.
- Affects: the IDs or paths that must change.
- Revisit: the earliest stage that must be redone. Wrong need → Define. Wrong structure → Design. Wrong code → Implement.
- Priority: P1 next · P2 soon · P3 maybe. Weigh strength of evidence and value against cost.
- Status: proposed · planned · done · rejected (reason).

## Steps
1. Collect evidence since last time.
2. Write findings. Link them from each experiment's Findings section.
3. For each open finding: propose an improvement or dismiss it.
4. Prioritize. Put P1 items in the README `## Focus` with their revisit stage.
5. When an improvement came from an experiment, confirm it with a new experiment that references the old one.
