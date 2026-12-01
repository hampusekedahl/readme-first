# project_template

Templates for projects (`full/`, `lite/`) plus principles for the program-level overview layer (Linear) on top.

## Overview layer principles

### 1. Catalog repo you own
The only truth the layer itself declares. One small file per component, kept centrally (can't add files to others' repos):

```yaml
name: telemetry-gateway
repo: github.com/org/telemetry-gateway
owner: team-x        # team, not person
initiative: drone-labs
depends_on: [auth-service]
```

Initiatives, teams, and dependencies live here too, because they span repos.
Everything else is read from the repos themselves.

### 2. One-way sync
Repos + catalog → Linear. Never edit in Linear. Read-only stops drift.

### 3. Small model
Program → Initiative → Component → Repo. Owner = Team / Person.
Add an entity only when it answers a real question.

### 4. Staleness visible
Every field shown needs a source; no source → don't show it.
Show "updated 4 mo ago" or "no Status section" instead of hiding gaps.
