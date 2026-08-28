# Kafka в кластере — топики, консьюмеры, группы

Брокер обычно в поде `kafka-0` (StatefulSet). Команды запускаются **внутри пода**.

---

## Зайти в под

```bash
kubectl get pods -A | grep kafka
kubectl exec -it -n <namespace> kafka-0 -- bash
```

Или одной командой с хоста, без интерактивного shell:

```bash
kubectl exec -n <namespace> kafka-0 -- \
  kafka-topics --bootstrap-server localhost:9092 --list
```

---

## Где лежат утилиты и как называется bootstrap

Зависит от образа — проверь, что доступно:

```bash
ls /usr/bin | grep kafka          # Confluent: kafka-topics, kafka-console-consumer
ls /opt/bitnami/kafka/bin         # Bitnami: kafka-topics.sh и т.д.
which kafka-topics || which kafka-topics.sh
```

| Образ | Бинарник | Путь |
|-------|----------|------|
| Confluent | `kafka-topics` | `/usr/bin/` (обычно в `PATH`) |
| Bitnami / Apache | `kafka-topics.sh` | `/opt/bitnami/kafka/bin/` |

`--bootstrap-server` тоже зависит от того, откуда запускаешь:

| Откуда | Значение |
|--------|----------|
| изнутри пода `kafka-0` | `localhost:9092` |
| из другого пода в том же namespace | `kafka-bootstrap-lb:9092` или `kafka:9092` |
| с Mac через port-forward | `localhost:9092` после `kubectl port-forward svc/kafka-bootstrap-lb 9092:9092` |

Чтобы не повторять, задай переменную в поде:

```bash
export BS=localhost:9092
kafka-topics --bootstrap-server $BS --list
```

---

## Топики

### Список и описание

```bash
kafka-topics --bootstrap-server $BS --list

kafka-topics --bootstrap-server $BS --describe
kafka-topics --bootstrap-server $BS --describe --topic payment_events

# только проблемные
kafka-topics --bootstrap-server $BS --describe --under-replicated-partitions
kafka-topics --bootstrap-server $BS --describe --unavailable-partitions
```

Вывод `--describe` показывает `PartitionCount`, `ReplicationFactor`, лидера и ISR по каждой партиции.

### Создать

```bash
kafka-topics --bootstrap-server kafka-bootstrap-lb:9092 \
  --create \
  --topic payment_events \
  --partitions 1 \
  --replication-factor 1
```

С параметрами хранения:

```bash
kafka-topics --bootstrap-server $BS --create --topic player_events \
  --partitions 3 --replication-factor 1 \
  --config retention.ms=604800000 \
  --config cleanup.policy=delete
```

`--if-not-exists` — не падать, если топик уже есть.

### Удалить

```bash
kafka-topics --bootstrap-server kafka-bootstrap-lb:9092 --delete --topic payment_events
```

Удаление асинхронное: топик пропадает из `--list` не мгновенно.
Требует `delete.topic.enable=true` на брокере (по умолчанию включено).

### Пересоздать (частый приём на stage — «очистить топик»)

```bash
kafka-topics --bootstrap-server kafka-bootstrap-lb:9092 --delete --topic payment_events

kafka-topics --bootstrap-server kafka-bootstrap-lb:9092 \
  --create \
  --topic payment_events \
  --partitions 1 \
  --replication-factor 1
```

Между командами лучше подождать пару секунд и проверить `--list`, иначе `create`
может упасть с `TopicExistsException`.

Альтернатива без удаления — сдвинуть все сообщения в «удалённые» по offset:

```bash
kafka-delete-records --bootstrap-server $BS --offset-json-file /tmp/delete.json
```

```json
{"partitions":[{"topic":"payment_events","partition":0,"offset":-1}],"version":1}
```

`-1` = удалить всё до текущего конца.

### Изменить топик

```bash
# увеличить число партиций (уменьшить нельзя)
kafka-topics --bootstrap-server $BS --alter --topic player_events --partitions 3

# конфиг топика
kafka-configs --bootstrap-server $BS --entity-type topics --entity-name player_events --describe
kafka-configs --bootstrap-server $BS --entity-type topics --entity-name player_events \
  --alter --add-config retention.ms=86400000
kafka-configs --bootstrap-server $BS --entity-type topics --entity-name player_events \
  --alter --delete-config retention.ms
```

