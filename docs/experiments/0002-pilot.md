# 0002 Pilot on a real project

Status: planned · 2026-12-05
Evaluates: N-001, N-002, N-003, N-004, N-005

## Question
On a real engineering project, does Readme First improve outcomes, and where does it cost more than it gives?

## Hypothesis
We expect the stages, Focus and skills to help agents resume work and stay on scope. We expect some artifacts to go unused or stale and some instructions to be ignored. We don't know which.

## Method
- Project: a personal finance agent platform (separate repository). Template: `full`, at Readme First `v0.1.0`.
- Use the method as written. Change it mid-pilot only for a critical blocker that prevents meaningful progress; record the blocker as a finding and tag the fix as a patch version. Record everything else (friction, ambiguity, missing guidance, unnecessary artifacts, agent failures) as evidence.
- Keep two kinds of observation apart:
  - About the product → the project's own `docs/findings.md`, processed with the method in that project.
  - About Readme First → notes below and `docs/findings.md` in this repo.
- After each working session, add short notes to Result on:
  1. Which artifacts were actually used, and which never were.
  2. Instructions agents misunderstood or ignored (quote them).
  3. Docs that went stale, and how it was noticed.
  4. Administrative work that added nothing.
  5. Whether a fresh agent could resume from the repo alone, without chat history.
  6. Whether requirement changes reached specs, tests and docs.
  7. Outcome signals: rework, defects found late, time spent, and the human's judgement.
- Fresh-agent handover (twice): new session, no conversation history, prompt "continue the work". The agent must establish from the repo alone the project state, objectives, decisions, outstanding work and the next appropriate engineering activity. Record what it got right, what it got wrong, and what it had to ask.
- Ends when all are true:
  - [ ] One complete vertical slice implemented.
  - [ ] Its relevant requirements verified with evidence.
  - [ ] At least one meaningful product experiment performed.
  - [ ] At least one requirement change handled.
  - [ ] Two fresh-agent handovers completed.
  - [ ] At least one finding processed through refinement.
  - [ ] All seven stages exercised.
  - [ ] Final retrospective on the method written (in Result below).

## Result
Not started.

Pre-pilot note: `skills/experiments.md` asks for one question answerable yes/no or with a number. This pilot's question is broader. Structured observation may not fit the experiment template well; watch for it.

## Findings
Significant observations go to `docs/findings.md` as they come up, then through `skills/refinement.md` to improve Readme First.
