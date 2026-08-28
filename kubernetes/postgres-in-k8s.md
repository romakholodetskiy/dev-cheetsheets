# PostgreSQL в кластере — psql, дампы, port-forward

Два подхода: зайти в под и работать там, или пробросить порт и работать локальным
клиентом (удобнее — история, `\e`, копипаст).

Общие команды psql и SQL — в [../postgres/](../postgres/). Здесь только специфика Kubernetes.

---

## Найти под с базой

```bash
kubectl get pods -A | grep -E 'postgres|pg-'
kubectl get sts -A | grep postgres
kubectl get svc -n <namespace> | grep postgres
```

Postgres обычно StatefulSet → имя пода стабильное: `postgres-0`.

---

## Вариант 1: psql внутри пода

```bash
kubectl exec -it -n common-stage postgres-0 -- psql -U postgres -d antifraud_service
```

Одна команда без входа:

```bash
kubectl exec -n common-stage postgres-0 -- \
  psql -U postgres -d antifraud_service -c "SELECT count(*) FROM player;"

# только значение, без рамки и заголовка
kubectl exec -n common-stage postgres-0 -- \
  psql -U postgres -d antifraud_service -tAc "SELECT count(*) FROM player;"
```

Список баз:

```bash
kubectl exec -n common-stage postgres-0 -- psql -U postgres -c '\l'
```

Скрипт из файла на Mac:

```bash
kubectl exec -i -n common-stage postgres-0 -- \
  psql -U postgres -d antifraud_service < ./query.sql
```

`-i` (без `-t`) обязателен, чтобы stdin ушёл в под.

---

## Вариант 2: port-forward + локальный psql (рекомендуется)

```bash
kubectl port-forward -n common-stage svc/postgres 5433:5432
```

В другом терминале:

```bash
psql -h 127.0.0.1 -p 5433 -U postgres -d antifraud_service
```

Локальный порт `5433`, чтобы не конфликтовать с локальным Postgres на `5432`.

Плюсы: работает `\e`, история команд, `\copy` пишет файл сразу на Mac, можно
подключить DataGrip / PhpStorm Database к `127.0.0.1:5433`.

Форвард на StatefulSet-под напрямую (если сервиса нет):

```bash
kubectl port-forward -n common-stage pod/postgres-0 5433:5432
```

---

## Найти пароль

Он почти всегда в secret:

```bash
kubectl get secrets -n common-stage | grep -i -E 'postgres|db'

kubectl get secret postgres-credentials -o jsonpath='{.data}' \
  | jq -r 'to_entries[] | "\(.key)=\(.value | @base64d)"'

kubectl get secret postgres-credentials -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d; echo
```

Либо из окружения самого пода:

```bash
kubectl exec -n common-stage postgres-0 -- env | grep -i postgres
kubectl exec -n common-stage deploy/antifraud-service -- printenv DATABASE_URL
```

Чтобы не вводить пароль каждый раз:

```bash
export PGPASSWORD=$(kubectl get secret postgres-credentials \
  -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d)
psql -h 127.0.0.1 -p 5433 -U postgres -d antifraud_service
```

---

## Дампы

### Из пода сразу на Mac

```bash
kubectl exec -n common-stage postgres-0 -- \
  pg_dump -U postgres -d antifraud_service > ./af.sql

# сжатый custom-формат (для pg_restore)
kubectl exec -n common-stage postgres-0 -- \
  pg_dump -U postgres -Fc -d antifraud_service > ./af.dump

# только схема
kubectl exec -n common-stage postgres-0 -- \
  pg_dump -U postgres -s -d antifraud_service > ./schema.sql

# одна таблица
kubectl exec -n common-stage postgres-0 -- \
  pg_dump -U postgres -d antifraud_service -t player_attribute > ./pa.sql
```

Через port-forward то же самое локальным `pg_dump` (клиент из `brew install libpq`):

```bash
pg_dump -h 127.0.0.1 -p 5433 -U postgres -Fc -d antifraud_service > af.dump
```

### Залить дамп в локальную БД

```bash
createdb -h localhost -U user antifraud_local
psql -h localhost -U user -d antifraud_local < af.sql

# custom-формат
pg_restore -h localhost -U user -d antifraud_local --no-owner --no-privileges af.dump
```

`--no-owner --no-privileges` избавляет от ошибок «role does not exist»,
когда на stage другие роли.

### Залить дамп в под (осторожно)

```bash
kubectl exec -i -n common-stage postgres-0 -- \
  psql -U postgres -d antifraud_service < ./af.sql
```

На prod так не делают — только через согласованную процедуру.

### Только несколько таблиц с данными

