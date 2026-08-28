# PHPUnit — основы (v11)

Проект **antifraud** использует **PHPUnit 11.5** (`project/composer.json`).

## Файлы конфигурации

| Файл | Роль |
|------|------|
| `phpunit.dist.xml` | **Эталон** в git — общие настройки для всех |
| `phpunit.xml` | Локальные переопределения (в `.gitignore`, создаётся вручную при необходимости) |
| `bin/phpunit` | Symfony-обёртка → `vendor/phpunit/phpunit/phpunit` |
| `tests/bootstrap.php` | Autoload, Dotenv, BypassFinals |

### `phpunit.dist.xml` vs `phpunit.xml`

- В репозитории лежит только **`phpunit.dist.xml`**.
- **`phpunit.xml`** в `.gitignore` — для личных настроек (другой bootstrap, отключение extension и т.д.).
- Запуск всегда с явным `-c phpunit.dist.xml`, если нет локального `phpunit.xml`:

```bash
./vendor/bin/phpunit -c phpunit.dist.xml
```

Локальный `phpunit.xml` можно скопировать из dist:

```bash
cp phpunit.dist.xml phpunit.xml
# править только phpunit.xml
./vendor/bin/phpunit   # подхватит phpunit.xml по умолчанию
```

### Что настроено в `phpunit.dist.xml` (antifraud)

```xml
bootstrap="tests/bootstrap.php"
colors="true"
executionOrder="depends,defects"
beStrictAboutTestsThatDoNotTestAnything="true"
failOnRisky="true"
failOnWarning="true"
```

- **`executionOrder="depends,defects"`** — сначала тесты с `@depends`, потом упавшие (для быстрого feedback при повторном прогоне).
- **`beStrictAboutTestsThatDoNotTestAnything`** — падает, если тест ничего не assert'ит (risky test).
- **`failOnRisky` / `failOnWarning`** — CI-строгость: warning = fail.

Секция `<php>`:

```xml
<server name="APP_ENV" value="test" />
```

Symfony kernel всегда в `test` env, даже если в shell другой `APP_ENV`.

Секция `<source>` — для code coverage (какие директории считать):

- include: `src/`
- exclude: `Kernel.php`, `src/DependencyInjection/`

Extension:

```xml
<bootstrap class="DAMA\DoctrineTestBundle\PHPUnit\PHPUnitExtension"/>
```

Автоматический rollback транзакций Doctrine между тестами (см. [antifraud.md](antifraud.md)).

## Test suites

В antifraud три suite'а:

| Suite | Папка | Что тестирует |
|-------|-------|---------------|
| `unit` | `tests/Unit/` | Изолированная логика, без kernel/БД |
| `integration` | `tests/Integration/` | Kernel + реальная БД, репозитории, matcher'ы |
| `functional` | `tests/Functional/` | HTTP API через BrowserKit (`WebTestCase`) |

```bash
./vendor/bin/phpunit -c phpunit.dist.xml --testsuite=unit
./vendor/bin/phpunit -c phpunit.dist.xml --testsuite=integration
./vendor/bin/phpunit -c phpunit.dist.xml --testsuite=functional
```

## Bootstrap (`tests/bootstrap.php`)

1. `vendor/autoload.php`
2. **`dg/bypass-finals`** — позволяет мокать `final` классы в unit-тестах
3. **Dotenv** — грузит `.env` + `.env.test` (Symfony convention)
4. `umask(0000)` при `APP_DEBUG=1`

## Запуск из CLI

```bash
# все тесты
./vendor/bin/phpunit -c phpunit.dist.xml

# один файл
./vendor/bin/phpunit -c phpunit.dist.xml tests/Unit/.../MyTest.php

# фильтр по имени метода / класса (regex)
./vendor/bin/phpunit -c phpunit.dist.xml --filter SearchAlertIncidents
./vendor/bin/phpunit -c phpunit.dist.xml --filter 'testHandleMoveToInProgress$'

# остановиться на первой ошибке
./vendor/bin/phpunit -c phpunit.dist.xml --stop-on-failure

# подробный вывод
./vendor/bin/phpunit -c phpunit.dist.xml --testdox
./vendor/bin/phpunit -c phpunit.dist.xml -v

# список тестов без запуска
./vendor/bin/phpunit -c phpunit.dist.xml --list-tests

# coverage (нужен pcov или xdebug)
./vendor/bin/phpunit -c phpunit.dist.xml --coverage-text
./vendor/bin/phpunit -c phpunit.dist.xml --coverage-html var/coverage
```

Альтернатива: `php bin/phpunit` — то же самое через Symfony bin.

## Именование и структура теста

Конвенции в antifraud:

```
tests/
  Unit/           → зеркало src/ (Application, Domain, Infrastructure, UI)
  Integration/    → репозитории, matcher'ы с БД
  Functional/     → HTTP, чаще UI/Http/Controller/V1/...
  Mock/           → общие стабы (OperatorRegistryMock и т.д.)
```

- Класс: `{ClassUnderTest}Test` (например `ProcessAlertIncidentHandlerTest`)
- Метод: `test{Scenario}` (например `testHandleMoveToInProgress`)
- `declare(strict_types=1);` — обязательно
- Namespace: `Tests\Unit\...`, `Tests\Functional\...`