---

## Топики проектов

| Топик | Что везёт |
|-------|-----------|
| `player_events` | события игрока (регистрация, контакты, baseInfo) |
| `player_game_events` | игровые события игрока |
| `payment_events` | платежи (депозиты, выводы) |
| `operation_events` | операции |
| `game_transactions` | игровые транзакции |
| `events` | общий event bus между сервисами |
| `events_failed` | DLQ для event bus |
| `assign_prizes` / `assign_prizes_failed` | турнирные призы |

Имена приходят из env: в монолите `APP_ESB_*_TOPIC_NAME`, в antifraud `KAFKA_*_TOPIC_NAME`.

---

## Чтение сообщений (console-consumer)

### Первые N сообщений с начала

```bash
kafka-console-consumer \
  --bootstrap-server $BS \
  --topic payment_events \
  --from-beginning \
  --max-messages 25 \
  --property print.headers=true \
  --property print.value=true
```

### Только новые (ждать, что прилетит сейчас)

Без `--from-beginning` консьюмер читает с конца:

```bash
kafka-console-consumer \
  --bootstrap-server $BS \
  --topic player_events \
  --property print.headers=true \
  --property print.value=true
```

Остановка — `Ctrl+C`. Порядок отладки: сначала запусти consumer, потом в другом
терминале сделай действие (админка, `php yii ...`).

### Полезные `--property`

| Property | Что добавит |
|----------|-------------|
| `print.headers=true` | заголовки (`EventName`, `ProjectCode`, `ClientId`) |
| `print.key=true` | ключ сообщения |
| `print.value=true` | тело (по умолчанию и так true) |
| `print.timestamp=true` | время |
| `print.partition=true` | номер партиции |
| `print.offset=true` | offset |
| `key.separator=' \| '` | разделитель ключ/значение |

Всё сразу:

```bash
kafka-console-consumer --bootstrap-server $BS --topic player_events \
  --from-beginning --max-messages 20 \
  --property print.timestamp=true \
  --property print.partition=true \
  --property print.offset=true \
  --property print.key=true \
  --property print.headers=true
```

### Конкретная партиция и offset

В логах antifraud бывает `Message player_events 0 4` → partition `0`, offset `4`:

```bash
kafka-console-consumer \
  --bootstrap-server $BS \
  --topic player_events \
  --partition 0 \
  --offset 4 \
  --max-messages 1 \
  --property print.headers=true
```

`--offset` принимает число, `earliest` или `latest`.

### Фильтрация

```bash
kafka-console-consumer --bootstrap-server $BS --topic player_events \
  --from-beginning --max-messages 200 \
  --property print.headers=true 2>/dev/null \
  | grep -E 'contacts\.(failed|successful|archived|confirmed)|baseInfo.updated'

# красиво распарсить JSON
kafka-console-consumer --bootstrap-server $BS --topic payment_events \
  --from-beginning --max-messages 5 2>/dev/null | jq
```

`2>/dev/null` убирает служебный шум консьюмера.

---

## Запись сообщений (console-producer)

Для ручного теста консьюмера:

```bash
kafka-console-producer --bootstrap-server $BS --topic player_events
> {"playerId":123,"event":"test"}
> ^D
```

С ключом:

```bash
kafka-console-producer --bootstrap-server $BS --topic player_events \
  --property parse.key=true --property key.separator=:
> 123:{"playerId":123}
```

Из файла:

```bash
kafka-console-producer --bootstrap-server $BS --topic player_events < messages.jsonl
```

---

## Consumer groups — главное для отладки лага

```bash
kafka-consumer-groups --bootstrap-server $BS --list

kafka-consumer-groups --bootstrap-server $BS --describe --group antifraud-service
kafka-consumer-groups --bootstrap-server $BS --describe --all-groups
```

Вывод:

```
GROUP  TOPIC  PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG  CONSUMER-ID  HOST
```

- **`LAG`** — сколько сообщений не прочитано. Растёт → консьюмер не справляется или упал.
- `CONSUMER-ID` пустой → в группе нет живых консьюмеров.

### Сброс offset (перечитать сообщения)

