# Plugin Manifest Patterns (Config/config.php)

The plugin manifest is a PHP file at `MauticPlugin/Mautic{Name}/Config/config.php` that returns an array defining the plugin's routes, services, menu items, and parameters.

## Required Top-Level Keys

```php
<?php

declare(strict_types=1);

return [
    'name'        => 'Human Readable Plugin Name',   // required
    'description' => 'What this plugin does',         // required
    'version'     => '1.0.0',                         // required, semver
    'author'      => 'Axelerant',                     // required

    'routes'     => [...],    // required (may have empty sub-arrays)
    'services'   => [...],    // required (may have empty sub-arrays)
    'menu'       => [...],    // required (may have empty sub-arrays)
    'parameters' => [],       // required (may be empty)
];
```

## Route Naming Convention

Pattern: `mautic_{pluginname}_{action}` — lowercase, snake_case.

```php
'routes' => [
    'main' => [
        // Authenticated routes (shown in main app navigation area)
        'mautic_myplugin_index' => [
            'path'       => '/my-plugin',
            'controller' => 'MauticPlugin\MauticMyPlugin\Controller\MyPluginController::indexAction',
        ],
        'mautic_myplugin_settings' => [
            'path'       => '/my-plugin/settings',
            'controller' => 'MauticPlugin\MauticMyPlugin\Controller\SettingsController::editAction',
            'method'     => ['GET', 'POST'],
        ],
    ],
    'api'    => [],   // REST API endpoints (prefix: /api)
    'public' => [],   // Unauthenticated / public-facing routes
],
```

## Service Registration

```php
'services' => [
    'events' => [
        // Event subscribers — must have kernel.event_subscriber tag
        'mautic.plugin.myplugin.subscriber' => [
            'class'     => \MauticPlugin\MauticMyPlugin\EventListener\MySubscriber::class,
            'arguments' => ['@mautic.model.lead', '@logger'],
            'tags'      => [
                ['name' => 'kernel.event_subscriber'],
            ],
        ],
    ],
    'forms' => [
        // Form types
        'mautic.plugin.myplugin.form.settings' => [
            'class'     => \MauticPlugin\MauticMyPlugin\Form\MyPluginSettingsType::class,
            'arguments' => [],
            'tags'      => [
                ['name' => 'form.type'],
            ],
        ],
    ],
    'helpers' => [],
    'other'   => [
        // Services (repositories, API clients, business logic)
        'mautic.plugin.myplugin.service' => [
            'class'     => \MauticPlugin\MauticMyPlugin\Services\MyPluginService::class,
            'arguments' => ['@http_client', '@logger'],
        ],
        'mautic.plugin.myplugin.repository' => [
            'class'     => \MauticPlugin\MauticMyPlugin\Entity\MyEntityRepository::class,
            'factory'   => ['@doctrine.orm.entity_manager', 'getRepository'],
            'arguments' => [\MauticPlugin\MauticMyPlugin\Entity\MyEntity::class],
        ],
    ],
],
```

## Menu Items

```php
'menu' => [
    'main' => [
        'items' => [
            'mautic.plugin.myplugin.menu.index' => [
                'id'        => 'mautic_myplugin',
                'iconClass' => 'ri-plug-line',          // Remix Icons class
                'access'    => 'plugin:myplugin:index:view',
                'route'     => 'mautic_myplugin_index',
                'priority'  => 60,                      // higher = appears lower in nav
            ],
        ],
    ],
],
```

## Parameters

Declare plugin-specific parameters here (not secrets — those go in parameters.yml):

```php
'parameters' => [
    'myplugin_enabled'     => true,
    'myplugin_batch_size'  => 100,
    'myplugin_api_timeout' => 30,
],
```

## Critical Rules

1. **Never generate UUIDs** in config.php.
2. **Never hardcode environment-specific values** (base URLs, credentials, hostnames).
3. **Route names must be globally unique** — always prefix with `mautic_{pluginname}_`.
4. **Service IDs must be globally unique** — always prefix with `mautic.plugin.{pluginname}.`.
5. **Table names** use `plugin_` prefix in snake_case — never reuse core table names.
6. **After modifying config.php**, always run `bin/console cache:clear` before testing.
