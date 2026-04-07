---
name: hotfix
description: Streamlined urgent fix workflow — read Jira ticket, create hotfix branch, implement fix, validate, test, create PR, notify
triggers:
  - /hotfix
  - hotfix
  - urgent fix
  - emergency fix
---

# Hotfix

Streamlined workflow for urgent production fixes. Skips `/spec-writer` for speed. **Validation and tests are still mandatory.**

**Usage:** `/hotfix {TICKET-KEY}` (e.g. `/hotfix MAU-99`)

## Step 1 — Retrieve Jira Details

Use Atlassian MCP `getJiraIssue` to fetch:
- Title, description, priority
- Current status
- Reproduction steps from comments (if any)

## Step 2 — Create Hotfix Branch

```bash
git checkout main
git pull origin main
git checkout -b hotfix/MAU-99-brief-description
```

## Step 3 — Transition Ticket to In Progress

```
Use Atlassian MCP: getTransitionsForJiraIssue → find "In Progress" transition ID
Use Atlassian MCP: transitionJiraIssue with that ID
```

## Step 4 — Implement Fix

Make **only the minimal change** that resolves the issue. Rules:
- Do not refactor surrounding code.
- Do not add unrelated improvements or cleanup.
- Do not add new features.

Run `php -l {changed-file}` immediately after each edit.

Commit as you go:
```bash
git add {specific files only}
git commit -m "fix(MAU-99): {concise description of the fix}"
```

## Step 5 — Validate

```bash
bin/console cache:clear
bin/console doctrine:schema:validate
composer grumphp run
```

**All must pass.** If any fails, fix the root cause before proceeding — do not skip.

## Step 6 — Run Tests

```bash
./vendor/bin/phpunit MauticPlugin/ --testdox
```

If Playwright is configured:
```bash
npx playwright test --reporter=line
```

**Hard rule:** No new test failures. If the fix causes a previously passing test to fail, the fix is incorrect — revise it.

## Step 7 — Raise PR

Run `/pr-creator`. Title format: `fix(MAU-99): {description}` targeting `main`.

## Step 8 — Link to Jira

```
Use Atlassian MCP: addCommentToJiraIssue
Body: "Hotfix PR raised: {PR URL}\nBranch: hotfix/MAU-99-brief-description\nStatus: Awaiting review"
```

## Step 9 — Notify User

```
Hotfix complete.
===============
Ticket: MAU-99 — {Title}
Branch: hotfix/MAU-99-brief-description
PR:     {PR URL}

Validation:  ✓ cache:clear, schema:validate, GrumPHP — all passed
Tests:       ✓ N tests passing, 0 failures

Please review the PR and merge when ready, then deploy.
```

## Critical Rules

- **Never skip validation or tests** — even for the most urgent fixes.
- **Never push directly to `main`** — always use a PR.
- **Always use GitHub MCP** for PR creation.
- **Always use Atlassian MCP** for Jira updates.
- **bin/console** is the CLI — never use `drush`.
- Keep the fix minimal — scope creep in hotfixes creates more risk.
