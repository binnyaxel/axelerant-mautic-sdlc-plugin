---
name: plugin-scaffolder
description: Scaffold a complete MauticPlugin/ directory structure from plain English — creates Bundle, Config, Entity, EventListener, Controller, Services, Tests
triggers:
  - /plugin-scaffolder
  - scaffold plugin
  - create mautic plugin
  - scaffold mautic plugin
---

# Plugin Scaffolder

Generates the full `MauticPlugin/Mautic{Name}/` directory structure from a plain English description.

## Step 1 — Gather Requirements

Ask the user:
1. **Plugin name** (PascalCase, e.g. `EmailAnalytics`)
2. **What the plugin does** (1-2 sentences)
3. **Does it need a UI?** (routes + controller + Twig templates)
4. **Does it need a database table?** (Doctrine entity)
5. **Does it listen to Mautic events?** Which ones?
6. **Does it integrate with an external API?** (HTTP client service)
7. **Does it need a settings/config form?**

## Step 2 — Present Directory Plan

Show the user the planned structure and wait for their approval before creating any files:

```
MauticPlugin/
└── MauticEmailAnalytics/
    ├── MauticEmailAnalyticsBundle.php
    ├── Config/
    │   └── config.php
    ├── Controller/
    │   └── EmailAnalyticsController.php      [if UI requested]
    ├── Entity/
    │   └── EmailAnalyticsRecord.php          [if entity requested]
    ├── EventListener/
    │   └── EmailAnalyticsSubscriber.php      [if events requested]
    ├── Services/
    │   └── EmailAnalyticsService.php
    ├── Form/
    │   └── EmailAnalyticsSettingsType.php    [if settings form requested]
    └── Tests/
        ├── Integration/
        │   └── EmailAnalyticsServiceTest.php
        └── Functional/
            └── EmailAnalyticsControllerTest.php  [if UI requested]
```

## Step 3 — Generate All Files

Generate complete content for every file (not stubs — real class bodies with method signatures).

### Bundle Class

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticEmailAnalytics;

use Mautic\IntegrationsBundle\Bundle\AbstractPluginBundle;

class MauticEmailAnalyticsBundle extends AbstractPluginBundle
{
}
```

### Config/config.php

Full config array with routes, services, and menu items as per plugin-manifest-builder format. Always include the `name`, `description`, `version`, `author`, `routes`, `services`, `menu`, and `parameters` keys.

### Controller (if UI requested)

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticEmailAnalytics\Controller;

use Mautic\CoreBundle\Controller\CommonController;
use Symfony\Component\HttpFoundation\Response;

class EmailAnalyticsController extends CommonController
{
    public function indexAction(): Response
    {
        return $this->delegateView([
            'viewParameters'  => [],
            'contentTemplate' => '@MauticEmailAnalytics/EmailAnalytics/index.html.twig',
            'passthroughVars' => [
                'activeLink'    => '#mautic_emailanalytics',
                'mauticContent' => 'emailAnalytics',
            ],
        ]);
    }
}
```

### Service Class

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticEmailAnalytics\Services;

use Psr\Log\LoggerInterface;

class EmailAnalyticsService
{
    public function __construct(
        private readonly LoggerInterface $logger,
    ) {
    }
}
```

### Entity (if requested)

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticEmailAnalytics\Entity;

use Mautic\CoreBundle\Doctrine\Mapping\ClassMetadataBuilder;

class EmailAnalyticsRecord
{
    private ?int $id = null;

    public function getId(): ?int
    {
        return $this->id;
    }

    public static function loadMetadata(\Doctrine\ORM\Mapping\ClassMetadata $metadata): void
    {
        $builder = new ClassMetadataBuilder($metadata);
        $builder->setTable('plugin_emailanalytics_record');
        $builder->addId();
    }
}
```

### Event Subscriber (if requested)

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticEmailAnalytics\EventListener;

use Symfony\Component\EventDispatcher\EventSubscriberInterface;

class EmailAnalyticsSubscriber implements EventSubscriberInterface
{
    public function __construct(
        private readonly \MauticPlugin\MauticEmailAnalytics\Services\EmailAnalyticsService $service,
    ) {
    }

    public static function getSubscribedEvents(): array
    {
        return [
            // Fill in based on user-provided event names
        ];
    }
}
```

### Test (always generate at least one)

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticEmailAnalytics\Tests\Integration;

use Mautic\CoreBundle\Test\MauticMysqlTestCase;
use MauticPlugin\MauticEmailAnalytics\Services\EmailAnalyticsService;

/**
 * @group emailanalytics
 * @group integration
 */
class EmailAnalyticsServiceTest extends MauticMysqlTestCase
{
    private EmailAnalyticsService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = self::$container->get(EmailAnalyticsService::class);
    }

    /**
     * @group smoke
     * @group readOnly
     */
    public function testServiceIsInstantiable(): void
    {
        self::assertInstanceOf(EmailAnalyticsService::class, $this->service);
    }
}
```

## Step 4 — Validate After Writing

```bash
# PHP syntax check on all generated files
find MauticPlugin/MauticEmailAnalytics -name "*.php" -exec php -l {} \;

# Clear cache and validate
bin/console cache:clear
bin/console doctrine:schema:validate
```

Fix any errors before reporting completion.

## Step 5 — Confirm with User

List all created files. Ask if the user wants to proceed with implementation or make adjustments.

## Critical Rules

- `declare(strict_types=1)` on every PHP file.
- Use constructor property promotion (`private readonly`) for all injected services.
- Test files MUST extend `MauticMysqlTestCase` — never `KernelTestCase` or `WebTestCase`.
- Never create files outside `MauticPlugin/Mautic{Name}/`.
- Never hardcode environment-specific values — use Mautic parameter bag.
- Run `php -l` on every generated file immediately after writing.
