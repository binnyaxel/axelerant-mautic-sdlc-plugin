---
name: pr-creator
description: Create a GitHub PR with conventional commit title, full description, test plan, and risk assessment — reads mautic-claude.yml for project config
triggers:
  - /pr-creator
  - create pr
  - raise pr
  - open pr
---

# PR Creator

Automates PR generation from completed, validated work.

## Step 1 — Read Project Config

Read `mautic-claude.yml`:
- `github.owner` and `github.repo` — required for PR creation
- `jira.project_key` — to validate ticket prefix in branch name

## Step 2 — Gather PR Context

```bash
git branch --show-current          # current branch name
git log main..HEAD --oneline       # commits since branching from main
git diff main --stat               # changed files summary
git diff main                      # full diff (for description generation)
```

Parse the Jira ticket key from the branch name:
- Branch `MAU-42/add-email-analytics` → ticket key `MAU-42`
- Branch `MAU-42-add-email-analytics` → ticket key `MAU-42`

If no ticket key found in the branch name, ask the user for it.

## Step 3 — Generate PR Content

### Title Format

```
{type}({ticket-key}): {short description}
```

**Allowed types:** `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `perf`

Examples:
- `feat(MAU-42): add email analytics plugin`
- `fix(MAU-15): resolve null pointer in lead subscriber`
- `refactor(MAU-88): extract API client from service class`

### Description Template

```markdown
## Summary

Closes {TICKET-KEY}: {ticket title}

{2-3 sentence description of what was built and why}

## Changes

| File | Change |
|------|--------|
| `MauticPlugin/Mautic{Name}/Config/config.php` | {what changed} |
| `MauticPlugin/Mautic{Name}/Services/{Name}Service.php` | {what changed} |
| `MauticPlugin/Mautic{Name}/Tests/Integration/...` | {what changed} |

## Test Plan

- [ ] `composer grumphp run` — passes (exit code 0)
- [ ] `bin/console cache:clear` — succeeds
- [ ] `bin/console doctrine:schema:validate` — no errors
- [ ] PHPUnit: {N} tests passing, 0 failures
- [ ] Playwright E2E: {passing / not configured}
- [ ] Manually verified: {describe what you tested and how}

## Risk Assessment

| Area | Risk | Notes |
|------|------|-------|
| Database schema changes | Low / Medium / High | {notes} |
| Impact on existing functionality | Low / Medium / High | {notes} |
| Performance impact | Low / Medium / High | {notes} |
| Security implications | Low / Medium / High | {notes} |

## Screenshots

{Include before/after screenshots for any UI changes}
```

## Step 4 — Create PR via GitHub MCP

Use the `create_pull_request` GitHub MCP tool:

```
owner:  {from mautic-claude.yml github.owner}
repo:   {from mautic-claude.yml github.repo}
head:   {current branch name}
base:   main
title:  {generated title}
body:   {generated description}
```

Report the PR URL to the user.

## Critical Rules

- **Never include credentials, API keys, or secrets** in the PR title or description.
- **Always use GitHub MCP `create_pull_request`** — never `gh pr create` CLI.
- **PR must reference the Jira ticket key** in the title.
- **Do not raise a PR if `/validate` has not been run and passed** — check git log for recent validate run evidence.
- **Do not raise a PR with failing tests** — confirm PHPUnit output shows 0 failures.
