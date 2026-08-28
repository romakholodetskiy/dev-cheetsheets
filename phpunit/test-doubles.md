# PHPUnit — моки и тест-дублёры

«Test double» — общее слово для любой подмены настоящей зависимости в тесте.
Виды различаются **не синтаксисом, а ролью в тесте**.

---

## Пять видов и когда какой

| Вид | Что делает | В PHPUnit |
|-----|-----------|-----------|
| **Dummy** | заглушка, которая просто должна существовать; методы не вызываются | `createStub(X::class)` |
| **Stub** | возвращает заранее заданные значения; вызовы не проверяются | `createStub()` + `method()->willReturn()` |
| **Spy** | записывает, как его вызывали; проверяем **после** Act | `createMock()` + `willReturnCallback` со сбором, или `$matcher` |
| **Mock** | заранее заданные ожидания вызовов; проверяются автоматически | `createMock()` + `expects()` |
| **Fake** | рабочая, но упрощённая реализация (in-memory репозиторий) | обычный PHP-класс, руками |

Практический выбор:

- **Нужно значение, чтобы код поехал дальше** → stub.
- **Проверяем, что произошёл побочный эффект** (сохранили, отправили событие) → mock.
- **Нужна настоящая логика, но без БД/сети** → fake.

Правило: **не мокай то, что не проверяешь.** Если метод просто должен вернуть значение —
`createStub`, а не `createMock` с `expects($this->any())`.

---

## `createStub` — только возвращаемые значения

```php
$clock = $this->createStub(ClockInterface::class);
$clock->method('now')->willReturn(new DateTimeImmutable('2026-08-27 10:00:00'));
```

Ничего не проверяет. Все незаданные методы возвращают «пустое» значение
по типу возврата (`null`, `[]`, `0`, `''`, самомок для объектов).

---

## `createMock` — с проверкой вызовов

```php
$repository = $this->createMock(AlertIncidentRepositoryInterface::class);

$repository
    ->expects($this->once())
    ->method('getById')
    ->with($expectedIncidentId)
    ->willReturn($incident);

$repository
    ->expects($this->never())
    ->method('delete');
```

Проверки `expects()` выполняются автоматически при завершении теста — отдельный
assert писать не нужно.

---

## Счётчики вызовов (invocation matchers)

```php
$this->never()               // 0 раз
$this->once()                // ровно 1
$this->exactly(3)            // ровно 3
$this->atLeastOnce()         // ≥ 1
$this->atLeast(2)            // ≥ 2
$this->atMost(5)             // ≤ 5
$this->any()                 // сколько угодно (= не проверяем)
```

```php
$dispatcher->expects($this->exactly(2))->method('dispatch');
$logger->expects($this->never())->method('critical');
```

---

## `with()` — проверка аргументов

```php
$repository->expects($this->once())
    ->method('save')
    ->with($expectedIncident);

// несколько аргументов
$logger->expects($this->once())
    ->method('info')
    ->with('Incident processed', ['id' => 42]);
```

Каждый аргумент можно задать constraint'ом:

```php
$logger->expects($this->once())
    ->method('info')
    ->with(
        $this->stringContains('processed'),
        $this->arrayHasKey('id'),
    );

$repository->expects($this->once())
    ->method('save')
    ->with($this->isInstanceOf(AlertIncident::class));

// «любой» аргумент на этой позиции
$service->expects($this->once())
    ->method('notify')
    ->with($playerId, $this->anything());
```

Произвольная проверка через callback — самый гибкий вариант:

```php
$repository->expects($this->once())
    ->method('save')
    ->with($this->callback(static function (AlertIncident $incident): bool {
        return $incident->getStatus() === AlertIncidentStatus::IN_PROGRESS
            && $incident->getPlayerId() === 42;
    }));
```

Callback должен вернуть `bool`. Минус: при падении diff неинформативный —
для сложных проверок лучше spy (ниже).

Разные аргументы при разных вызовах:

```php
$logger->expects($this->exactly(2))
    ->method('info')
    ->with($this->logicalOr(
        $this->equalTo('started'),
        $this->equalTo('finished'),
    ));
```

---

## Возвращаемые значения

