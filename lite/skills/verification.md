# Verification

Answers one question: does the implementation satisfy its requirements? Whether the system is valuable is a different question (`skills/experiments.md`).

## Automated (default)
- Each test names the requirement(s) it verifies, in a comment or the test name: `Verifies: FR-001`.
- Prefer one requirement per test.
- Run in CI where there is CI.
- Coverage check: `grep -rn "Verifies:" tests/`. A requirement in scope with no hit there and no `VER-` row is unverified.

## Manual (only when automating isn't worth it)
Record in `docs/verification.md` (create on first use):

| ID | Verifies | Method | Result | Date |
|----|----------|--------|--------|------|
| VER-001 | SEC-002 | Review: expired tokens rejected on every endpoint | pass | YYYY-MM-DD |

- Method: inspection, demonstration, analysis or review, plus what was checked.
- Re-checking → new row. Don't edit old rows.

## Failures
- Implementation wrong → fix and re-run (development loop). Ordinary bugs need no finding or improvement records.
- Requirement wrong → back to Define.
- The failure teaches something beyond the bug → record a finding (`skills/refinement.md`).
