---
name: code-quality-fixer
description: Resolve code quality violations in Mautic plugins — PHPStan, PHPCS (PSR-12), yamllint. Only modifies MauticPlugin/ directory.
triggers:
  - /code-quality-fixer
  - fix code quality
  - fix linting
  - fix quality violations
---

# Code Quality Fixer

Resolves code quality violations in Mautic plugin code.

**Scope:** Only modifies files under `MauticPlugin/`. Never touches core, vendor, or project config files.

## Step 1 — Identify All Violations

Run each tool and capture full output:

```bash
# PHPStan (level 6 minimum; adjust if project uses higher)
./vendor/bin/phpstan analyse MauticPlugin/ --level=6 --error-format=table 2>&1

# PHPCS — PSR-12 standard
./vendor/bin/phpcs MauticPlugin/ --standard=PSR12 --extensions=php 2>&1

# yamllint — any YAML files in plugins
find MauticPlugin/ -name "*.yml" -exec yamllint {} \; 2>&1 || echo "yamllint not available"
```

Read `mautic-claude.yml` → `local_dev.quality_command` first; if set, run that instead of the above.

## Step 2 — Categorize Violations

Group by type before fixing:

| Category | Tool | Common Fix |
|----------|------|------------|
| Missing return type | PHPStan | Add `: returnType` to method signatures |
| Missing parameter type | PHPStan | Add type hints to parameters |
| Null not in type | PHPStan | Use `?Type` or add null check |
| Missing docblock | PHPCS | Add `@param` / `@return` annotations |
| Indentation / spacing | PHPCS | Auto-fix with phpcbf |
| Array syntax `array()` | PHPCS | Replace with `[]` |
| Service container injection | PHPStan/review | Refactor to constructor injection |
| YAML indentation | yamllint | Fix indentation (2 spaces) |

## Step 3 — Auto-Fix Where Safe

```bash
# phpcbf fixes indentation, spacing, array syntax, and many formatting issues safely
./vendor/bin/phpcbf MauticPlugin/ --standard=PSR12 --extensions=php
```

After auto-fix, re-run PHPCS and note remaining violations.

## Step 4 — Fix Remaining Violations Manually

Fix file by file. After each file, run `php -l {file}` to verify syntax, then re-run the relevant tool.

### PHPStan Fix Patterns

**Missing return type:**
```php
// Before
public function getItems()

// After
public function getItems(): array
```

**Null not in type:**
```php
// Before
public function findOne(int $id): MyEntity

// After
public function findOne(int $id): ?MyEntity
```

**Container injection anti-pattern:**
```php
// Before (wrong)
$service = $this->container->get('my.service');

// After (correct) — add to constructor
public function __construct(
    private readonly MyService $myService,
) {
}
```

**Missing strict types:**
```php
// Before (file missing declaration)
<?php

namespace MauticPlugin\...

// After
<?php

declare(strict_types=1);

namespace MauticPlugin\...
```

### PHPCS Fix Patterns

**Short array syntax:**
```php
// Before
$data = array('key' => 'value');

// After
$data = ['key' => 'value'];
```

**Missing docblock on public method:**
```php
/**
 * @param string $name
 *
 * @return string
 */
public function process(string $name): string
```

## Step 5 — Final Verification

```bash
composer grumphp run
```

Expected: exit code 0. If violations remain, repeat Steps 3-4 until clean.

Also run PHP lint on all modified files:
```bash
git diff --name-only | grep '\.php$' | xargs -I{} php -l {}
```

## Critical Rules

- **Never modify files outside `MauticPlugin/`.**
- **Never use `@suppress`, `/** @phpstan-ignore-line */`, or `// phpcs:ignore`** to silence violations — fix the root cause.
- **Never remove type annotations** — only add them where missing.
- **Never use `array()` syntax** — always use `[]`.
- After every fix, run `php -l` on the modified file before moving to the next.
- Do not proceed to PR if GrumPHP exit code is non-zero.
