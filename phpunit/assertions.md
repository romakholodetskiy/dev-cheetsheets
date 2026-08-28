# PHPUnit — assertions: полный справочник

Все assert'ы принимают последним необязательный аргумент `string $message` — текст,
который покажется при падении.

```php
$this->assertSame(3, $count, 'Ожидали 3 инцидента после обработки события');
```

---

## Главное правило: `assertSame` vs `assertEquals`

| | Сравнение | `'1' == 1` | `1.0 == 1` | Объекты |
|---|---|---|---|---|
| `assertSame` | `===` | ❌ fail | ❌ fail | тот же **экземпляр** |
| `assertEquals` | `==` (рекурсивно) | ✅ pass | ✅ pass | сравнение **по полям** |

```php
$this->assertSame(3, $count);                 // строгий тип — по умолчанию так
$this->assertEquals('1', 1);                  // пройдёт, скорее всего это ошибка теста
$this->assertEquals($expectedDto, $actualDto); // объекты по значению — норм
$this->assertSame($dto, $sameDtoInstance);     // именно тот же объект
```

**Правило:** используй `assertSame` по умолчанию. `assertEquals` — только когда осознанно
сравниваешь два разных объекта по содержимому.

Для чисел с плавающей точкой:

```php
$this->assertEqualsWithDelta(0.1 + 0.2, 0.3, 0.00001);
```

---

## Порядок аргументов

```php
$this->assertSame($expected, $actual);
//                ожидаемое,  фактическое
```

Перепутаешь — при падении diff будет вывернут наизнанку (`-` и `+` местами).

---

## Булевы и null

```php
$this->assertTrue($result->isValid());
$this->assertFalse($result->hasError());
$this->assertNull($incident->getResolvedAt());
$this->assertNotNull($incident->getId());

// строго true, а не truthy
$this->assertTrue($x);        // 1, 'yes' → fail
$this->assertNotFalse($x);
```

---

## Строки

```php
$this->assertSame('expected', $actual);

$this->assertStringContainsString('fraud', $message);
$this->assertStringContainsStringIgnoringCase('FRAUD', $message);
$this->assertStringNotContainsString('password', $log);

$this->assertStringStartsWith('/api/v1/', $path);
$this->assertStringEndsWith('.json', $filename);

$this->assertMatchesRegularExpression('/^INC-\d{6}$/', $code);
$this->assertDoesNotMatchRegularExpression('/error/i', $output);

$this->assertStringEqualsFile('/path/expected.txt', $actual);
$this->assertStringMatchesFormat('User %d created at %s', $line);
$this->assertJsonStringEqualsJsonString($expectedJson, $actualJson);
```

`assertStringMatchesFormat` — плейсхолдеры: `%s` строка, `%d` число, `%a` что угодно,
`%x` hex, `%f` float, `%c` один символ.

---

## Массивы и коллекции

```php
$this->assertCount(3, $incidents);
$this->assertEmpty($errors);
$this->assertNotEmpty($rules);

$this->assertContains('phone', $attributeTypes);        // сравнение через ===
$this->assertNotContains('ssn', $attributeTypes);
$this->assertContainsEquals('1', $ids);                  // через ==

$this->assertArrayHasKey('playerId', $payload);
$this->assertArrayNotHasKey('password', $serialized);

$this->assertSame(['a', 'b'], $actual);                  // порядок важен
$this->assertEqualsCanonicalizing(['b', 'a'], $actual);  // порядок не важен

$this->assertContainsOnly('string', $codes);
$this->assertContainsOnlyInstancesOf(AlertRule::class, $rules);
```

### Сравнить весь массив разом

Часто это лучше, чем десяток отдельных assert'ов — падение сразу покажет полный diff:

```php
$this->assertSame(
    [
        'id' => 1,
        'status' => 'new',
        'playerId' => 42,
    ],
    $actualRow,
);
```

Если в данных есть непредсказуемые поля (id, timestamp) — вырежи их перед сравнением:

```php
unset($actualRow['createdAt']);
$this->assertSame($expectedRow, $actualRow);
```

---

## Числа

```php
$this->assertGreaterThan(0, $count);
$this->assertGreaterThanOrEqual(10, $limit);
$this->assertLessThan(100, $duration);
$this->assertLessThanOrEqual(5, $retries);

$this->assertEqualsWithDelta(1.0, $sum, 0.0001);
$this->assertNan($value);
$this->assertInfinite($value);
$this->assertFinite($value);
```

---

## Типы и объекты

```php
$this->assertInstanceOf(AlertIncident::class, $entity);
$this->assertNotInstanceOf(LegacyRule::class, $rule);

$this->assertIsArray($value);
$this->assertIsString($value);
$this->assertIsInt($value);
$this->assertIsFloat($value);
$this->assertIsBool($value);
$this->assertIsObject($value);
$this->assertIsCallable($value);
$this->assertIsIterable($value);
$this->assertIsNumeric($value);
// и все assertIsNot*

$this->assertObjectHasProperty('status', $entity);       // PHPUnit 10+
$this->assertSame($obj1, $obj2);                          // тот же экземпляр
$this->assertNotSame($obj1, $obj2);
```

