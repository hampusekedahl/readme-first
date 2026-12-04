# Readme First

A lightweight engineering method for humans and AI agents, packaged as two repository templates. Plain Markdown: no tools, no services, no lock-in.

> **v0.1.0 is experimental.** The method hasn't yet been validated on real projects or in controlled experiments. Expect it to change based on evidence.

## Why
Context gets lost between sessions, decisions stay in chat, and "done" often means "looks done". Readme First keeps a project's intent, decisions and evidence in the repository, so anyone, human or agent, can pick up the work from the repo alone.

## The method
Seven stages. They describe kinds of work, not project phases: each work item moves through them on its own, and you go back whenever evidence says so.

| Stage | Question |
|-------|----------|
| 1 Define | What problem, for whom, and what must the system do? |
| 2 Design | How is it structured, and why? |
| 3 Implement | Does the smallest end-to-end slice run? |
| 4 Verify | Does it satisfy its requirements? |
| 5 Evaluate | Does it provide its intended value? |
| 6 Learn | What does the evidence show? (findings) |
| 7 Refine | What do we change because of it? (improvements) |

**Two loops, one method.** Most days you're in the *development loop*: Implement → Verify → fix → repeat, recorded in code, tests and commits only. The *product loop* runs all seven stages. Use it when the question is about value, or when a failure reveals more than a bug.

Rules that apply throughout: evidence before claims, explicit uncertainty, lightweight traceability through Markdown IDs, docs kept consistent, decisions recorded, humans decide consequential changes, minimum complexity, and everything recoverable from the repo.

Full description: [`full/skills/method.md`](full/skills/method.md).

## Templates
Both templates ship the same skills (`skills/`) and agent instructions (`CLAUDE.md`). They differ only in how many docs they start with.

| | [`lite/`](lite/) | [`full/`](full/) |
|---|---|---|
| Starts with | architecture, requirements, decisions, specs, plans | adds vision, scope, glossary, needs, capabilities, split requirements, experiments, findings, improvements |
| Choose for | small projects, prototypes, solo work, or when unsure | products with real users, several people or agents, long-lived systems |

Start with `lite` when in doubt. Its skills tell you when to add a doc; you grow into `full` one file at a time.

## Getting started

**New project**
```sh
git clone https://github.com/hampusekedahl/readme-first.git
cp -r readme-first/lite my-project   # or readme-first/full
```
Then fill in `## Focus` and `## MVP` in `my-project/README.md`, and start in Define. Agents pick up `CLAUDE.md` and the skills from there.

**Existing project**
1. Copy `skills/` into the repo. Merge the template's `CLAUDE.md` into yours if you have one.
2. Replace any status section in your README with `## Focus`: the objective and the items being worked on (see `skills/method.md`).
3. Keep your existing docs. Add template docs only when you need them; don't migrate everything up front.

`CLAUDE.md` is plain Markdown. For agents that read a different file (e.g. `AGENTS.md`), point that file at it.

## This repository
- `full/`, `lite/`: the templates.
- `docs/`: Readme First applying its own method: [needs](docs/needs.md), [decisions](docs/decisions/), [experiments](docs/experiments/).
- [Overview layer principles](#overview-layer-principles): optional, for a cross-repo program view.

## Focus
Objective: learn from real use whether Readme First helps, and where it gets in the way · 2026-12-05
- Pilot on a real project (personal finance agent platform, full template): [EXP-0002](docs/experiments/0002-pilot.md) · planned
- Comparison against conventional and spec-driven baselines: [EXP-0001](docs/experiments/0001-baseline-comparison.md) · planned, to be redesigned after the pilot

**Known limitations:** not yet validated; nothing enforces ID consistency; skills are duplicated across the two templates; agent instructions are written for Claude Code's `CLAUDE.md` convention.

## Overview layer principles
For a program-level view (e.g. in Linear) across many repos.

### 1. Catalog repo you own
The only truth the layer itself declares. One small file per component, kept centrally (you can't add files to other teams' repos):

```yaml
name: telemetry-gateway
repo: github.com/org/telemetry-gateway
owner: team-x        # team, not person
initiative: drone-labs
depends_on: [auth-service]
```

Initiatives, teams and dependencies live here too, because they span repos.
Everything else is read from the repos themselves.

### 2. One-way sync
Repos + catalog → overview tool. Never edit in the tool. Read-only stops drift.

### 3. Small model
Program → Initiative → Component → Repo. Owner = Team / Person.
Add an entity only when it answers a real question.

### 4. Staleness visible
Every field shown needs a source; no source → don't show it.
Show "updated 4 mo ago" or "no Focus section" instead of hiding gaps. A repo's `## Focus` (with its date) is the status source.
