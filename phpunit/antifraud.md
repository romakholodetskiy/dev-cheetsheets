# antifraud — как тестировать

Проект: `~/PhpstormProjects/antifraud`  
Код приложения: `project/`  
PHP: **8.5**  
PHPUnit: **11.5** (`project/vendor/bin/phpunit`)  
Конфиг: `project/phpunit.dist.xml`

## Архитектура тестов

```
┌─────────────────────────────────────────────────────────────┐
│  Unit (tests/Unit/)                                         │
│  TestCase, моки, без kernel, без БД                         │
│  Handlers, DTO, validators, domain entities, serializers    │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│  Integration (tests/Integration/)                           │
│  KernelTestCase / BaseIntegrationTestCase                   │
│  Реальная PostgreSQL, DAMA rollback транзакций              │
│  Репозитории, criterion matchers, projection handlers       │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│  Functional (tests/Functional/)                             │
│  WebTestCase / BaseWebTestCase                              │
│  HTTP → контроллеры, auth, JSON API                         │
│  Фикстуры через AlertIntegrationFixtureFactory + EM         │
└─────────────────────────────────────────────────────────────┘
```

## Где запускать

Тесты с БД нужно гонять **внутри Docker**, где доступны `postgres-antifraud` и сервисы по hostname из `.env.test`.

```bash
cd ~/PhpstormProjects/antifraud

# поднять окружение
docker compose up -d

# shell в PHP-контейнере (WORKDIR обычно /app = project/)
docker compose exec php-antifraud sh
```

Все команды ниже — **из `project/`** (`/app` в контейнере).

Unit-тесты без БД можно запускать и локально с хоста, если установлены зависимости:

```bash
cd ~/PhpstormProjects/antifraud/project
./vendor/bin/phpunit -c phpunit.dist.xml --testsuite=unit
```

## Подготовка test-окружения

### 1. Переменные — `.env.test`

Ключевое:

```dotenv
KERNEL_CLASS='Application\Kernel'
APP_SECRET='$ecretf0rt3st'
DATABASE_URL="postgresql://user:password@postgres-antifraud:5432/antifraud_service?serverVersion=17.9&charset=utf8"
CENTRIFUGO_ENABLED=false
```

`bootstrap.php` грузит `.env` + `.env.test` через Symfony Dotenv.

### 2. Test-БД и схема

Doctrine в `test` env добавляет суффикс к имени БД:

```yaml
# config/packages/doctrine.yaml
when@test:
  doctrine:
    dbal:
      dbname_suffix: '_test%env(default::TEST_TOKEN)%'
```

Итоговая БД: `antifraud_service_test` (без `TEST_TOKEN`).

Полная пересборка (из README проекта):

```bash
bin/console doctrine:database:drop --force --env=test \
  && bin/console doctrine:database:create --env=test \
  && bin/console doctrine:migrations:migrate --no-interaction --env=test \
  && bin/console doctrine:fixtures:load --no-interaction --env=test
```

**Fixtures** создают admin для логина в functional-тестах:

| Константа | Значение |
|-----------|----------|
| `AdminFixtures::ADMIN_LOGIN` | `admin` |
| `AdminFixtures::ADMIN_PASSWORD` | `qwerty` |

### 3. JWT keys для test

```bash
bin/console lexik:jwt:generate-keypair --overwrite --no-interaction --env=test
```

Пути из `.env.test`: `config/jwt/private.pem`, `config/jwt/public.pem`.

## DAMA Doctrine Test Bundle

Подключён в `phpunit.dist.xml` и `config/bundles.php` (`test` only).

**Что делает:** оборачивает каждый тест в транзакцию и откатывает после `tearDown`. Данные не накапливаются между тестами.

**Важно:**

- Integration/functional тесты могут `persist` + `flush` — после теста всё откатится.
- Не нужно вручную чистить таблицы между тестами.
- `doctrine:fixtures:load` нужен для **базовых** данных (admin), которые живут вне транзакции теста — загружаются один раз при подготовке БД.

## Messenger в test

`config/packages/test/messenger.yaml` — все транспорты на `sync://`:

- `event_bus`, `player_events`, `payment_events`, `alert_evaluation`, `alert_realtime`

Сообщения обрабатываются синхронно в том же процессе — удобно для integration без Rabbit.

## Test-only DI (`config/services_test.yaml`)

Подмены для тестов:

| Сервис | Замена |
|--------|--------|
| `OperatorRegistryInterface` | `Tests\Mock\Registry\OperatorRegistryMock` |
| `PlayerRiskMarkersOperatorServiceInterface` | `PlayerRiskMarkersOperatorServiceStub` |
| `AlertIntegrationFixtureFactory` | public, autowire |

В functional-тестах можно переопределить контейнер:

```php
protected function configureTestContainer(): void
{
    // static::getContainer()->set(SomeInterface::class, $stub);
}
```

## Базовые классы проекта

### `BaseWebTestCase` (functional)

```php
final class AlertIncidentControllerTest extends BaseWebTestCase
{
    public function testSomething(): void
    {
        $client = $this->getAuthorizedClient(); // login + Bearer + Accept: json
        $client->request('GET', '/api/v1/antifraud/alert-incidents/active');
        // ...
    }
}
```

Хелперы:

| Метод | Назначение |
|-------|------------|
| `getAuthorizedClient()` | Login admin → JWT → JSON headers |
| `loginAsAdmin()` | Только токен |
| `addOperatorHeader($operatorId)` | `X-Operator-Id` |
| `decodeJson()` / `encodeJson()` | JSON с `JSON_THROW_ON_ERROR` |
| `assertSameJsonResponseContent()` | Сравнение JSON ответа |
| `createJwtToken()` | JWT для player endpoints |

