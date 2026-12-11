---
name: testing
description: Use when writing or fixing tests, deciding what to test, or reporting a bug. Ciigus test stack, what must be tested, and bug report format.
---

# Ciigus testing rules

Owner: Sadesh · Backup: open

> PROPOSED STACK - confirm at the architecture meeting, then delete this line.

## Stack
- Unit and API tests: Vitest
- Frontend component tests: Testing Library
- End-to-end tests: Playwright

## What must be tested
| Change | Required tests |
| --- | --- |
| New API endpoint | Success case, validation error, permission denied |
| Business rule in a service | Unit tests for normal and edge cases |
| Form | Valid submit and each validation message |
| Main user flow (login, checkout, order) | One Playwright end-to-end test |
| Bug fix | A test that fails before the fix and passes after |

## How we write tests
- Name tests by behaviour: `it("rejects an order with no items")`
- Arrange, act, assert, with a blank line between each part
- Each test sets up its own data; tests never depend on each other's order
- Mock external services (payment, email, SMS), never our own database in API tests

## Never
- Delete or skip a failing test to make the build pass
- Test implementation details (private functions, CSS classes)

## Bug report format
```
Title: <what is wrong, in one line>
Where: <page or endpoint, environment>
Steps:
1. ...
Expected: ...
Actual: ...
Evidence: <screenshot, log, request id>
Severity: blocker | major | minor
```
