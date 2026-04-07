---
name: plugin-manifest-builder
description: Generate Mautic plugin manifest files — Config/config.php, Entity stubs, EventListener stubs, and Bundle class — from natural language
triggers:
  - /plugin-manifest-builder
  - build plugin manifest
  - generate plugin config
  - generate plugin manifest
---

# Plugin Manifest Builder

Generates the structural files for a Mautic plugin from a natural language description.

## Inputs Required

Ask the user for:
1. **Plugin name** (PascalCase, e.g. `EmailAnalytics` → namespace `MauticPlugin\MauticEmailAnalytics`)
2. **What the plugin does** (plain English)
3. **Routes needed** — list of URL paths + controller actions (if any; skip if no UI)
4. **Services to register** — class names + their injected dependencies
5. **Menu items** — label, route name, icon class (remix icon, e.g. `ri-settings-3-line`)
6. **Doctrine entities needed** — name + fields with types
7. **Events to listen to** — Mautic event names (e.g. `mautic.lead_post_save`, `mautic.email_on_send`)

## Output Files

For plugin name `MyFeature`, generate these files under `MauticPlugin/MauticMyFeature/`:

### 1. `MauticMyFeatureBundle.php`

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticMyFeature;

use Mautic\IntegrationsBundle\Bundle\AbstractPluginBundle;

class MauticMyFeatureBundle extends AbstractPluginBundle
{
}
```

### 2. `Config/config.php`

```php
<?php

declare(strict_types=1);

return [
    'name'        => 'My Feature',
    'description' => 'Description provided by user.',
    'version'     => '1.0.0',
    'author'      => 'Axelerant',

    'routes' => [
        'main' => [
            // Example — replace with actual routes from user input:
            'mautic_myfeature_index' => [
                'path'       => '/my-feature',
                'controller' => 'MauticPlugin\MauticMyFeature\Controller\MyFeatureController::indexAction',
            ],
        ],
        'api'    => [],
        'public' => [],
    ],

    'services' => [
        'events' => [
            'mautic.plugin.myfeature.subscriber' => [
                'class'     => \MauticPlugin\MauticMyFeature\EventListener\MyFeatureSubscriber::class,
                'arguments' => [],
                'tags'      => [
                    ['name' => 'kernel.event_subscriber'],
                ],
            ],
        ],
        'forms'   => [],
        'helpers' => [],
        'other'   => [
            'mautic.plugin.myfeature.service' => [
                'class'     => \MauticPlugin\MauticMyFeature\Services\MyFeatureService::class,
                'arguments' => ['@logger'],
            ],
        ],
    ],

    'menu' => [
        'main' => [
            'items' => [
                'mautic.plugin.myfeature.menu' => [
                    'id'        => 'mautic_myfeature',
                    'iconClass' => 'ri-settings-3-line',
                    'access'    => 'plugin:myfeature:index:view',
                    'route'     => 'mautic_myfeature_index',
                    'priority'  => 60,
                ],
            ],
        ],
    ],

    'parameters' => [],
];
```

### 3. Entity stub — `Entity/MyEntity.php`

For each entity requested:

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticMyFeature\Entity;

use Doctrine\ORM\Mapping as ORM;
use Mautic\CoreBundle\Doctrine\Mapping\ClassMetadataBuilder;

class MyEntity
{
    private ?int $id = null;

    // Add fields from user input here.

    public function getId(): ?int
    {
        return $this->id;
    }

    public static function loadMetadata(\Doctrine\ORM\Mapping\ClassMetadata $metadata): void
    {
        $builder = new ClassMetadataBuilder($metadata);
        $builder->setTable('plugin_myfeature_entity');
        $builder->addId();
        // Map additional fields here.
    }
}
```

### 4. Event subscriber stub — `EventListener/MyFeatureSubscriber.php`

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticMyFeature\EventListener;

use Symfony\Component\EventDispatcher\EventSubscriberInterface;

class MyFeatureSubscriber implements EventSubscriberInterface
{
    public static function getSubscribedEvents(): array
    {
        return [
            // 'mautic.lead_post_save' => ['onLeadPostSave', 0],
        ];
    }

    // public function onLeadPostSave(LeadEvent $event): void {}
}
```

## Post-Generation Steps

After writing all files:

```bash
# 1. PHP syntax check on every generated file
find MauticPlugin/MauticMyFeature -name "*.php" -exec php -l {} \;

# 2. Clear cache to pick up new bundle
bin/console cache:clear

# 3. Validate schema (shows new tables that need to be created)
bin/console doctrine:schema:validate
```

Present all output to the user.

## Critical Rules

1. **`declare(strict_types=1)`** on every PHP file — no exceptions.
2. **Namespace must match directory exactly** — `MauticPlugin\Mautic{Name}` maps to `MauticPlugin/Mautic{Name}/`.
3. **Table names** use snake_case with `plugin_` prefix (e.g. `plugin_myfeature_records`).
4. **Route names** use `mautic_` prefix in lowercase snake_case.
5. **Never hardcode credentials** — use Mautic's parameter bag or environment variables.
6. **Never generate UUIDs** or hardcode numeric IDs in config.
7. **Present all generated files to the user for review before writing to disk.**
8. **Do not auto-run `doctrine:schema:update --force`** — show the diff and ask.

## Post-Generation Checklist

- [ ] `php -l` passes on all generated files
- [ ] `bin/console cache:clear` succeeds
- [ ] `bin/console doctrine:schema:validate` runs without fatal errors
- [ ] User has reviewed and approved all generated files
