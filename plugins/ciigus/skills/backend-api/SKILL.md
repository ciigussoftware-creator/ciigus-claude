---
name: backend-api
description: Use when building or changing server code - API endpoints, database tables, migrations, auth, validation or background jobs. Ciigus backend stack and rules.
---

# Ciigus backend rules

Owner: Chandupa · Backup: Pramuditha or Chavidu

> PROPOSED STACK - confirm at the architecture meeting, then delete this line.

## Stack
- Node.js + TypeScript
- API: NestJS (or Express for small sites)
- Database: PostgreSQL with Prisma ORM
- Validation: zod (schemas shared with the frontend through `packages/shared`)
- Auth: JWT access + refresh tokens, or the auth provider named in the project CLAUDE.md

## Architecture (clean layers)
```
controller  ->  service  ->  repository  ->  database
(HTTP only)    (business     (Prisma
               rules)        queries only)
```
- Controllers parse the request and call one service method. No business logic.
- Services hold the business rules. They never touch `req` or `res`.
- Repositories are the only place that talks to Prisma.

## API conventions
- REST, plural nouns: `GET /api/v1/orders`, `POST /api/v1/orders/:id/cancel`
- JSON fields in camelCase
- Errors always use this shape:
  ```json
  { "error": { "code": "ORDER_NOT_FOUND", "message": "Order 42 was not found" } }
  ```
- List endpoints are paginated: `?page=1&pageSize=20`

## Always
- Validate every request body, query and param
- Check permissions in the service, not only in the UI
- Write a migration for every schema change; never edit an old migration
- Use transactions when one action writes to more than one table
- Store money as integers (cents) or `Decimal`, never as float

## Never
- Put secrets in code; read them from environment variables
- Return stack traces or raw database errors to the client
- Run raw SQL built from strings; use Prisma or parameterised queries
- Delete data a client may need back; use soft delete (`deletedAt`) for business records

## Done means
- Every new endpoint has at least one test (see the testing skill)
- `pnpm lint` and `pnpm test` pass
- New environment variables are added to `.env.example`