```php
->willReturn($value)                              // всегда одно и то же
->willReturn($a, $b, $c)                          // по очереди (устарело в пользу ниже)
->willReturnOnConsecutiveCalls($first, $second)   // 1-й вызов → $first, 2-й → $second
->willReturnSelf()                                // fluent-интерфейс ($qb->where()->andWhere())
->willReturnArgument(0)                           // вернуть N-й аргумент
->willReturnMap([                                 // аргументы → результат
    [1, $incidentOne],
    [2, $incidentTwo],
])
->willReturnCallback(fn (int $id): ?AlertIncident => $this->incidents[$id] ?? null)
->willThrowException(new EntityNotFoundException('not found'))
```

`willReturnMap` удобен для репозиториев:

```php
$repository->method('getById')->willReturnMap([
    [$idOne, $incidentOne],
    [$idTwo, $incidentTwo],
]);
```

Последний элемент каждой строки — возвращаемое значение, остальные — аргументы.

Fluent-билдер:

```php
$queryBuilder = $this->createMock(QueryBuilder::class);
$queryBuilder->method('select')->willReturnSelf();
$queryBuilder->method('where')->willReturnSelf();
$queryBuilder->method('setParameter')->willReturnSelf();
$queryBuilder->method('getQuery')->willReturn($query);
```

---

## Spy — собрать вызовы и проверить после

Когда `with()` + `callback` неудобны (сложные объекты, нужен читаемый diff):

```php
$captured = [];

$dispatcher = $this->createMock(EventDispatcherInterface::class);
$dispatcher->expects($this->exactly(2))
    ->method('dispatch')
    ->willReturnCallback(function (object $event) use (&$captured): object {
        $captured[] = $event;

        return $event;
    });

// Act
$handler->handle($command);

// Assert — обычный assertSame с нормальным diff
$this->assertCount(2, $captured);
$this->assertInstanceOf(AlertIncidentCreatedEvent::class, $captured[0]);
$this->assertSame(42, $captured[0]->playerId);
```

Не забудь `use (&$captured)` по ссылке.

Встроенный счётчик вызовов (PHPUnit 10+):

```php
$matcher = $this->exactly(2);

$logger->expects($matcher)
    ->method('info')
    ->willReturnCallback(function (string $message) use ($matcher): void {
        match ($matcher->numberOfInvocations()) {
            1 => $this->assertSame('started', $message),
            2 => $this->assertSame('finished', $message),
        };
    });
```

Это замена устаревшего `withConsecutive()`, которого в PHPUnit 10+ больше нет.

---

## Fake — своя простая реализация

Для репозиториев часто чище моков:

```php
final class InMemoryAlertIncidentRepository implements AlertIncidentRepositoryInterface
{
    /** @var array<int, AlertIncident> */
    private array $items = [];

    public function save(AlertIncident $incident): void
    {
        $this->items[$incident->getId()] = $incident;
    }

    public function getById(int $id): ?AlertIncident
    {
        return $this->items[$id] ?? null;
    }
}
```

Плюс: тест читается как обычный код, нет простыней `expects()`.
Минус: fake надо поддерживать вместе с интерфейсом.

В antifraud такие подмены лежат в `tests/Mock/` и подключаются через `config/services_test.yaml`
(`OperatorRegistryMock`, `PlayerRiskMarkersOperatorServiceStub`).

---

## Частичный мок

Подменить один метод, остальные оставить настоящими:

```php
$service = $this->getMockBuilder(AlertEvaluationService::class)
    ->setConstructorArgs([$repository, $dispatcher])
    ->onlyMethods(['fetchExternalScore'])
    ->getMock();

$service->method('fetchExternalScore')->willReturn(0.87);

$this->assertTrue($service->evaluate($player));   // остальная логика настоящая
```

Признак того, что класс делает слишком много. Если тянет на частичный мок — обычно
лучше выделить зависимость в отдельный интерфейс.

---

## Мок абстрактного класса и трейта

```php
$abstract = $this->getMockForAbstractClass(AbstractCriterionMatcher::class);
$trait = $this->getMockForTrait(TimestampableTrait::class);
```

---

## `final` классы

PHPUnit не может мокать `final` — движок не даст отнаследоваться.

В проекте подключён `dg/bypass-finals` (в `tests/bootstrap.php`), который снимает
`final` на лету, так что мокать можно.

Но если класс `final` и не имеет интерфейса — это сигнал: **мокай интерфейс**, не класс.

```php
// плохо: мок конкретной реализации
$repo = $this->createMock(DoctrineAlertIncidentRepository::class);

// хорошо: мок контракта
$repo = $this->createMock(AlertIncidentRepositoryInterface::class);
```

