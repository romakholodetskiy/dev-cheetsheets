# Symfony Messenger — Kafka, RabbitMQ, воркеры

В antifraud Messenger работает поверх двух транспортов: **Kafka** (входящие события
из монолита) и **RabbitMQ** (внутренние очереди алертов). В `test`-окружении всё
переключено на `sync://` — сообщения обрабатываются в том же процессе.

---

## Команды

```bash
php bin/console debug:messenger                  # какое сообщение какой хендлер обрабатывает
php bin/console messenger:stats                  # сколько сообщений в каждом транспорте
php bin/console messenger:setup-transports       # создать очереди/exchange в брокере
```

### Consume

```bash
php bin/console messenger:consume alert_evaluation
php bin/console messenger:consume alert_evaluation -vv        # видно каждое сообщение
php bin/console messenger:consume alert_evaluation alert_realtime   # несколько транспортов

# ограничители (важны для воркеров в проде — защита от утечек памяти)
php bin/console messenger:consume async --limit=100           # 100 сообщений и выход
php bin/console messenger:consume async --time-limit=3600     # час и выход
php bin/console messenger:consume async --memory-limit=128M
php bin/console messenger:consume async --failure-limit=5
php bin/console messenger:consume async --sleep=1             # пауза при пустой очереди
```

Воркер обязан завершаться сам — PHP не рассчитан на бесконечную работу.
Supervisor/Kubernetes перезапустит его. Отсюда `--time-limit` и `--memory-limit`
почти всегда присутствуют в проде.

### Остановка

```bash
php bin/console messenger:stop-workers     # мягко: воркеры доработают текущее сообщение и выйдут
```

Не `kill -9` — иначе сообщение останется unacked. Вызывай после деплоя, чтобы
воркеры подхватили новый код.

---

## Failed-транспорт (DLQ)

```bash
php bin/console messenger:failed:show                    # список упавших
php bin/console messenger:failed:show <id>               # детали + stack trace
php bin/console messenger:failed:show --max=50
php bin/console messenger:failed:show --class-filter='App\Message\AlertEvaluation'

php bin/console messenger:failed:retry                   # интерактивно
php bin/console messenger:failed:retry <id> --force
php bin/console messenger:failed:retry --force           # все подряд

php bin/console messenger:failed:remove <id>
php bin/console messenger:failed:remove <id> --force
```

В antifraud failed-транспорты — `failed_kafka` и `failed_rabbit`, оба на Doctrine
(таблица в Postgres), так что упавшие сообщения переживают рестарт брокера:

```bash
php bin/console messenger:failed:show --transport=failed_kafka
php bin/console messenger:failed:show --transport=failed_rabbit
```

Посмотреть прямо в БД:

```sql
SELECT id, queue_name, created_at, LEFT(headers, 200)
FROM messenger_messages
ORDER BY created_at DESC
LIMIT 20;
```

---

## Транспорты в antifraud

| Транспорт | Брокер | Что везёт |
|-----------|--------|-----------|
| `event_bus` | Kafka `events` | общий event bus между сервисами |
| `player_events` | Kafka `player_events` | события игрока из монолита |
| `player_game_events` | Kafka `player_game_events` | игровые события |
| `payment_events` | Kafka `payment_events` | платежи |
| `operation_events` | Kafka `operation_events` | операции |
| `alert_evaluation` | Rabbit `amq.direct` | оценка правил алертов |
| `alert_realtime` | Rabbit `amq.direct` | realtime-уведомления |
| `alert_incident_actions` | Rabbit `amq.direct` | применение действий по инцидентам |
| `failed_kafka` / `failed_rabbit` | Doctrine | DLQ |

Проверить, что реально настроено:

```bash
php bin/console debug:config framework messenger
php bin/console debug:container --env-vars | grep -i -E 'kafka|rabbit|messenger'
```

---

## Отладка: сообщение не доходит

Порядок проверки — от источника к хендлеру.

```bash
# 1. Сообщение вообще есть в брокере?
#    Kafka:
kubectl exec -n <ns> kafka-0 -- kafka-console-consumer \
  --bootstrap-server localhost:9092 --topic player_events \
  --from-beginning --max-messages 5 --property print.headers=true
#    Rabbit:
kubectl exec -n <ns> rabbitmq-0 -- rabbitmqctl list_queues -p js name messages consumers

# 2. Воркер запущен?
kubectl get pods -l app=antifraud-worker
kubectl logs -f deploy/antifraud-worker --tail=100

# 3. Хендлер зарегистрирован?
php bin/console debug:messenger

# 4. Не упало ли в DLQ?
php bin/console messenger:failed:show

# 5. Лаг консьюмера Kafka
kubectl exec -n <ns> kafka-0 -- kafka-consumer-groups \
  --bootstrap-server localhost:9092 --describe --group antifraud-service
```

