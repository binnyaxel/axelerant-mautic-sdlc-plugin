# Test Examples for Mautic Plugins

## PHPUnit: Testing a Service That Uses the EntityManager

```php
public function testPersistsEntity(): void
{
    $entity = new MyEntity();
    $entity->setName('Test Record');

    /** @var EntityManagerInterface $em */
    $em = self::$container->get('doctrine.orm.entity_manager');
    $em->persist($entity);
    $em->flush();

    $repo = $em->getRepository(MyEntity::class);
    $found = $repo->find($entity->getId());

    self::assertNotNull($found);
    self::assertSame('Test Record', $found->getName());
}
```

## PHPUnit: Testing an Event Subscriber Is Registered

```php
public function testSubscriberIsRegistered(): void
{
    /** @var EventDispatcherInterface $dispatcher */
    $dispatcher = self::$container->get('event_dispatcher');
    $listeners  = $dispatcher->getListeners('mautic.lead_post_save');

    $listenerClasses = array_map(
        static fn (array $l): string => get_class($l[0]),
        $listeners
    );

    self::assertContains(MyFeatureSubscriber::class, $listenerClasses);
}
```

## PHPUnit: Testing an API Client with a Mock HTTP Client

```php
public function testFetchDataReturnsArray(): void
{
    $mockResponse = $this->createMock(\Symfony\Contracts\HttpClient\ResponseInterface::class);
    $mockResponse->method('toArray')->willReturn(['key' => 'value']);

    $mockHttp = $this->createMock(\Symfony\Contracts\HttpClient\HttpClientInterface::class);
    $mockHttp->method('request')->willReturn($mockResponse);

    $client = new MyApiClient($mockHttp, $this->createMock(\Psr\Log\LoggerInterface::class));
    $result = $client->fetchData('/endpoint');

    self::assertSame(['key' => 'value'], $result);
}
```

## PHPUnit: Functional — Testing a Form Submission

```php
public function testFormSubmitSavesSettings(): void
{
    $crawler = $this->client->request('GET', '/my-feature/settings');
    self::assertResponseIsSuccessful();

    $form = $crawler->selectButton('Save')->form([
        'my_feature_settings[apiKey]' => 'test-api-key',
    ]);

    $this->client->submit($form);
    self::assertResponseRedirects();

    // Verify it was actually saved
    $this->client->followRedirect();
    self::assertSelectorContains('.alert-success', 'Settings saved');
}
```

## Playwright: Form Submission Test

```typescript
test('submits settings form @regression @mutates', async ({ page }) => {
    await page.goto('/s/my-feature/settings');
    await page.getByLabel('API Key').fill('test-key-12345');
    await page.getByRole('button', { name: 'Save' }).click();
    await expect(page.getByText('Settings saved')).toBeVisible();
});
```

## Playwright: Navigation and Permissions Test

```typescript
test('admin can access plugin page @smoke @readOnly', async ({ page }) => {
    await page.goto('/s/my-feature');
    await expect(page).toHaveURL(/\/s\/my-feature/);
    await expect(page.getByRole('heading')).toBeVisible();
});

test('unauthenticated user is redirected @regression @readOnly', async ({ page }) => {
    // Do NOT call loginAsMauticAdmin — test unauthenticated access
    await page.goto('/s/my-feature');
    await expect(page).toHaveURL(/\/login/);
});
```
