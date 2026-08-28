# RabbitMQ — очереди, vhost, purge

Три способа управлять: `rabbitmqctl` (внутри пода), `rabbitmqadmin` (HTTP CLI),
management UI на порту 15672.

---

## Зайти в под

```bash
kubectl get pods -A | grep rabbit
kubectl exec -it -n <namespace> rabbitmq-0 -- bash

# или одной командой
kubectl exec -n <namespace> rabbitmq-0 -- rabbitmqctl list_queues
```

Локально в Docker Compose:

```bash
docker compose exec rabbitmq-antifraud bash
docker compose exec rabbitmq-antifraud rabbitmqctl list_queues
```

---

## Vhost — обязательный контекст

Очереди живут внутри vhost. Без `-p <vhost>` команда смотрит в `/` и «не находит» очередь.

```bash
rabbitmqctl list_vhosts
```

Vhost'ы в проектах: `/` (default), `js`, `antifraud`, `services`, `as`, `vhost`.

Символ `/` в URL кодируется как `%2f`:

```
amqp://guest:guest@rabbitmq:5672/%2f
```

---

## Очереди

```bash
rabbitmqctl list_queues
rabbitmqctl list_queues -p js
rabbitmqctl list_queues -p js name messages consumers
rabbitmqctl list_queues -p js name messages_ready messages_unacknowledged consumers memory
```

Колонки, которые реально нужны:

| Колонка | Значение |
|---------|----------|
| `messages` | всего в очереди |
| `messages_ready` | ждут доставки |
| `messages_unacknowledged` | отданы консьюмеру, ack не получен |
| `consumers` | сколько консьюмеров подключено |

`consumers = 0` при растущем `messages` → воркер не запущен.

Все vhost сразу:

```bash
for v in $(rabbitmqctl list_vhosts --quiet); do
  echo "== $v"; rabbitmqctl list_queues -p "$v" name messages consumers
done
```

---

## Purge — очистить очередь

Удаляет все сообщения, сама очередь остаётся:

```bash
rabbitmqctl purge_queue -p js alert_evaluation
rabbitmqctl purge_queue -p js alert_incident_actions
rabbitmqctl purge_queue -p js alert_realtime
```

Одной строкой:

```bash
for q in alert_evaluation alert_incident_actions alert_realtime; do
  rabbitmqctl purge_queue -p js "$q"
done
```

С хоста, без входа в под:

```bash
kubectl exec -n <namespace> rabbitmq-0 -- rabbitmqctl purge_queue -p js alert_evaluation
```

Purge не трогает `messages_unacknowledged` — сообщения «в работе» у консьюмера
вернутся в очередь при его отключении. Чтобы очистить полностью, сначала останови воркер:

```bash
kubectl scale deploy/antifraud-worker --replicas=0
kubectl exec rabbitmq-0 -- rabbitmqctl purge_queue -p js alert_evaluation
kubectl scale deploy/antifraud-worker --replicas=1
```

---

## Создать / удалить очередь

`rabbitmqctl` умеет только удалять; создание — через `rabbitmqadmin` или приложение.

```bash
rabbitmqctl delete_queue -p js alert_evaluation
rabbitmqctl delete_queue -p js alert_evaluation --if-empty --if-unused
```

Symfony Messenger создаёт очереди и exchange сам:

```bash
php bin/console messenger:setup-transports
```

---

## Exchange и биндинги

```bash
rabbitmqctl list_exchanges -p js
rabbitmqctl list_exchanges -p js name type durable
rabbitmqctl list_bindings -p js
rabbitmqctl list_bindings -p js source_name destination_name routing_key
```

Если сообщения «пропадают» — проверь биндинг: publisher шлёт в exchange с routing key,
и если ни один биндинг не подошёл, сообщение уходит в никуда.

---

## Соединения, каналы, консьюмеры

```bash
rabbitmqctl list_connections
rabbitmqctl list_connections name user state channels
rabbitmqctl list_channels
rabbitmqctl list_consumers -p js
rabbitmqctl close_connection "<connection-name>" "reason"
```

---

## Пользователи и права

