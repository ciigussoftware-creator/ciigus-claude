---
name: requirements
description: Use when turning client meeting notes, briefs or messages into user stories with acceptance criteria, or when preparing discovery questions for a client. Ciigus requirements format.
---

# Ciigus requirements

Owner: Sadesh · Backup: Chandupa, Pramuditha

## From client notes to stories
1. Read the notes and list every feature or request the client mentioned
2. Group them into epics (e.g. "Menu", "Orders", "Admin")
3. Write one user story per piece of work a user can see
4. List anything unclear as a question for the client; never guess a business rule
5. Save each story in `docs/requirements/` using the template below

## Story template
```markdown
# <ID>: <short title>

**As a** <type of user>
**I want** <what they want to do>
**So that** <why it matters to them>

## Acceptance criteria
- Given <situation>, when <action>, then <result>
- Given ..., when ..., then ...

## Out of scope
- <what this story does not include>

## Open questions
- <question for the client>

Priority: must | should | could
```

## Rules
- Every story has at least two acceptance criteria, including one for a failure or edge case
- A story should be buildable in 1 to 3 days; split anything bigger
- Use the client's own words for business terms
- Domain terms for a project live in that project's domain skill (e.g. `logmaster-domain`)

## Discovery questions to ask every client
- Who will use the system, and how many people?
- What do they do today without it? What's the most painful part?
- Which devices will they use (phone, tablet, desktop)?
- What must be ready for launch, and what can wait?
- Who approves the work on the client side?
- Any existing systems, data or payment providers we must connect to?
