# Mautic Custom Plugin Patterns

These conventions apply to all code generated or modified under `MauticPlugin/`.

## Namespace Convention

```
MauticPlugin\Mautic{Name}\
```

`{Name}` is PascalCase (e.g. `EmailAnalytics`, `LeadImporter`, `WebhookReceiver`).

The directory structure mirrors the namespace:
```
MauticPlugin/
└── MauticEmailAnalytics/      ← maps to MauticPlugin\MauticEmailAnalytics\
    ├── MauticEmailAnalyticsBundle.php
    ├── Config/config.php
    ├── Entity/
    ├── EventListener/
    ├── Services/
    └── Tests/
```

## File Header

Every PHP file must begin with:

```php
<?php

declare(strict_types=1);
```

No exceptions. This is enforced by GrumPHP.

## Constructor Injection

Always use constructor injection. **Never** use `$this->container->get()`.

```php
// Correct — constructor injection with property promotion
public function __construct(
    private readonly LeadModel $leadModel,
    private readonly LoggerInterface $logger,
) {
}

// Wrong — service locator anti-pattern
$leadModel = $this->container->get('mautic.model.lead');
```

## Doctrine — Repository Pattern

Never write raw SQL. Use Doctrine DQL or QueryBuilder with bound parameters:

```php
// Correct — parameterised QueryBuilder
$qb = $this->em->createQueryBuilder()
    ->select('e')
    ->from(MyEntity::class, 'e')
    ->where('e.status = :status')
    ->setParameter('status', 'active');
$results = $qb->getQuery()->getResult();

// Wrong — raw SQL with concatenation (SQL injection risk)
$this->em->getConnection()->query("SELECT * FROM my_table WHERE status = '" . $status . "'");
```

## Event Subscribers

Implement `Symfony\Component\EventDispatcher\EventSubscriberInterface`. Register in `Config/config.php` under `services.events` with the `kernel.event_subscriber` tag.

```php
class MySubscriber implements EventSubscriberInterface
{
    public static function getSubscribedEvents(): array
    {
        return [
            'mautic.lead_post_save' => ['onLeadPostSave', 0],
        ];
    }

    public function onLeadPostSave(LeadEvent $event): void
    {
        // implementation
    }
}
```

## Form Types

Extend `Symfony\Component\Form\AbstractType`. Register under `services.forms` in `Config/config.php`.

## Logging

Inject `Psr\Log\LoggerInterface` via constructor. Never use `error_log()`, `var_dump()`, or `print_r()` in production code.

```php
$this->logger->error('Operation failed', ['exception' => $e, 'context' => $context]);
```

## Return Types and Type Hints

All public and protected methods must declare return types and parameter types. No untyped `mixed` unless unavoidable.

```php
// Correct
public function getById(int $id): ?MyEntity

// Wrong
public function getById($id)
```

## Configuration Parameters

Read configurable values from Mautic's `ParameterBag` or environment variables. Never hardcode environment-specific values.

```php
// Correct
$apiKey = $this->coreParametersHelper->get('my_plugin_api_key');

// Wrong — hardcoded
$apiKey = 'sk-abc123-production-key';
```

## Entity Table Naming

Table names use `plugin_` prefix and snake_case:

```
plugin_emailanalytics_record
plugin_leadimporter_import
plugin_webhookreceiver_event
```

Never reuse Mautic core table names.

## Array Syntax

Always use `[]`. Never use `array()`.

```php
// Correct
$config = ['key' => 'value'];

// Wrong
$config = array('key' => 'value');
```
