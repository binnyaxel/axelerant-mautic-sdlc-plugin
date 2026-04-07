---
name: pr-reviewer
description: Review a Mautic plugin PR for risk, correctness, security, and AC coverage — posts findings as a GitHub PR comment
triggers:
  - /pr-reviewer
  - review pr
  - review this pr
  - review pull request
---

# PR Reviewer

Analyzes the current PR and posts structured review findings as a GitHub PR comment.

## Step 1 — Fetch PR Details

Use GitHub MCP tools:

```
get_pull_request        → PR title, description, base branch, head branch
get_pull_request_files  → list of changed files with diffs
get_pull_request_reviews → existing reviews
```

## Step 2 — Risk Scoring

Score each changed file type:

| File type | Default risk |
|-----------|-------------|
| Entity class (new table / schema change) | High |
| Config/config.php | Medium |
| EventListener / EventSubscriber | Medium |
| Controller | Low–Medium |
| Service class | Low |
| Form type | Low |
| Tests | Low |
| README / documentation | Low |

**Overall PR risk** = highest individual file risk.

## Step 3 — Code Standards Checklist

### PHP Standards
- [ ] All PHP files have `declare(strict_types=1)`
- [ ] Constructor injection used — no `$this->container->get()`
- [ ] `private readonly` for all injected dependencies
- [ ] No `array()` syntax — only `[]`
- [ ] No bare `exit()` or `die()` calls

### Mautic Plugin Conventions
- [ ] Bundle class extends `AbstractPluginBundle`
- [ ] `Config/config.php` returns valid PHP array with `name`, `description`, `version`, `author`, `routes`, `services`, `menu`, `parameters` keys
- [ ] Entity table names use `plugin_` prefix
- [ ] Route names use `mautic_` prefix
- [ ] Namespace matches directory structure exactly

### Tests
- [ ] New public methods in Service classes have at least one test
- [ ] New Controller actions have at least one functional test
- [ ] Tests extend `MauticMysqlTestCase` (not KernelTestCase, WebTestCase)
- [ ] Tests live under `MauticPlugin/Mautic{Name}/Tests/`
- [ ] No pre-existing tests were deleted without replacement

### Security
- [ ] No SQL string concatenation — only DQL / QueryBuilder with parameters
- [ ] No raw user input rendered unescaped (XSS prevention)
- [ ] No hardcoded credentials, API keys, or secrets
- [ ] CSRF protection on all state-changing form submissions
- [ ] No calls to `eval()`, `exec()`, `shell_exec()`, or `system()`

### Acceptance Criteria Coverage
- [ ] Each AC from the spec (or PR description) has a corresponding test or documented manual test step

## Step 4 — Self-Correction

For any **blocking issues** found (security vulnerabilities, missing required tests, broken conventions):
- Fix the issue before posting the review comment.
- Re-run relevant checks to confirm the fix works.

Only post the review when all blocking issues are resolved.

## Step 5 — Post Review via GitHub MCP

Use the GitHub MCP `add_issue_comment` tool to post findings on the PR. **Do not use `create_pull_request_review` with an APPROVE or REQUEST_CHANGES event.**

Post this structure:

```markdown
## PR Review: {PR Title}

**Overall Risk:** Low / Medium / High
**Recommendation:** Approve / Request Changes

### Summary
{2-3 sentence summary of what was reviewed and the overall quality}

### ✅ Passing Checks
- {item}
- {item}

### ⚠️ Observations (non-blocking)
- {item — notes, suggestions, future improvements}

### ❌ Blocking Issues
- {item — must be fixed before merge}

### AC Coverage
| Acceptance Criterion | Covered By |
|---------------------|-----------|
| {AC description} | `Tests/Integration/...Test.php::testMethod` |
| {AC description} | Manual test: {description} |
```

## Critical Rules

- **Always post findings to GitHub** using `add_issue_comment` — never just print to the terminal.
- **Never use `create_pull_request_review`** with `APPROVE` or `REQUEST_CHANGES` events.
- **Never approve a PR with known security vulnerabilities.**
- **If all checks pass**, still post the review comment — with all green checkmarks.
- **Fix blocking issues before posting** — the review comment reflects the final state.
