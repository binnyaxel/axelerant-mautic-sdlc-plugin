# API Integration Patterns for Mautic Plugins

## Layered Architecture

```
Controller / Event Subscriber / Console Command / Cron
        ↓
Business Logic Service  (MauticPlugin\{Name}\Services\{Name}Service)
        ↓
API Client Class        (MauticPlugin\{Name}\Integration\{Name}Client)
        ↓
Symfony HttpClient      (Symfony\Contracts\HttpClient\HttpClientInterface)
```

Each layer has one responsibility. The API Client only handles HTTP. The Service handles business logic. Controllers/Subscribers only orchestrate.

## HTTP Client — Use Symfony HttpClient

Inject `Symfony\Contracts\HttpClient\HttpClientInterface` via constructor.

```php
<?php

declare(strict_types=1);

namespace MauticPlugin\MauticMyPlugin\Integration;

use Psr\Log\LoggerInterface;
use Symfony\Contracts\HttpClient\Exception\TransportExceptionInterface;
use Symfony\Contracts\HttpClient\HttpClientInterface;

class MyPluginClient
{
    private const BASE_URL = 'https://api.example.com/v1';

    public function __construct(
        private readonly HttpClientInterface $httpClient,
        private readonly LoggerInterface $logger,
        private readonly string $apiKey,
    ) {
    }

    /**
     * @return array<string, mixed>
     */
    public function fetchItems(string $endpoint): array
    {
        try {
            $response = $this->httpClient->request('GET', self::BASE_URL . $endpoint, [
                'headers' => [
                    'Authorization' => 'Bearer ' . $this->apiKey,
                    'Accept'        => 'application/json',
                ],
                'timeout' => 30,
            ]);

            return $response->toArray();
        } catch (TransportExceptionInterface $e) {
            $this->logger->error('API transport error: ' . $e->getMessage(), [
                'endpoint' => $endpoint,
            ]);
            throw new \RuntimeException('API unavailable: ' . $e->getMessage(), 0, $e);
        }
    }
}
```

## Authentication Methods

| Method | Implementation |
|--------|---------------|
| Bearer token | `'Authorization' => 'Bearer ' . $token` |
| API key in header | `'X-API-Key' => $apiKey` |
| Basic auth | `'Authorization' => 'Basic ' . base64_encode($user . ':' . $pass)` |
| OAuth 2.0 | Use `league/oauth2-client` via composer; store tokens in Mautic cache |
| Query param | `'query' => ['api_key' => $apiKey]` in request options |

## Error Handling

Always catch both transport and HTTP exceptions. Log with context. Never expose credentials in error messages.

```php
use Symfony\Contracts\HttpClient\Exception\HttpExceptionInterface;
use Symfony\Contracts\HttpClient\Exception\TransportExceptionInterface;

try {
    $response = $this->httpClient->request('POST', $url, $options);
    return $response->toArray();
} catch (HttpExceptionInterface $e) {
    // 4xx / 5xx responses
    $this->logger->warning('API returned error status', [
        'status'   => $e->getResponse()->getStatusCode(),
        'endpoint' => $url,
    ]);
    throw new \RuntimeException('API returned error: ' . $e->getResponse()->getStatusCode());
} catch (TransportExceptionInterface $e) {
    // Network failure, timeout, etc.
    $this->logger->error('API transport failure', ['exception' => $e->getMessage()]);
    throw new \RuntimeException('API unreachable');
}
```

## Configuration Storage

Store API credentials in Mautic integration configuration, not hardcoded:

```php
// In the Service class — read from Mautic's CoreParametersHelper
public function __construct(
    private readonly \Mautic\CoreBundle\Helper\CoreParametersHelper $parametersHelper,
    private readonly MyPluginClient $client,
) {
}

private function getApiKey(): string
{
    return (string) $this->parametersHelper->get('myplugin_api_key', '');
}
```

## Required Composer Dependencies

Add to the project's `composer.json` when using Symfony HttpClient standalone:

```json
{
    "require": {
        "symfony/http-client": "^6.4 || ^7.0"
    }
}
```

Mautic 5.x typically already ships with `symfony/http-client` — check before adding.

## Service Registration in config.php

Register the API client and service with proper injection:

```php
'other' => [
    'mautic.plugin.myplugin.api_client' => [
        'class'     => \MauticPlugin\MauticMyPlugin\Integration\MyPluginClient::class,
        'arguments' => [
            '@http_client',
            '@logger',
            '%myplugin_api_key%',   // parameter from parameters.yml or plugin parameters
        ],
    ],
    'mautic.plugin.myplugin.service' => [
        'class'     => \MauticPlugin\MauticMyPlugin\Services\MyPluginService::class,
        'arguments' => [
            '@mautic.plugin.myplugin.api_client',
            '@logger',
        ],
    ],
],
```

## Testing API Clients

Mock the `HttpClientInterface` in unit tests. Use `MauticMysqlTestCase` for integration tests with the real container:

```php
public function testClientHandlesTransportError(): void
{
    $mockHttp = $this->createMock(\Symfony\Contracts\HttpClient\HttpClientInterface::class);
    $mockHttp->method('request')
        ->willThrowException(new \Symfony\Component\HttpClient\Exception\TransportException('timeout'));

    $client = new MyPluginClient($mockHttp, $this->createMock(\Psr\Log\LoggerInterface::class), 'key');

    $this->expectException(\RuntimeException::class);
    $client->fetchItems('/test');
}
```
