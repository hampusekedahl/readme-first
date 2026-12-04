# Method

Seven stages describe kinds of work, not project phases. Each work item (a need, a requirement, an improvement) moves through them on its own; several items can sit in different stages at once. Go back whenever evidence says so. Use only the stages and artifacts that pay off.

## Rules (all stages, all work)
1. **Evidence before claims.** Don't call something done, working or better without a test, measurement or observation behind it, and show it.
2. **Explicit uncertainty.** Mark what is assumed, guessed or untested. Keep observation apart from interpretation.
3. **Lightweight traceability.** Name the source ID (see Traceability), nothing more.
4. **Consistent docs.** A change that makes a doc wrong updates that doc in the same change.
5. **Transparent decisions.** Consequential choices are recorded with reasons in the repo (ADR, finding, improvement), not only in chat.
6. **Human authority.** Agents propose; humans decide changes to objectives, scope, needs, requirements and accepted decisions. Approval = a human accepts the change (review, merge or explicit OK).
7. **Minimum complexity.** No new file, tool, rule or abstraction without a demonstrated need.
8. **Recoverable from the repo.** Someone new, human or agent, can resume from the repository alone. Bring Focus, plans and docs up to date before stopping.

Agents are critical collaborators, not order-takers: challenge assumptions, ask for what is missing, research alternatives, expose trade-offs and say what is evidence and what is speculation.

## Two loops
Same method, two scales.
- **Development loop**: Implement → Verify → fix → repeat. Minutes to hours. Records: code, tests, commits. Ordinary fixes need no experiments, findings or improvements.
- **Product loop**: all seven stages. Days to weeks. Use it when the question is about value, or when a failure reveals more than a bug (a wrong requirement, a recurring pattern, a design flaw).

## Four questions not to mix up
- **Verify**: does the implementation satisfy its requirements? Pass/fail against requirement IDs.
- **Evaluate**: does the system provide its intended value? Measured against needs.
- **Learn**: what can we conclude from the evidence? → findings.
- **Refine**: what should we change because of it? → prioritized improvements.

## Stages

**1 Define**: understand the problem before solving it.
- In: ideas, users, improvements sent back by Refine.
- Do: write or update vision, scope, glossary, needs, capabilities, requirements (`skills/requirements.md`).
- Out: `N-`, `CAP-`, `FR-`/`NFR-`/`SEC-`/`IF-`.
- Done: the item's requirements trace to a need (where needs exist) and pass validation.
- Agent: asks what is missing, challenges assumptions, drafts. Human: approves objectives, scope, needs, requirements.

**2 Design**: decide the structure.
- In: requirements, capabilities.
- Do: update architecture; record hard-to-reverse choices (`skills/decisions.md`). No technology choices before the needs and capabilities they serve are understood.
- Out: `architecture.md`, `ADR-`.
- Done: architecture covers the item; choices with lasting consequences are recorded.
- Agent: researches alternatives, lays out trade-offs, drafts ADRs as `proposed`. Human: accepts or rejects them.

**3 Implement**: build the smallest thing that runs end to end.
- In: requirements, architecture.
- Do: write a spec when behaviour isn't obvious from the requirements, a plan when work spans sessions or people; build.
- Out: `SPEC-`, `docs/plans/`, `src/`.
- Done: the slice runs end to end.
- Agent: builds; flags ambiguity instead of guessing silently. Human: reviews; decides when implementation reveals a requirement should change.

**4 Verify**: check it against its requirements (`skills/verification.md`).
- In: requirements, specs, implementation.
- Do: tests that name the requirements they verify; record manual checks.
- Out: tests, `VER-`.
- Done: every requirement in scope has passing evidence.
- Agent: writes and runs checks, reports failures with output. Human: decides whether a failure means the requirement is wrong.

**5 Evaluate**: check it delivers value (`skills/experiments.md`).
- In: a verified system, needs, open questions.
- Do: controlled experiments or structured observation of real use; one question each.
- Out: `EXP-`.
- Done: results recorded with numbers; deviations from the method noted.
- Agent: designs and runs, reports numbers, separates observation from interpretation. Human: approves costly methods before they run; judges value.

**6 Learn**: conclude from evidence (`skills/refinement.md`).
- In: experiments, verification results, real usage, incidents.
- Do: state what the evidence shows and how strongly. No recommendations yet.
- Out: `F-` in `docs/findings.md`.
- Done: every finished experiment has findings or an explicit "none".
- Agent: drafts findings with honest confidence, flags weak evidence. Human: confirms conclusions.

**7 Refine**: turn conclusions into changes (`skills/refinement.md`).
- In: open findings.
- Do: propose improvements, name the affected artifacts and the stage to revisit, prioritize.
- Out: `IMP-` in `docs/improvements.md`; the next focus.
- Done: every open finding has an improvement or is dismissed with a reason; top improvements are in the README focus.
- Agent: proposes and ranks improvements. Human: sets priorities and the next objective.

## Focus
`## Focus` in `README.md` says what is being worked on now. It is not a project-wide state.

```markdown
## Focus
Objective: <what this iteration should achieve, ideally measurable> · YYYY-MM-DD
- <ID or short item> · <stage>
```

Update it when the focus changes; git history keeps past focus.

## Iterations
An iteration = one objective + the work items serving it. The objective lives in Focus. If the work needs coordinating, write a plan in `docs/plans/` with the objective at the top. No other iteration paperwork. Refine proposes the next objective.

## Traceability
Markdown IDs. Each artifact names what it comes from; nothing lists its dependents. Find dependents with `grep -rn "FR-001"`.

| ID | What | Where | Names its source |
|----|------|-------|------------------|
| `N-001` | Need | `docs/needs.md` | — |
| `CAP-001` | Capability | `docs/capabilities.md` | `N-` |
| `FR-001` etc. | Requirement | `docs/requirements*` | `CAP-` or `N-` |
| `ADR-0001` | Decision | `docs/decisions/0001-*.md` | what it decides on |
| `SPEC-0001` | Specification | `docs/specs/0001-*.md` | requirements |
| test | Automated verification | `tests/` | `Verifies: FR-001` |
| `VER-001` | Manual verification | `docs/verification.md` | requirements |
| `EXP-0001` | Experiment | `docs/experiments/0001-*.md` | `N-`, `CAP-` |
| `F-001` | Finding | `docs/findings.md` | evidence |
| `IMP-001` | Improvement | `docs/improvements.md` | `F-` |

- Table rows: 3 digits. Files: 4 digits, same as the filename.
- Never reuse or renumber. Removed → keep the row, `~~text~~ (removed)`.
- A file that doesn't exist yet → skip that link. Create a file on first real use, not to complete a chain.
