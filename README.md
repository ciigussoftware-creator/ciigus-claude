# ciigus-claude

The Ciigus company plugin for Claude Code. It holds the skills every Ciigus project uses, so Claude follows the same rules on every project.

## Install (once per developer)

```bash
claude plugin marketplace add ciigussoftware-creator/ciigus-claude
claude plugin install ciigus@ciigus-claude
```

If the repo is ever renamed or moved, update this name here and in the project template.

To get updates later:

```bash
claude plugin marketplace update ciigus-claude
```

## What's inside

| Skill | Owner | Backup | Use |
| --- | --- | --- | --- |
| `frontend` | Pramuditha or Chavidu | Sachin | Web UI: pages, components, forms, styling |
| `backend-api` | Chandupa | Pramuditha or Chavidu | APIs, database, auth, validation |
| `devops` | Sachin | Chandupa | Hosting, CI/CD, environments, secrets |
| `design-system` | Ashen | Open | Colours, fonts, spacing, Figma to code |
| `testing` | Sadesh | Open | Test framework and what must be tested |
| `code-review` | Sadesh | Open | Checklist Claude runs before every PR |
| `requirements` | Sadesh | Chandupa, Pramuditha | User stories, acceptance criteria, domain notes |
| `sprint-planning` | Prathibha | Paboda | Ticket breakdown, estimates, client updates |

The `code-reviewer` agent (in `plugins/ciigus/agents/`) runs the review checklist in a separate context.

Claude loads a skill on its own when the task matches its `description`. You can also call one directly, for example `/ciigus:code-review`.

## Rules for changing a skill

1. Only change a skill through a pull request.
2. The skill's backup reviews and approves it.
3. Keep `SKILL.md` short: under about 150 lines. Move long examples into a separate file in the same folder and link to it.
4. Each time Claude makes a mistake on a project, add a rule so it doesn't happen again.
5. Bump `version` in `plugins/ciigus/.claude-plugin/plugin.json` when you merge.

New skills start from `templates/SKILL_TEMPLATE.md`.

## Check before pushing

```bash
claude plugin validate .
```