`setUp()`:

1. `createClient()`
2. `configureTestContainer()` — hook для подмен
3. `AlertIntegrationFixtureFactory` из контейнера

Префикс API: `/api/v1/antifraud/...`

### `BaseIntegrationTestCase`

```php
final class AlertIncidentRepositoryTest extends BaseIntegrationTestCase
{
    public function testInsert(): void
    {
        [$operator, $player] = $this->alertFixtures->persistOperatorWithPlayer(
            $this->entityManager,
            'operator-code',
            12345,
        );
        // ...
    }
}
```

Даёт: `EntityManagerInterface`, `AlertIntegrationFixtureFactory`.

### `AlertIntegrationFixtureFactory`

Фабрика тестовых данных для alert-модуля:

- `persistOperatorWithPlayer()`
- `persistOperatorWithPlayerAndPerson()`
- `createRule()`
- `createIncident()`
- `paymentDepositSucceededSourceEventKey()` — ключ source event

Используется и в integration, и в functional тестах.

## Примеры по типам

### Unit — handler с моками

```php
$repository = $this->createMock(AlertIncidentRepositoryInterface::class);
$repository->expects($this->once())->method('findById')->willReturn($incident);

$result = (new ProcessAlertIncidentHandler($repository, $notifier))->handle($command);

$this->assertFalse($result->hasError());
```

Без Symfony container. Быстро, изолированно.

### Integration — репозиторий

```php
$repo = self::getContainer()->get(AlertIncidentRepositoryInterface::class);
$actual = $repo->insertIfSourceEventNotExists($incident);
$this->assertNotNull($actual);
```

Нужна БД + миграции.

### Functional — HTTP

```php
$client = $this->getAuthorizedClient();
$entityManager = self::getContainer()->get(EntityManagerInterface::class);

$this->alertFixtures->createIncident(...);
$entityManager->flush();

$client->request('GET', '/api/v1/antifraud/alert-incidents/active?filters=...');
$this->assertSame(Response::HTTP_OK, $client->getResponse()->getStatusCode());
```

## Команды — шпаргалка

```bash
# в контейнере, из /app

# всё
./vendor/bin/phpunit -c phpunit.dist.xml

# по слоям
./vendor/bin/phpunit -c phpunit.dist.xml --testsuite=unit
./vendor/bin/phpunit -c phpunit.dist.xml --testsuite=integration
./vendor/bin/phpunit -c phpunit.dist.xml --testsuite=functional

# модуль alerts
./vendor/bin/phpunit -c phpunit.dist.xml tests/Unit/Application/Alert/
./vendor/bin/phpunit -c phpunit.dist.xml tests/Integration/Alert/
./vendor/bin/phpunit -c phpunit.dist.xml tests/Functional/UI/Http/Controller/V1/AlertIncidentControllerTest.php

# один метод
./vendor/bin/phpunit -c phpunit.dist.xml --filter testGridConfigReturnsSchemaWithFilters

# с человекочитаемым выводом
./vendor/bin/phpunit -c phpunit.dist.xml --testdox --testsuite=unit
```

## Autoload тестов

`composer.json`:

```json
"autoload-dev": {
    "psr-4": {
        "Tests\\": "tests/"
    }
}
```

Fixtures (не тесты): namespace `Fixture\` → `fixtures/`.

## Добавление нового теста — чеклист

### Unit

1. `tests/Unit/.../{Class}Test.php`
2. `extends TestCase`
3. Моки зависимостей, прямой вызов класса
4. `./vendor/bin/phpunit -c phpunit.dist.xml path/to/Test.php`

### Integration

1. `tests/Integration/.../{Class}Test.php`
2. `extends BaseIntegrationTestCase` (или `KernelTestCase`)
3. Данные через `alertFixtures` + `$this->entityManager`
4. Убедиться, что test-БД создана и мигрирована

### Functional

1. `tests/Functional/UI/Http/Controller/V1/.../{Action}Test.php`
2. `extends BaseWebTestCase`
3. `getAuthorizedClient()` для защищённых endpoint'ов
4. URL с префиксом `/api/v1/antifraud/`
5. Assert status code + JSON body

## Типичные проблемы

| Симптом | Решение |
|---------|---------|
| `Connection refused` к postgres | Запускать в `php-antifraud` контейнере, не с хоста |
| `Database does not exist` | `doctrine:database:create --env=test` + migrate |
| `Admin login fails` in functional | `doctrine:fixtures:load --env=test` |
| JWT errors | `lexik:jwt:generate-keypair --env=test` |
| Kernel already booted | `ensureKernelShutdown()` в tearDown (уже в BaseWebTestCase) |
| Тест «ничего не тестирует» | Добавить assert или пометить `@doesNotPerformAssertions` осознанно |
| Старые моки на удалённые классы | Обновить unit-тесты после рефакторинга (например `AlertsRealtimeNotifier` → events) |

## Связь с code quality

```bash
# в контейнере
./lint.sh   # ECS + PHPStan (см. ../code-quality/)
```

Тесты и линтер — разные команды. Перед PR: lint + релевантные test suites.

## Покрытие (опционально)

В `phpunit.dist.xml` настроен `<source>` для coverage report.

```bash
# нужен pcov или xdebug в контейнере
./vendor/bin/phpunit -c phpunit.dist.xml --coverage-text --testsuite=unit
```

Полное coverage по проекту долго — обычно гоняют по модулю или suite.