`readonly` классы мокать нельзя вовсе — но их обычно и не надо: это value object,
создавай настоящий.

---

## Мок с несколькими интерфейсами

```php
$mock = $this->getMockBuilder(RepositoryInterface::class)
    ->addMethods(['customMethod'])       // методов нет в интерфейсе
    ->getMock();

// объект, реализующий сразу два интерфейса
$mock = $this->createMockForIntersectionOfInterfaces([
    Countable::class,
    Iterator::class,
]);
```

`addMethods` — устаревающая практика; лучше поправить интерфейс.

---

## Что нельзя мокать

| Не мокается | Что делать |
|-------------|-----------|
| `static`-методы | вынести в сервис с интерфейсом |
| `final` без bypass-finals | мокать интерфейс |
| `readonly` классы | создавать настоящий объект |
| приватные методы | тестировать через публичный API |
| функции (`time()`, `rand()`) | внедрять `ClockInterface`, генератор |
| `new` внутри метода | внедрять фабрику |

`time()` / `new DateTimeImmutable()` внутри кода — главная причина flaky-тестов.
Внедряй часы:

```php
$clock = $this->createStub(ClockInterface::class);
$clock->method('now')->willReturn(new DateTimeImmutable('2026-08-27 10:00:00'));
```

---

## Symfony: подмена сервиса в контейнере

Для integration/functional-тестов, где объект создаёт DI:

```php
protected function configureTestContainer(): void
{
    $stub = $this->createStub(ExternalScoreClientInterface::class);
    $stub->method('fetch')->willReturn(0.5);

    self::getContainer()->set(ExternalScoreClientInterface::class, $stub);
}
```

Сервис должен быть публичным в тестовом окружении — в antifraud это описано
в `config/services_test.yaml`.

Мок HTTP-клиента без сети:

```php
use Symfony\Component\HttpClient\MockHttpClient;
use Symfony\Component\HttpClient\Response\MockResponse;

$client = new MockHttpClient([
    new MockResponse('{"score":0.9}', ['http_code' => 200]),
    new MockResponse('', ['http_code' => 500]),
]);
```

---

## Типизация моков для PHPStan

`createMock()` возвращает пересечение типов, и статанализ может ругаться:

```php
/** @var AlertIncidentRepositoryInterface&MockObject $repository */
$repository = $this->createMock(AlertIncidentRepositoryInterface::class);
```

`MockObject` — из `PHPUnit\Framework\MockObject\MockObject`.

---

## Сколько моков — слишком много

Если в тесте больше 3–4 моков, обычно проблема не в тесте:

- у класса слишком много зависимостей → разбить;
- тестируется координация, а не логика → перенести в integration-тест;
- моки повторяются в каждом тесте → вынести в `setUp()` или фабричный метод.

Тест на 60 строк подготовки и 2 строки проверки не защищает от багов —
он фиксирует текущую реализацию и ломается при любом рефакторинге.

---

## Мини-справочник

```php
// создание
$stub = $this->createStub(X::class);
$mock = $this->createMock(X::class);
$mock = $this->createConfiguredMock(X::class, ['getName' => 'foo', 'getId' => 1]);
$mock = $this->createConfiguredStub(X::class, ['getName' => 'foo']);
$partial = $this->getMockBuilder(X::class)->onlyMethods(['a'])->getMock();

// ожидания
$mock->expects($this->once())->method('m')->with($arg)->willReturn($v);
$mock->expects($this->never())->method('m');
$mock->expects($this->exactly(3))->method('m');

// возвраты
->willReturn($v)
->willReturnOnConsecutiveCalls($a, $b)
->willReturnMap([[$in, $out]])
->willReturnCallback($fn)
->willReturnSelf()
->willReturnArgument(0)
->willThrowException(new RuntimeException())

// constraint'ы аргументов
->with($this->anything())
->with($this->isInstanceOf(X::class))
->with($this->callback($fn))
->with($this->stringContains('foo'))
->with($this->arrayHasKey('id'))
->with($this->greaterThan(0))
```

---

## См. также

- [assertions.md](assertions.md) — виды проверок
- [phpunit-basics.md](phpunit-basics.md) — конфиг и запуск
- [antifraud.md](antifraud.md) — базовые классы и фикстуры проекта