Диагностика по симптому:

| Симптом | Смотреть |
|---------|----------|
| `messages` в Rabbit растёт, `consumers = 0` | воркер не запущен |
| `LAG` в Kafka растёт | воркер упал или не успевает — логи воркера |
| Сообщения есть, хендлер молчит | `debug:messenger` — сообщение не смаплено на хендлер |
| Всё уходит в failed | `messenger:failed:show <id>` — там stack trace |
| Работает локально, не работает на stage | `debug:dotenv`, `--env-vars`: другой DSN/топик |
| В тестах не работает как в проде | в `test` транспорты `sync://`, retry и DLQ не участвуют |

---

## Retry

Настраивается в `config/packages/messenger.yaml`:

```yaml
framework:
    messenger:
        transports:
            alert_evaluation:
                dsn: '%env(MESSENGER_TRANSPORT_DSN)%'
                retry_strategy:
                    max_retries: 3
                    delay: 1000          # мс до первой повторной попытки
                    multiplier: 2        # 1s → 2s → 4s
                    max_delay: 0
                failure_transport: failed_rabbit
```

Чтобы сообщение **не** ретраилось, брось `UnrecoverableMessageHandlingException`:

```php
use Symfony\Component\Messenger\Exception\UnrecoverableMessageHandlingException;

if ($player === null) {
    throw new UnrecoverableMessageHandlingException('Игрок не найден, повтор бесполезен');
}
```

Наоборот, форсировать повтор с задержкой — `RecoverableMessageHandlingException`.

---

## Отправка сообщений в коде

```php
use Symfony\Component\Messenger\MessageBusInterface;
use Symfony\Component\Messenger\Stamp\DelayStamp;
use Symfony\Component\Messenger\Stamp\TransportNamesStamp;

$bus->dispatch(new EvaluateAlertCommand($incidentId));

// с задержкой 5 секунд
$bus->dispatch(new EvaluateAlertCommand($incidentId), [new DelayStamp(5000)]);

// в конкретный транспорт
$bus->dispatch($message, [new TransportNamesStamp(['alert_realtime'])]);
```

Хендлер:

```php
use Symfony\Component\Messenger\Attribute\AsMessageHandler;

#[AsMessageHandler]
final class EvaluateAlertHandler
{
    public function __invoke(EvaluateAlertCommand $command): void
    {
        // ...
    }
}
```

---

## Messenger в тестах

В `config/packages/test/messenger.yaml` все транспорты переведены на `sync://`:
`dispatch()` вызывает хендлер немедленно, в том же процессе. Ни Kafka, ни Rabbit
для тестов не нужны.

Последствия, о которых легко забыть:

- retry-стратегия и failed-транспорт **не работают** — исключение из хендлера
  вылетит прямо в тест;
- порядок обработки строго синхронный, гонок не воспроизвести;
- `DelayStamp` игнорируется.

Проверить отправку, не выполняя хендлер, — мокни шину:

```php
$bus = $this->createMock(MessageBusInterface::class);
$bus->expects($this->once())
    ->method('dispatch')
    ->with($this->isInstanceOf(EvaluateAlertCommand::class))
    ->willReturn(new Envelope(new EvaluateAlertCommand(1)));
```

`dispatch()` обязан вернуть `Envelope` — иначе получишь TypeError.

Либо используй `in-memory://` транспорт и проверяй, что в нём осело:

```php
/** @var InMemoryTransport $transport */
$transport = self::getContainer()->get('messenger.transport.alert_evaluation');
$this->assertCount(1, $transport->getSent());
```

---

## Воркеры в проде

Kubernetes (antifraud) — Deployment с командой consume:

```bash
kubectl get pods -l app=antifraud-worker
kubectl logs -f deploy/antifraud-worker
kubectl rollout restart deploy/antifraud-worker      # после деплоя нового кода
kubectl scale deploy/antifraud-worker --replicas=3   # разогнать очередь
```

Supervisor (монолит skg) — конфиги в `.deploy/ubuntu/etc/supervisor/conf.d/`:

```bash
supervisorctl status
supervisorctl restart events-process:*
supervisorctl tail -f events-process stderr
```

---

## См. также

- [console.md](console.md) — bin/console целиком
- [../kubernetes/kafka.md](../kubernetes/kafka.md) — топики, consumer groups, offsets
- [../kubernetes/rabbitmq.md](../kubernetes/rabbitmq.md) — очереди, purge