Минимальный unit-тест:

```php
<?php

declare(strict_types=1);

namespace Tests\Unit\Application\Alert\Query;

use Application\Alert\Query\SearchAlertIncidentsQuery;
use PHPUnit\Framework\TestCase;

final class SearchAlertIncidentsQueryTest extends TestCase
{
    public function testPrependStatusFilterForActive(): void
    {
        $query = new SearchAlertIncidentsQuery(limit: 100, sort: ['createdAt' => 'ASC']);
        $query->prependStatusFilter(SearchAlertIncidentsQuery::ACTIVE_STATUSES);

        $this->assertSame(100, $query->getLimit());
    }
}
```

## Assertions — часто используемые

```php
$this->assertSame($expected, $actual);       // строгое === 
$this->assertEquals($expected, $actual);     // == с приведением типов
$this->assertTrue($condition);
$this->assertFalse($condition);
$this->assertNull($value);
$this->assertNotNull($value);
$this->assertCount(3, $array);
$this->assertEmpty($array);
$this->assertArrayHasKey('key', $array);
$this->assertStringContainsString('foo', $haystack);

// исключения (PHPUnit 11 — expectException всё ещё работает)
$this->expectException(EntityNotFoundException::class);
$this->expectExceptionMessage('Not found');

// или через closure (предпочтительнее в новых тестах)
$this->expectExceptionObject(new DomainException('msg', 404));
```

В functional-тестах antifraud есть хелпер `assertSameJsonResponseContent()` в `BaseWebTestCase`.

## Data providers (PHPUnit 10+)

Используй **PHP-атрибуты**, не docblock `@dataProvider`:

```php
use PHPUnit\Framework\Attributes\DataProvider;

#[DataProvider('validRulesDataProvider')]
public function testValidRule(array $input): void
{
    // ...
}

public static function validRulesDataProvider(): iterable
{
    yield 'minimal rule' => [['field' => 'status', 'value' => 'new']];
    yield 'full rule' => [['field' => 'status', 'value' => 'processed']];
}
```

Именованные `yield` — удобные подписи в выводе при падении.

## Моки и стабы

### `createMock` — полный mock

```php
$repository = $this->createMock(AlertIncidentRepositoryInterface::class);

$repository
    ->expects($this->once())
    ->method('findById')
    ->with($expectedId)
    ->willReturn($incident);

$repository
    ->expects($this->never())
    ->method('save');
```

### `createStub` — только return value, без проверки вызовов

```php
$repository = $this->createStub(AlertIncidentRepositoryInterface::class);
$repository->method('findById')->willReturn($incident);
```

### Паттерн в antifraud unit-тестах

- Handler создаётся **вручную** с моками в конструкторе (не через Symfony container).
- Проверяется **Result object** (`hasError()`, `getError()`, доменные поля).
- Ожидаемые значения — в переменных `$expected...` в начале теста.

### `final` классы

`dg/bypass-finals` в bootstrap — можно мокать `final` без ошибки.

## Symfony test case иерархия

| Базовый класс | Когда |
|---------------|-------|
| `PHPUnit\Framework\TestCase` | Unit — без Symfony |
| `Symfony\Bundle\FrameworkBundle\Test\KernelTestCase` | Integration — kernel, DI, EM |
| `Symfony\Bundle\FrameworkBundle\Test\WebTestCase` | Functional — HTTP client |

В antifraud:

- `Tests\Functional\BaseWebTestCase` extends `WebTestCase`
- `Tests\Integration\BaseIntegrationTestCase` extends `KernelTestCase`

## Lifecycle: setUp / tearDown

```php
protected function setUp(): void
{
    parent::setUp(); // или после boot — смотри базовый класс
    // подготовка
}

protected function tearDown(): void
{
    // очистка
    parent::tearDown();
}
```

`BaseWebTestCase` в `tearDown()` вызывает `self::ensureKernelShutdown()` — важно при functional-тестах, иначе kernel «течёт» между тестами.

## `@depends` — цепочка тестов

```php
public function testCreatesUser(): int
{
    return 42; // user id
}

/**
 * @depends testCreatesUser
 */
public function testUpdatesUser(int $userId): void
{
    $this->assertSame(42, $userId);
}
```

С `executionOrder="depends,defects"` зависимые тесты идут в правильном порядке.

## Группы тестов

```php
use PHPUnit\Framework\Attributes\Group;

#[Group('slow')]
public function testHeavyIntegration(): void
```

```bash
./vendor/bin/phpunit -c phpunit.dist.xml --group slow
./vendor/bin/phpunit -c phpunit.dist.xml --exclude-group slow
```

## Что не делать

- Не коммитить `phpunit.xml` с личными костылями (он в gitignore).
- Не запускать integration/functional без поднятой test-БД.
- Не использовать `@dataProvider` в docblock — в проекте атрибуты `#[DataProvider]`.
- Unit-тесты не должны тянуть `KernelTestCase` / БД — это замедляет и смешивает слои.

## Полезные ссылки

- [PHPUnit 11 Documentation](https://docs.phpunit.de/en/11.5/)
- [Symfony Testing](https://symfony.com/doc/current/testing.html)
