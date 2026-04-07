---
name: test-writer
description: Generate PHPUnit integration/functional tests using MauticMysqlTestCase and Playwright E2E tests for Mautic plugins
triggers:
  - /test-writer
  - write tests
  - generate tests
  - add tests
---

# Test Writer

Generates PHPUnit integration tests and Playwright E2E tests for Mautic plugins.

---

## PHPUnit Tests

### Base Class — Always Use MauticMysqlTestCase

All plugin tests MUST extend `Mautic\CoreBundle\Test\MauticMysqlTestCase`.

**Never use:**
- `Symfony\Bundle\FrameworkBundle\Test\KernelTestCase`
- `Symfony\Bundle\FrameworkBundle\Test\WebTestCase`
- `PHPUnit\Framework\TestCase` (for integration tests that need DB or container)

### File Location

Tests live under `MauticPlugin/Mautic{Name}/Tests/`:
- `Tests/Unit/` — pure unit tests with no DB or container (may use `PHPUnit\Framework\TestCase`)
- `Tests/Integration/` — tests requiring the Symfony container or database
- `Tests/Functional/` — tests requiring the HTTP test client

### Integration Test Template

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticMyFeature\Tests\Integration;

use Mautic\CoreBundle\Test\MauticMysqlTestCase;
use MauticPlugin\MauticMyFeature\Services\MyFeatureService;

/**
 * @group mymfeature
 * @group integration
 */
class MyFeatureServiceTest extends MauticMysqlTestCase
{
    private MyFeatureService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = self::$container->get(MyFeatureService::class);
    }

    /**
     * @group smoke
     * @group readOnly
     */
    public function testServiceIsInstantiable(): void
    {
        self::assertInstanceOf(MyFeatureService::class, $this->service);
    }

    /**
     * @group regression
     * @group mutates
     */
    public function testCreatesRecord(): void
    {
        // Arrange
        $input = ['name' => 'Test Record'];

        // Act
        $result = $this->service->create($input);

        // Assert
        self::assertNotNull($result->getId());
        self::assertSame('Test Record', $result->getName());
    }
}
```

### Functional (HTTP) Test Template

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticMyFeature\Tests\Functional;

use Mautic\CoreBundle\Test\MauticMysqlTestCase;

/**
 * @group mymfeature
 * @group functional
 */
class MyFeatureControllerTest extends MauticMysqlTestCase
{
    /**
     * @group smoke
     * @group readOnly
     */
    public function testIndexPageLoads(): void
    {
        $this->client->request('GET', '/my-feature');
        self::assertResponseIsSuccessful();
    }

    /**
     * @group regression
     * @group readOnly
     */
    public function testUnauthenticatedRedirectsToLogin(): void
    {
        $this->client->followRedirects(false);
        // Create a fresh unauthenticated client
        $client = static::createClient();
        $client->request('GET', '/my-feature');
        self::assertResponseRedirects();
    }
}
```

### Mandatory Test Tags

Use PHPDoc `@group` annotations on every test class and method:

| Tag | Meaning |
|-----|---------|
| `@group smoke` | Critical path — must pass before anything |
| `@group regression` | Prevents known bugs from returning |
| `@group readOnly` | No DB writes — safe to run in parallel |
| `@group mutates` | Writes to DB — run sequentially |
| `@group integration` | Requires Symfony container + DB |
| `@group functional` | Requires HTTP test client |
| `@group unit` | No external dependencies |

### Running Tests

```bash
# All plugin tests
./vendor/bin/phpunit MauticPlugin/MauticMyFeature/Tests/ --testdox

# Only smoke tests
./vendor/bin/phpunit MauticPlugin/MauticMyFeature/Tests/ --group smoke

# Single test class
./vendor/bin/phpunit MauticPlugin/MauticMyFeature/Tests/Integration/MyFeatureServiceTest.php --testdox
```

---

## Playwright E2E Tests

### File Location

`tests/e2e/` (or value from `mautic-claude.yml` → `playwright.test_dir`)

Organize by feature area:
- `tests/e2e/smoke/` — login, navigation basics
- `tests/e2e/features/` — plugin-specific workflows
- `tests/e2e/forms/` — form submission tests

### Shared Auth Helper — Always Reuse

Create once at `tests/e2e/helpers/auth.ts`. **Never duplicate login code across test files.**

```typescript
// tests/e2e/helpers/auth.ts
import { Page } from '@playwright/test';

export async function loginAsMauticAdmin(page: Page): Promise<void> {
    await page.goto('/login');
    await page.getByLabel('Username').fill(process.env.MAUTIC_ADMIN_USER ?? 'admin');
    await page.getByLabel('Password').fill(process.env.MAUTIC_ADMIN_PASS ?? 'mautic');
    await page.getByRole('button', { name: 'Login' }).click();
    await page.waitForURL('**/s/dashboard');
}
```

### E2E Test Template

```typescript
import { test, expect } from '@playwright/test';
import { loginAsMauticAdmin } from '../helpers/auth';

test.describe('My Feature Plugin', () => {
    test.beforeEach(async ({ page }) => {
        await loginAsMauticAdmin(page);
    });

    test('navigates to plugin page @smoke', async ({ page }) => {
        await page.getByRole('navigation').getByText('My Feature').click();
        await expect(page).toHaveURL(/\/my-feature/);
        await expect(page.getByRole('heading', { name: 'My Feature' })).toBeVisible();
    });

    test('displays correct content @regression', async ({ page }) => {
        await page.goto('/my-feature');
        await expect(page.getByRole('main')).toBeVisible();
    });
});
```

### Selector Priority (use in this order)

1. `getByRole()` — semantic, preferred
2. `getByLabel()` — form fields
3. `getByText()` — text content
4. `getByTestId()` — `data-testid` attributes
5. CSS selectors — last resort only

---

## Coverage Requirements

- Every **public method** in a Service class → at least one integration test
- Every **Controller action** → at least one functional test
- Every **event subscriber handler** → at least one test verifying it's invoked
- **Happy path + at least one failure/edge case** per method
- New tests must not break any existing passing tests
