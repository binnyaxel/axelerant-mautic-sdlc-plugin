---
name: validate
description: Comprehensive Mautic project validation — PHP lint, GrumPHP, cache clear, schema validate, PHPUnit, Playwright
triggers:
  - /validate
  - validate
  - run validation
  - run tests
---

# Validate

Run all quality gates before raising a PR. **Never skip any step.**

## Step 1 — Identify Changed Files

```bash
git diff --name-only HEAD
git diff --name-only --cached
```

Categorize files:
- **PHP files** → lint + GrumPHP
- **Twig templates** → check for obvious syntax issues
- **Config/config.php** → PHP lint + cache clear
- **Entity classes** → doctrine:schema:validate
- **Test files** → PHPUnit run

## Step 2 — PHP Lint

Run `php -l` on every changed PHP file:

```bash
git diff --name-only HEAD --cached | grep '\.php$' | xargs -I{} php -l {}
```

If any file fails: **STOP. Fix the syntax error before continuing.** Do not proceed with a broken file.

## Step 3 — GrumPHP Quality Gate

Read `mautic-claude.yml` → `local_dev.quality_command` (default: `composer grumphp run`), then run it:

```bash
composer grumphp run
```

If GrumPHP reports violations: fix them file by file, guided by `rules/custom-plugin-patterns.md`. Re-run after each fix. Do not proceed until exit code is 0.

## Step 4 — Cache Clear

```bash
bin/console cache:clear
```

If this fails (e.g. Config/config.php syntax error, unresolvable service), diagnose and fix the root cause. Do not proceed with a broken cache.

## Step 5 — Doctrine Schema Validate

```bash
bin/console doctrine:schema:validate
```

Acceptable output:
- `[OK] The mapping files are correct.`
- `[OK] The database schema is in sync with the mapping files.`

If the schema is out of sync, show the output and ask the user whether to run `doctrine:schema:update --force` or create a migration. **Do not auto-run destructive schema updates.**

## Step 6 — PHPUnit Tests

Run the plugin's test suite:

```bash
./vendor/bin/phpunit MauticPlugin/ --testdox
```

Or if only testing a specific plugin:

```bash
./vendor/bin/phpunit MauticPlugin/Mautic{Name}/Tests/ --testdox
```

Report: total tests, passed, failed, skipped.

**Hard rule:** If PHPUnit introduces NEW test failures (tests that were passing before your change now fail), **do not raise a PR**. Fix the failures first.

## Step 7 — Playwright E2E Tests (if configured)

Check `mautic-claude.yml` → `playwright.test_dir`. If present and non-empty:

```bash
npx playwright test --reporter=line
```

Also take a screenshot to verify the Mautic UI is reachable:
- Navigate to the base URL from `mautic-claude.yml` → `local_dev.base_url`
- Screenshot: `tests/e2e/screenshots/validate-check.png`

If Playwright tests fail: report which tests failed with error messages. Do not raise a PR.

## Step 8 — Final Gate

Print a summary table:

```
Validation Summary
==================
PHP Lint:          ✓ / ✗ (N files checked)
GrumPHP:           ✓ / ✗
Cache Clear:       ✓ / ✗
Schema Validate:   ✓ / ✗
PHPUnit:           ✓ N passed, 0 failed / ✗ N failed
Playwright:        ✓ / ✗ / ⚠ not configured

PR READY: YES / NO
```

Only output `PR READY: YES` if **all** configured gates pass with no failures.