```bash
rabbitmqctl list_users
rabbitmqctl list_permissions -p js
rabbitmqctl list_user_permissions antifraud_service

rabbitmqctl add_user myuser mypass
rabbitmqctl set_user_tags myuser administrator
rabbitmqctl set_permissions -p js myuser ".*" ".*" ".*"
rabbitmqctl change_password myuser newpass
rabbitmqctl delete_user myuser
```

Три `.*` — это configure / write / read.

---

## Состояние узла

```bash
rabbitmqctl status
rabbitmqctl cluster_status
rabbitmqctl node_health_check
rabbitmqctl environment
rabbitmq-diagnostics ping
rabbitmq-diagnostics check_running
rabbitmq-diagnostics memory_breakdown
rabbitmq-diagnostics list_unresponsive_queues
```

---

## Management UI и HTTP API

```bash
kubectl port-forward -n <namespace> svc/rabbitmq 15672:15672
# открыть http://localhost:15672  (guest/guest локально)
```

Плагин должен быть включён:

```bash
rabbitmq-plugins list
rabbitmq-plugins enable rabbitmq_management
```

### `rabbitmqadmin` — CLI поверх HTTP API

```bash
# скачать (порт management)
rabbitmqadmin -V js list queues name messages
rabbitmqadmin -V js purge queue name=alert_evaluation
rabbitmqadmin -V js declare queue name=test durable=true
rabbitmqadmin -V js delete queue name=test

# заглянуть в сообщения, не удаляя их (requeue=true)
rabbitmqadmin -V js get queue=alert_evaluation count=5 ackmode=reject_requeue_true
```

`get` с `ackmode=ack_requeue_false` съест сообщения — на проде осторожно.

### Тот же API через curl

```bash
BASE=http://localhost:15672/api
AUTH='guest:guest'

curl -su $AUTH $BASE/overview | jq
curl -su $AUTH "$BASE/queues/js" | jq -r '.[] | "\(.name) \(.messages)"'
curl -su $AUTH -X DELETE "$BASE/queues/js/alert_evaluation/contents"   # purge
curl -su $AUTH "$BASE/queues/js/alert_evaluation" | jq
```

vhost в URL кодируется: `/` → `%2f`, `js` остаётся `js`.

---

## Очереди проектов

| Vhost | Очередь | Кто читает |
|-------|---------|-----------|
| `js` / `antifraud` | `alert_evaluation` | оценка правил алертов |
| `js` / `antifraud` | `alert_realtime` | realtime-уведомления |
| `js` / `antifraud` | `alert_incident_actions` | применение действий по инцидентам |
| — | `failed_rabbit` | DLQ (в antifraud — Doctrine-транспорт, не Rabbit) |
| — | `events_<APP_CONTEXT>` | event bus монолита (exchange `events`) |
| — | `reports.created` | генерация отчётов (exchange `reports`) |

---

## Symfony Messenger рядом с Rabbit

```bash
php bin/console messenger:setup-transports          # создать очереди/exchange
php bin/console messenger:consume alert_evaluation -vv
php bin/console messenger:stats                      # сколько в каждом транспорте
php bin/console messenger:failed:show
php bin/console messenger:failed:retry
php bin/console messenger:stop-workers               # мягко остановить воркеры
```

Подробнее — [../symfony/messenger.md](../symfony/messenger.md).

---

## Типичные проблемы

| Симптом | Причина |
|---------|---------|
| `Error: no such vhost` | забыл `-p js` или vhost правда не создан |
| Очередь растёт, `consumers = 0` | воркер не запущен: `kubectl get pods`, supervisor |
| `messages_unacknowledged` не падает | консьюмер завис, не шлёт ack — рестартни воркер |
| Purge «не сработал» | сообщения были unacked; останови консьюмера и повтори |
| `PRECONDITION_FAILED - inequivalent arg` | очередь уже есть с другими параметрами (durable/ttl) — удалить и пересоздать |
| Сообщения уходят в никуда | нет биндинга под routing key: `list_bindings` |
| `NOT_ALLOWED - access to vhost refused` | нет прав: `list_user_permissions` |

---

## См. также

- [kafka.md](kafka.md)
- [kubectl-pods-logs-exec.md](kubectl-pods-logs-exec.md)
- [../symfony/messenger.md](../symfony/messenger.md)
