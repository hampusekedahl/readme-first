# Requirements

Write and validate requirements using EARS (Easy Approach to Requirements Syntax).

## Where
- `docs/requirements/` exists → `functional.md` (FR), `non-functional.md` (NFR), `security.md` (SEC), `interfaces.md` (IF). `docs/requirements.md` = index linking to them.
- Otherwise → all in `docs/requirements.md`.

## Format
Table per file:

| ID | Requirement | Traces |
|----|-------------|--------|
| FR-001 | The system shall allow authenticated users to create projects. | CAP-002 |

- IDs: `FR-`, `NFR-`, `SEC-`, `IF-` + 3 digits. Next free number. Never reuse or renumber.
- Removed requirement → keep the row, write `~~text~~ (removed)`.
- Traces: the `CAP-` (or `N-`) it serves. Leave empty if the project has neither.

## EARS patterns
| Pattern | Template | Example |
|---|---|---|
| Ubiquitous | The system shall \<response\>. | The system shall allow authenticated users to create projects. |
| Event | When \<trigger\>, the system shall \<response\>. | When a user creates a task, the system shall assign it a unique identifier. |
| State | While \<state\>, the system shall \<response\>. | While a project is archived, the system shall prevent modification of its tasks. |
| Unwanted | If \<condition\>, then the system shall \<response\>. | If a task cannot be saved, then the system shall display an error message. |
| Optional | Where \<feature is included\>, the system shall \<response\>. | Where SSO is enabled, the system shall redirect login to the identity provider. |
| Complex | Combine: While \<state\>, when \<trigger\>, the system shall \<response\>. | While offline, when a user edits a task, the system shall queue the change. |

## Validate
Check every requirement. Report failures by ID with a suggested rewrite.
- [ ] Matches one EARS pattern.
- [ ] Exactly one `shall`. No `should`, `may`, `will`, `must`.
- [ ] One behaviour only (no "and"/"or" joining two requirements).
- [ ] Testable: a test could pass/fail it.
- [ ] Measurable where relevant: numbers, units, conditions (e.g. "within 200 ms at the 95th percentile under 100 concurrent users").
- [ ] No vague words: fast, easy, user-friendly, flexible, robust, etc.
- [ ] Says what, not how (no implementation detail unless it is the requirement, e.g. TLS 1.3).
- [ ] Unique ID, correct prefix, no duplicates or conflicts with other requirements.
