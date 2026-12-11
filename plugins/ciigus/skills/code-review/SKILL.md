---
name: code-review
description: Use before opening a pull request, or when asked to review code or a diff. Runs the Ciigus review checklist on the current changes.
---

# Ciigus code review

Owner: Sadesh · Backup: open

Review the changes on the current branch against `main` (`git diff main...HEAD`). If $ARGUMENTS names files or a PR, review those instead.

## Checklist

### Requirements
- [ ] Every acceptance criterion in the ticket is met
- [ ] Nothing outside the ticket's scope was changed

### Correctness
- [ ] Edge cases handled: empty lists, missing values, wrong input
- [ ] Errors are caught and shown to the user in a helpful way
- [ ] No obvious performance problems (queries in loops, huge payloads)

### Security
- [ ] No secrets, keys or passwords in the code
- [ ] All input validated on the server
- [ ] Permissions checked on the server for every protected action

### Quality
- [ ] Follows the frontend / backend skill rules
- [ ] No `console.log`, commented-out code or unused imports
- [ ] Names are clear; no function longer than about 50 lines without reason

### Tests
- [ ] Tests added as the testing skill requires
- [ ] `pnpm lint` and `pnpm test` pass

## Output format
Report in this order:
1. **Must fix** - problems that block the PR, each with file and line
2. **Should fix** - real improvements that can wait
3. **Passed** - one line listing the checklist sections that passed

Don't list style preferences that the linter already enforces.