Группа должна быть **неактивна** — сначала останови консьюмер (`scale --replicas=0`).

```bash
# посмотреть, что будет (dry-run по умолчанию)
kafka-consumer-groups --bootstrap-server $BS --group antifraud-service \
  --topic player_events --reset-offsets --to-earliest

# применить
kafka-consumer-groups --bootstrap-server $BS --group antifraud-service \
  --topic player_events --reset-offsets --to-earliest --execute
```

Варианты сброса:

| Флаг | Куда |
|------|------|
| `--to-earliest` | в начало топика |
| `--to-latest` | в конец (пропустить всё накопленное) |
| `--to-offset 100` | на конкретный offset |
| `--shift-by -50` | назад на 50 |
| `--to-datetime 2026-08-27T00:00:00.000` | на момент времени |
| `--by-duration PT1H` | на час назад |

Область: `--topic player_events`, `--topic player_events:0` (одна партиция) или `--all-topics`.

### Удалить группу

```bash
kafka-consumer-groups --bootstrap-server $BS --delete --group antifraud-service
```

---

## Сколько сообщений в топике

```bash
# offsets по партициям (конец топика)
kafka-run-class kafka.tools.GetOffsetShell --broker-list $BS --topic player_events

# начало
kafka-run-class kafka.tools.GetOffsetShell --broker-list $BS --topic player_events --time -2

# итого сообщений = сумма (end - start)
kafka-run-class kafka.tools.GetOffsetShell --broker-list $BS --topic player_events \
  | awk -F: '{sum+=$3} END {print sum}'
```

В новых версиях есть `kafka-get-offsets`:

```bash
kafka-get-offsets --bootstrap-server $BS --topic player_events
```

---

## Брокеры и кластер

```bash
kafka-broker-api-versions --bootstrap-server $BS | head
kafka-metadata-quorum --bootstrap-server $BS describe --status     # KRaft
kafka-configs --bootstrap-server $BS --entity-type brokers --entity-name 0 --describe
kafka-log-dirs --bootstrap-server $BS --describe --json | jq       # размеры на диске
```

---

## Заголовки событий (что смотреть в выводе)

С `print.headers=true` типично:

```
ClientId:...,EventName:player.baseInfo.updated,ProjectCode:slotoking,Version:1
```

| EventName | Когда |
|-----------|--------|
| `player.baseInfo.updated` | обновление игрока (админка и т.д.) |
| `player.contacts.failedToUpdate` | дубль email/phone (`PlayerEnterContactsFailedEvent`) |
| `player.contacts.successfulContactsUpdated` | смена контакта игроком (`PlayerChangedContactsEvent`) |
| `player.contacts.confirmed` | подтверждение phone/email |
| `player.contacts.archived` | архив контактов из `players_archive` |

`ProjectCode` + `ClientId` в headers должны совпадать с записью `operator` в antifraud.

---

## Kafka с Mac (без exec в под)

```bash
kubectl port-forward -n <namespace> svc/kafka-bootstrap-lb 9092:9092

# нужны локальные клиенты
brew install kafka
kafka-topics --bootstrap-server localhost:9092 --list
```

Работает не всегда: брокер отдаёт клиенту свои `advertised.listeners`, и если там
внутрикластерное имя — клиент уйдёт по недоступному адресу. Проще делать `exec` в под.

---

## Заметки и типичные ошибки

| Симптом | Что это |
|---------|---------|
| `Unable to find FetchSessionHandler` после `Processed a total of N messages` | шум при выходе консьюмера, на прочитанное не влияет |
| `LEADER_NOT_AVAILABLE` при первом обращении | топик только создаётся, повтори через секунду |
| `TopicExistsException` сразу после `--delete` | удаление асинхронное, подожди и проверь `--list` |
| Консьюмер молчит | нет `--from-beginning`, а новых сообщений нет |
| `LAG` растёт | консьюмер упал или не успевает: `kubectl get pods`, логи консьюмера |
| Не находит `kafka-topics` | другой образ — попробуй `kafka-topics.sh` или `/opt/bitnami/kafka/bin/` |

---

## См. также

- [rabbitmq.md](rabbitmq.md) — очереди RabbitMQ
- [kubectl-pods-logs-exec.md](kubectl-pods-logs-exec.md) — exec и port-forward
