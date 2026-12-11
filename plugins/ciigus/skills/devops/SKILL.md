---
name: devops
description: Use when working on deployment, CI/CD pipelines, Docker, hosting, environment variables, secrets, domains, backups or monitoring. Ciigus devops rules.
---

# Ciigus devops rules

Owner: Sachin · Backup: Chandupa

> PROPOSED SETUP - confirm at the architecture meeting, then delete this line.

## Environments
| Environment | Branch | Who deploys |
| --- | --- | --- |
| local | any | developer |
| staging | `develop` | automatic on merge |
| production | `main` | automatic on merge, after client sign-off on staging |

## CI pipeline (GitHub Actions)
Every pull request runs, in order:
1. Install with `pnpm install --frozen-lockfile`
2. `pnpm lint`
3. `pnpm test`
4. `pnpm build`

A PR can't merge unless all four pass.

## Always
- Keep every environment variable in `.env.example` with a dummy value and a comment
- Store real secrets only in GitHub Actions secrets or the hosting provider's settings
- Pin Node and pnpm versions (`.nvmrc`, `packageManager` in package.json)
- Turn on daily database backups for production, and test a restore once per project
- Add uptime monitoring for every production site

## Never
- Commit `.env` files, keys or certificates
- Deploy to production from a laptop
- Change production settings without telling the team in the project channel
- Give a client's server access to anyone not on that project

## Done means
- The pipeline is green
- Staging is updated and the change is checked there
- Any new secret is documented in `.env.example`