```bash
kubectl exec -n common-stage postgres-0 -- \
  pg_dump -U postgres -d antifraud_service \
    -t alert_rule -t alert_incident --data-only --column-inserts > ./alerts.sql
```

`--column-inserts` даёт `INSERT INTO ... (col) VALUES (...)` — легко править руками.

---

## CSV из кластера

```bash
kubectl exec -n common-stage postgres-0 -- psql -U postgres -d antifraud_service \
  -c "COPY (SELECT id, created_at FROM alert_incident LIMIT 1000) TO STDOUT CSV HEADER" \
  > incidents.csv
```

Через port-forward — обычный `\copy`:

```sql
\copy (SELECT * FROM alert_incident LIMIT 1000) TO '/tmp/inc.csv' CSV HEADER
```

---

## Диагностика базы в кластере

```bash
# место на диске PVC
kubectl exec -n common-stage postgres-0 -- df -h /var/lib/postgresql/data

# размер БД
kubectl exec -n common-stage postgres-0 -- psql -U postgres -tAc \
  "SELECT pg_size_pretty(pg_database_size('antifraud_service'));"

# активные запросы
kubectl exec -n common-stage postgres-0 -- psql -U postgres -d antifraud_service -c \
  "SELECT pid, state, now()-query_start AS dur, left(query,80)
   FROM pg_stat_activity WHERE state != 'idle' ORDER BY dur DESC;"

# блокировки
kubectl exec -n common-stage postgres-0 -- psql -U postgres -d antifraud_service -c \
  "SELECT * FROM pg_locks WHERE NOT granted;"

# число подключений против лимита
kubectl exec -n common-stage postgres-0 -- psql -U postgres -tAc \
  "SELECT count(*), current_setting('max_connections') FROM pg_stat_activity;"
```

Убить зависший запрос:

```bash
kubectl exec -n common-stage postgres-0 -- psql -U postgres -c \
  "SELECT pg_cancel_backend(12345);"     # мягко
kubectl exec -n common-stage postgres-0 -- psql -U postgres -c \
  "SELECT pg_terminate_backend(12345);"  # жёстко
```

Больше SQL — [../postgres/queries.md](../postgres/queries.md).

---

## Логи Postgres

```bash
kubectl logs -n common-stage postgres-0 --tail=200
kubectl logs -n common-stage postgres-0 -f | grep -i error

# если пишет в файл внутри пода
kubectl exec -n common-stage postgres-0 -- ls /var/lib/postgresql/data/log
kubectl exec -n common-stage postgres-0 -- tail -100 /var/lib/postgresql/data/log/postgresql.log
```

---

## Клиент-под, если psql нет ни на Mac, ни в поде приложения

```bash
kubectl run tmp-psql --rm -it --image=postgres:17-alpine --restart=Never -- \
  psql -h postgres -U postgres -d antifraud_service
```

Пароль спросит; либо передай через env:

```bash
kubectl run tmp-psql --rm -it --restart=Never --image=postgres:17-alpine \
  --env="PGPASSWORD=$PGPASSWORD" -- psql -h postgres -U postgres -d antifraud_service
```

---

## Миграции приложения в кластере

Не в поде Postgres, а в поде приложения:

```bash
# Symfony / antifraud
kubectl exec -it deploy/antifraud-service -- php bin/console doctrine:migrations:status
kubectl exec -it deploy/antifraud-service -- php bin/console doctrine:migrations:migrate --no-interaction

# Yii 1 / skg
kubectl exec -it deploy/skg-backend -- php yiic migrate --interactive=0
```

В проектах обычно есть отдельный Job — лучше запускать его, там правильное окружение:

```bash
kubectl get jobs | grep migration
kubectl create job manual-migrate --from=cronjob/migration
kubectl logs -f job/manual-migrate
```

---

## Типичные проблемы

| Симптом | Причина |
|---------|---------|
| `connection refused` на 127.0.0.1:5433 | port-forward не запущен или упал |
| `bind: address already in use` | локальный порт занят: `lsof -i :5433` |
| port-forward отваливается | под перезапустился; форвард надо перезапустить |
| `password authentication failed` | пароль из другого secret / другого окружения |
| `database "x" does not exist` | в test-окружении имя с суффиксом `_test` |
| `too many connections` | воркеры не закрывают соединения; `pg_stat_activity` |
| `pg_dump: server version mismatch` | локальный клиент старее сервера — дампь внутри пода |

---

## См. также

- [../postgres/](../postgres/) — psql, SQL, дампы, права
- [kubectl-pods-logs-exec.md](kubectl-pods-logs-exec.md) — exec, cp, port-forward
- [kubectl-config-secrets.md](kubectl-config-secrets.md) — как достать пароль
