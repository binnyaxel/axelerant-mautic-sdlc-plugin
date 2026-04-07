---
name: work-on-jira-ticket
description: Complete autonomous SDLC loop — fetch Jira ticket → spec → build → validate → test → PR → review → notify
triggers:
  - /work-on-jira-ticket
  - work on jira ticket
  - work on ticket
---

# Work on Jira Ticket

Runs the complete spec-first, test-first SDLC loop for a Jira ticket.

**Usage:** `/work-on-jira-ticket {TICKET-KEY}` (e.g. `/work-on-jira-ticket MAU-42`)

## Step 1 — Fetch Ticket

Use the Atlassian MCP `getJiraIssue` tool to retrieve:
- Title, description, acceptance criteria
- Current status, labels, priority
- Comments (for additional context and decisions)

If the ticket has **no description**: stop and ask the user to add a description before proceeding.

## Step 2 — Generate Specification

Invoke the `/spec-writer` skill with the ticket details. Pass all acceptance criteria from the ticket into the spec.

## CHECKPOINT 1 — Spec Approval

**Present the specification to the user. Do not proceed until they explicitly approve.**

Once approved, post the spec as a comment on the Jira ticket:
```
Use Atlassian MCP: addCommentToJiraIssue
```

## Step 3 — Transition Ticket to In Progress

```
Use Atlassian MCP: getTransitionsForJiraIssue → find "In Progress" transition ID
Use Atlassian MCP: transitionJiraIssue with that ID
```

## Step 4 — Create Feature Branch

```bash
# Branch name format: {ticket-key}/{kebab-case-title}
git checkout main
git pull origin main
git checkout -b MAU-42/my-feature-name
```

## Step 5 — Set Up Environment

```bash
# Verify Mautic CLI is working and cache is clean
bin/console cache:clear
bin/console doctrine:schema:validate
```

If `cache:clear` fails, diagnose the error (usually a missing service or config syntax error) and fix before continuing.

## Step 6 — Implement Changes

Based on the approved spec:
1. If a new plugin: run `/plugin-scaffolder` first
2. If new config or entities: run `/plugin-manifest-builder` first
3. Write implementation code following patterns in `rules/custom-plugin-patterns.md`

Make **frequent, atomic commits** as you work:
```bash
git add {specific files}
git commit -m "feat(MAU-42): {description of this atomic change}"
```

## Step 7 — Validate

Run `/validate`. If any gate fails, fix and re-run. Do not proceed until all gates pass and `PR READY: YES` is shown.

## Step 8 — Write / Verify Tests

Run `/test-writer` to generate tests for new functionality.

Run the test suite:
```bash
./vendor/bin/phpunit MauticPlugin/ --testdox
```

**Hard rule:** 100% of new tests must pass. No pre-existing passing test may be newly broken.

## Step 9 — Raise Pull Request

Run `/pr-creator`. This creates the PR via GitHub MCP with:
- Title: `{type}(MAU-42): {description}` (conventional commits format)
- Description with spec summary, file changes, test plan, risk assessment
- Reference to Jira ticket

## Step 10 — Review Pull Request

Run `/pr-reviewer`. This analyzes the PR and posts findings as a GitHub PR comment via `add_issue_comment`.

Fix any blocking issues found by the reviewer, then re-run `/validate` to confirm fixes pass.

## CHECKPOINT 2 — PR Review Notification

**Notify the user the PR is ready for human review. Share the PR URL. Do not merge.**

## Step 11 — Post PR Link to Jira

```
Use Atlassian MCP: addCommentToJiraIssue
Body: "PR raised: {PR URL}\nBranch: {branch-name}\nStatus: Awaiting review"
```

## Step 12 — Final Summary

```
Ticket: {TICKET-KEY} — {Title}
Branch: {branch-name}
PR:     {PR URL}

Validation: ✓ All gates passed
Tests:      ✓ N tests passing, 0 failures

Awaiting human review and merge.
```

## Critical Rules

- **Never skip Checkpoint 1** (spec approval) or **Checkpoint 2** (PR review notification).
- **Never run `gh pr merge`** — merging is always done by a human.
- **Always use GitHub MCP tools** for PR operations — not `gh` CLI.
- **Always use Atlassian MCP tools** for Jira operations — not `curl` or direct API calls.
- If any step fails, fix it before proceeding — **do not skip steps**.
- **bin/console** is the CLI — never use `drush`.