В типизированном PHP 8.4 `assertIsString` часто избыточен — тип гарантирует сигнатура.
Полезен там, где приходит `mixed` (JSON, внешний API).

---

## JSON

```php
$this->assertJson($responseContent);
$this->assertJsonStringEqualsJsonString($expectedJson, $actualJson);
$this->assertJsonStringEqualsJsonFile('/fixtures/response.json', $actual);
$this->assertJsonFileEqualsJsonFile($expectedFile, $actualFile);
```

На практике в проекте удобнее декодировать и сравнить массивы — diff читаемее:

```php
$actual = json_decode($client->getResponse()->getContent(), true, flags: JSON_THROW_ON_ERROR);
$this->assertSame(['items' => [], 'total' => 0], $actual);
```

В antifraud есть готовый хелпер `assertSameJsonResponseContent()` в `BaseWebTestCase`.

---

## Файлы и директории

```php
$this->assertFileExists('/tmp/report.csv');
$this->assertFileDoesNotExist('/tmp/old.csv');
$this->assertFileIsReadable($path);
$this->assertFileIsWritable($path);
$this->assertFileEquals($expectedFile, $actualFile);
$this->assertDirectoryExists($dir);
$this->assertDirectoryIsWritable($dir);
```

---

## Исключения

```php
public function testThrowsOnUnknownIncident(): void
{
    $this->expectException(EntityNotFoundException::class);
    $this->expectExceptionMessage('Incident not found');
    $this->expectExceptionCode(404);

    $this->handler->handle($command);   // должно бросить
}
```

| Метод | Проверяет |
|-------|-----------|
| `expectException(Foo::class)` | класс (или родителя) |
| `expectExceptionMessage('text')` | **подстроку** сообщения |
| `expectExceptionMessageMatches('/regex/')` | регуляркой |
| `expectExceptionCode(404)` | код |
| `expectExceptionObject($e)` | класс + сообщение + код разом |

**Важно:** всё, что после строки, бросающей исключение, не выполнится. Поэтому
ставь `expectException` **непосредственно перед** вызовом и не пиши assert'ы после.

Если нужно проверить состояние после исключения — используй try/catch:

```php
try {
    $this->handler->handle($command);
    $this->fail('Ожидали EntityNotFoundException');
} catch (EntityNotFoundException $e) {
    $this->assertSame(404, $e->getCode());
    $this->assertCount(0, $this->repository->findAll());
}
```

`$this->fail()` гарантирует падение теста, если исключения не было.

---

## Кастомные constraint'ы и `assertThat`

Все assert'ы — обёртки над constraint'ами. Их можно комбинировать:

```php
use PHPUnit\Framework\Assert;

$this->assertThat(
    $count,
    $this->logicalAnd(
        $this->greaterThan(0),
        $this->lessThan(100),
    ),
);

$this->assertThat($value, $this->logicalOr(
    $this->isNull(),
    $this->isInstanceOf(DateTimeImmutable::class),
));

$this->assertThat($status, $this->logicalNot($this->equalTo('failed')));
```

Готовые constraint-фабрики: `equalTo`, `identicalTo`, `isNull`, `isTrue`, `isFalse`,
`isEmpty`, `isInstanceOf`, `isType`, `contains`, `arrayHasKey`, `stringContains`,
`matchesRegularExpression`, `greaterThan`, `lessThan`, `countOf`, `anything`,
`callback`, `logicalAnd`, `logicalOr`, `logicalNot`, `logicalXor`.

`callback` — произвольная проверка:

```php
$this->assertThat($incident, $this->callback(
    static fn (AlertIncident $i): bool => $i->getCreatedAt() > new DateTimeImmutable('-1 hour'),
));
```

---

## Управление ходом теста

```php
$this->fail('Сюда попадать не должны');
$this->markTestSkipped('Требует Kafka');
$this->markTestIncomplete('Ждём реализации X');

// пропустить по условию
if (!extension_loaded('rdkafka')) {
    $this->markTestSkipped('ext-rdkafka не установлен');
}
```

Атрибуты вместо кода:

```php
use PHPUnit\Framework\Attributes\RequiresPhp;
use PHPUnit\Framework\Attributes\RequiresPhpExtension;

#[RequiresPhp('>= 8.4')]
#[RequiresPhpExtension('rdkafka')]
public function testKafkaProducer(): void {}
```

---

## Тест без assert'ов

В `phpunit.dist.xml` проекта включено `beStrictAboutTestsThatDoNotTestAnything="true"`
и `failOnRisky="true"` — тест без единого assert'а **упадёт**.

Если тест проверяет только «не бросило исключение», это надо сказать явно:

```php
use PHPUnit\Framework\Attributes\DoesNotPerformAssertions;

#[DoesNotPerformAssertions]
public function testHandlerDoesNotThrow(): void
{
    $this->handler->handle($command);
}
```

Лучше всё же добавить осмысленный assert. Проверки моков (`expects($this->once())`)
считаются assert'ами — тест с ними не risky.

