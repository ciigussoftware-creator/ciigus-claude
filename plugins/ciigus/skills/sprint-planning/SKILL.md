---
name: sprint-planning
description: Use when breaking user stories into tickets, estimating work, planning a sprint, or writing a status update for a client. Ciigus sprint and reporting format.
---

# Ciigus sprint planning

Owner: Prathibha · Backup: Paboda

## Sprint basics
- Sprint length: 2 weeks
- Planning on the first day, demo and retro on the last day
- Only stories with acceptance criteria and no open questions go into a sprint

## Breaking stories into tickets
- One ticket = one branch = one pull request
- A ticket is 1 day of work or less; split anything bigger
- Split by layer when useful: API ticket, UI ticket, test ticket
- Ticket ID format: `<PROJECT>-<number>`, e.g. `LM-123`

## Ticket template
```markdown
# LM-123: <title>
Story: <story ID>
Owner: <name>
Estimate: S (half day) | M (1 day)

## What to build
<2-4 lines>

## Acceptance criteria
<copied from the story, only the ones this ticket covers>

## Done when
- [ ] Acceptance criteria met
- [ ] Tests added and passing
- [ ] Code reviewed and approved
- [ ] Tested by QA on staging
```

## Sprint plan
Save in `docs/sprints/sprint-<n>.md`: goal in one sentence, list of tickets with owner and estimate, and risks.

## Weekly client update
```
Subject: <Project> - week of <date>

Done this week:
- ...
Next week:
- ...
Needs your input:
- ...
Risks:
- ...
```
Keep it under 10 lines. No technical words the client won't know.
