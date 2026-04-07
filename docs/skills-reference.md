# Skills Reference

## /onboarding

**Trigger:** `/onboarding`
**When to use:** Once after installing the plugin in a Mautic project.

**What it does:**
1. Verifies PHP 8.1+, Composer, bin/console, GrumPHP, GitHub CLI, Node.js, PHPUnit
2. Auto-detects GitHub owner/repo, Mautic version, PHP version
3. Prompts for Jira cloud ID, project key, board URL, and Mautic base URL
4. Creates `mautic-claude.yml` (or validates existing)
5. Writes `.mcp.json` with Playwright, GitHub, and Atlassian MCP servers
6. Appends Mautic SDLC block to `CLAUDE.md`
7. Verifies MCP connectivity (Jira + GitHub)
8. Prints final status summary

---

## /spec-writer

**Trigger:** `/spec-writer`
**When to use:** Before implementing any new feature or significant change.

**Inputs:** Feature idea (plain English) + any Jira acceptance criteria
**Output:** Structured spec with bundle structure, entities, services, routes, ACs, test strategy, risk assessment

**Key constraint:** Awaits explicit user approval before implementation begins.

---

## /plugin-manifest-builder

**Trigger:** `/plugin-manifest-builder`
**When to use:** When you need to generate or update a plugin's structural files.

**Inputs:** Plugin name, routes, services, menu items, entities, events
**Output:**
- `MauticPlugin/Mautic{Name}/Mautic{Name}Bundle.php`
- `MauticPlugin/Mautic{Name}/Config/config.php`
- `MauticPlugin/Mautic{Name}/Entity/{Name}.php` (per entity)
- `MauticPlugin/Mautic{Name}/EventListener/{Name}Subscriber.php` (per event group)

**Key constraint:** Presents all files for user review before writing to disk.

---

## /plugin-scaffolder

**Trigger:** `/plugin-scaffolder`
**When to use:** When creating a brand-new Mautic plugin from scratch.

**Inputs:** Plugin name + what it does + feature requirements
**Output:** Full `MauticPlugin/Mautic{Name}/` directory with Bundle, Config, Controller, Entity, EventListener, Services, Tests

**Key constraint:** Presents directory plan for approval before creating files. Runs `php -l` on all files after creation.

---

## /test-writer

**Trigger:** `/test-writer`
**When to use:** After implementing new functionality, or when tests are missing.

**Output:**
- PHPUnit integration tests in `MauticPlugin/Mautic{Name}/Tests/Integration/`
- PHPUnit functional tests in `MauticPlugin/Mautic{Name}/Tests/Functional/`
- Playwright E2E tests in `tests/e2e/features/`
- Shared Playwright auth helper at `tests/e2e/helpers/auth.ts`

**Key constraints:**
- All PHPUnit tests extend `MauticMysqlTestCase`
- Tests use mandatory `@group` tags (smoke, regression, readOnly, mutates)
- Shared auth helper — never duplicate login code

---

## /validate

**Trigger:** `/validate`
**When to use:** Before every PR. Never skip.

**Pipeline:**
1. PHP lint (`php -l`) on all changed files
2. GrumPHP (`composer grumphp run`)
3. Cache clear (`bin/console cache:clear`)
4. Schema validate (`bin/console doctrine:schema:validate`)
5. PHPUnit (`./vendor/bin/phpunit MauticPlugin/`)
6. Playwright E2E (if configured)

**Output:** Summary table + `PR READY: YES / NO`

---

## /code-quality-fixer

**Trigger:** `/code-quality-fixer`
**When to use:** When GrumPHP or PHPStan report violations.

**Scope:** `MauticPlugin/` only — never touches other directories.

**Tools used:** PHPStan, PHPCS (PSR-12), phpcbf (auto-fix), yamllint

**Key constraint:** Never uses `@suppress` or `phpcs:ignore` — fixes root causes only.

---

## /pr-creator

**Trigger:** `/pr-creator`
**When to use:** After `/validate` passes with `PR READY: YES`.

**Reads:** `mautic-claude.yml` for GitHub owner/repo, git branch/diff for content
**Output:** GitHub PR created via MCP with conventional commit title, description, test plan, risk assessment

**Key constraint:** Uses GitHub MCP `create_pull_request` — not `gh` CLI.

---

## /pr-reviewer

**Trigger:** `/pr-reviewer`
**When to use:** After `/pr-creator` creates the PR.

**Checks:** Code standards, Mautic plugin conventions, test coverage, security (SQL injection, XSS, credentials), AC coverage
**Output:** Structured review comment posted to GitHub PR via `add_issue_comment`

**Key constraints:** Fixes blocking issues before posting. Never uses review `APPROVE`/`REQUEST_CHANGES` events.

---

## /hotfix

**Trigger:** `/hotfix {TICKET-KEY}`
**When to use:** Urgent production bug fixes that cannot wait for the full spec process.

**Skips:** `/spec-writer` only
**Still runs:** validation, PHPUnit tests, Playwright tests, PR creation, PR review

**Key constraint:** Minimal change only — no refactoring or unrelated improvements.

---

## /work-on-jira-ticket

**Trigger:** `/work-on-jira-ticket {TICKET-KEY}`
**When to use:** Starting work on any Jira ticket.

**Orchestrates:** All 12 steps of the SDLC loop automatically, with 2 human checkpoints (spec approval, PR review notification).

**Key constraints:**
- Requires ticket to have a description
- Never merges PRs
- Never skips validation or tests