---

## Атрибуты PHPUnit 10/11 (вместо аннотаций)

Docblock-аннотации (`@test`, `@dataProvider`, `@group`) устарели. В проекте — атрибуты:

```php
use PHPUnit\Framework\Attributes\DataProvider;
use PHPUnit\Framework\Attributes\Depends;
use PHPUnit\Framework\Attributes\Group;
use PHPUnit\Framework\Attributes\CoversClass;
use PHPUnit\Framework\Attributes\Test;
use PHPUnit\Framework\Attributes\TestWith;
```

| Атрибут | Зачем |
|---------|-------|
| `#[Test]` | метод-тест без префикса `test` |
| `#[DataProvider('methodName')]` | данные из статического метода |
| `#[DataProviderExternal(OtherClass::class, 'method')]` | провайдер из другого класса |
| `#[TestWith([1, 2, 3])]` | набор данных прямо над методом |
| `#[Depends('testCreate')]` | результат другого теста как аргумент |
| `#[Group('slow')]` | группа для `--group` / `--exclude-group` |
| `#[CoversClass(Foo::class)]` | ограничить coverage |
| `#[CoversNothing]` | исключить из coverage |
| `#[DoesNotPerformAssertions]` | тест намеренно без assert'ов |
| `#[RunInSeparateProcess]` | отдельный процесс (глобальное состояние) |
| `#[BackupGlobals(true)]` | сохранить/восстановить `$GLOBALS` |
| `#[Before]` / `#[After]` | доп. хуки помимо `setUp`/`tearDown` |
| `#[RequiresPhp]` / `#[RequiresPhpExtension]` | условный пропуск |
| `#[Ticket('AF-123')]` | ссылка на задачу |

### Data providers

```php
#[DataProvider('invalidPayloadProvider')]
public function testRejectsInvalidPayload(array $payload, string $expectedError): void
{
    $result = $this->validator->validate($payload);

    $this->assertSame($expectedError, $result->getFirstError());
}

public static function invalidPayloadProvider(): iterable
{
    yield 'пустой playerId'    => [['playerId' => null], 'playerId is required'];
    yield 'отрицательная сумма' => [['amount' => -1],     'amount must be positive'];
}
```

Провайдер обязан быть **`public static`**. Именованные ключи (`'пустой playerId' =>`)
попадают в вывод при падении — сразу видно, какой кейс упал.

`#[TestWith]` для одного-двух случаев короче:

```php
#[TestWith(['new', true])]
#[TestWith(['archived', false])]
public function testIsActive(string $status, bool $expected): void
{
    $this->assertSame($expected, AlertStatus::from($status)->isActive());
}
```

---

## Структура теста: Arrange–Act–Assert

Стиль, принятый в antifraud:

```php
public function testHandleMovesIncidentToInProgress(): void
{
    // Arrange — ожидаемые значения в переменных $expected*
    $expectedStatus = AlertIncidentStatus::IN_PROGRESS;
    $incident = $this->createIncident(AlertIncidentStatus::NEW);

    $repository = $this->createMock(AlertIncidentRepositoryInterface::class);
    $repository->expects($this->once())
        ->method('getById')
        ->with($incident->getId())
        ->willReturn($incident);

    $handler = new ProcessAlertIncidentHandler($repository, $this->createStub(EventDispatcherInterface::class));

    // Act — ровно один вызов тестируемого метода
    $result = $handler->handle(new ProcessAlertIncidentCommand($incident->getId()));

    // Assert
    $this->assertFalse($result->hasError());
    $this->assertSame($expectedStatus, $incident->getStatus());
}
```

Один тест — один сценарий. Если в имени метода появляется «and», скорее всего это два теста.

---

## Именование

```php
test{Method}{Scenario}()
```

```php
public function testHandleReturnsErrorWhenIncidentAlreadyArchived(): void
public function testSearchPersonIntersectionsWithRequireAllTypes(): void
public function testPrependStatusFilterForActive(): void
```

Из имени должно быть понятно, что сломалось, без чтения тела теста.

---

## Чего избегать

| Антипаттерн | Почему плохо |
|-------------|--------------|
| `assertTrue($a === $b)` | при падении не покажет значения; пиши `assertSame($a, $b)` |
| `assertEquals` вместо `assertSame` по привычке | пропускает баги с типами (`'1'` vs `1`) |
| `assertNotEmpty($result)` как единственная проверка | почти ничего не проверяет |
| Несколько Act в одном тесте | непонятно, какой шаг сломался |
| Логика (`if`, `foreach`) в тесте | тест сам становится багованным; используй data provider |
| Assert'ы после `expectException` | не выполнятся |
| Случайные данные (`rand`, `uniqid`) в ожиданиях | flaky-тесты |
| `sleep()` для «подождать» | медленно и ненадёжно |

---

## См. также

- [test-doubles.md](test-doubles.md) — моки, стабы, spy, fake
- [phpunit-basics.md](phpunit-basics.md) — конфиг, CLI, suites
- [antifraud.md](antifraud.md) — специфика проекта
