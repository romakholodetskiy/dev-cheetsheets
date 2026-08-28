# PostgreSQL — полезные SQL-запросы

Подключись: `psql -U user -d db` → см. [connect.md](connect.md).

---

## Информация о сервере

```sql
SELECT version();
SHOW server_version;
SELECT current_database(), current_user, inet_server_addr(), inet_server_port();
SELECT now();
```

---

## Таблицы и колонки

```sql
-- Все таблицы public
SELECT tablename FROM pg_tables WHERE schemaname = 'public' ORDER BY tablename;

-- Колонки таблицы
SELECT column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name = 'users'
ORDER BY ordinal_position;

-- Первичные ключи
SELECT tc.table_name, kcu.column_name
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
  ON tc.constraint_name = kcu.constraint_name
WHERE tc.constraint_type = 'PRIMARY KEY' AND tc.table_schema = 'public';
```

---

## Размеры

```sql
-- Размер БД
SELECT pg_size_pretty(pg_database_size(current_database()));

-- Размер таблиц (топ)
SELECT
    relname AS table,
    pg_size_pretty(pg_total_relation_size(relid)) AS total
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 20;

-- Только таблица
SELECT pg_size_pretty(pg_total_relation_size('public.users'));
```

---

## Индексы

```sql
-- Индексы таблицы
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'users';

-- Неиспользуемые индексы (осторожно: статистика должна накопиться)
SELECT schemaname, relname, indexrelname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0 AND schemaname = 'public';
```

---

## Активные запросы и блокировки

```sql
-- Кто что выполняет
SELECT pid, usename, datname, state, query_start, left(query, 80) AS query
FROM pg_stat_activity
WHERE datname = current_database()
  AND pid <> pg_backend_pid()
ORDER BY query_start;

-- Долгие запросы (> 5 мин)
SELECT pid, now() - query_start AS duration, query
FROM pg_stat_activity
WHERE state = 'active' AND now() - query_start > interval '5 minutes';

-- Завершить запрос
SELECT pg_cancel_backend(12345);   -- мягко
SELECT pg_terminate_backend(12345); -- жёстко
```

```sql
-- Блокировки
SELECT blocked_locks.pid AS blocked_pid,
       blocking_locks.pid AS blocking_pid,
       blocked_activity.query AS blocked_query,
       blocking_activity.query AS blocking_query
FROM pg_catalog.pg_locks blocked_locks
JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
JOIN pg_catalog.pg_locks blocking_locks
  ON blocking_locks.locktype = blocked_locks.locktype
  AND blocking_locks.database IS NOT DISTINCT FROM blocked_locks.database
  AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation
  AND blocking_locks.page IS NOT DISTINCT FROM blocked_locks.page
  AND blocking_locks.tuple IS NOT DISTINCT FROM blocked_locks.tuple
  AND blocking_locks.virtualxid IS NOT DISTINCT FROM blocked_locks.virtualxid
  AND blocking_locks.transactionid IS NOT DISTINCT FROM blocked_locks.transactionid
  AND blocking_locks.classid IS NOT DISTINCT FROM blocked_locks.classid
  AND blocking_locks.objid IS NOT DISTINCT FROM blocked_locks.objid
  AND blocking_locks.objsubid IS NOT DISTINCT FROM blocked_locks.objsubid
  AND blocking_locks.pid != blocked_locks.pid
JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_activity.pid = blocking_locks.pid
WHERE NOT blocked_locks.granted;
```

---

## COUNT и EXISTS

```sql
SELECT count(*) FROM users;
SELECT count(*) FROM users WHERE created_at > now() - interval '7 days';

-- Быстрая проверка наличия
SELECT EXISTS (SELECT 1 FROM users WHERE email = 'a@b.c');
```

---

## Транзакции

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
-- ROLLBACK;  при ошибке
```

---

## JSON / JSONB

```sql
-- Колонка jsonb
SELECT data->>'name' AS name FROM events WHERE data @> '{"type": "login"}';
SELECT data #>> '{user,id}' FROM events;

-- Индекс GIN (пример)
CREATE INDEX idx_events_data ON events USING GIN (data);
```

---

## Поиск по тексту в данных

```sql
SELECT * FROM users WHERE email ILIKE '%@gmail.com';
SELECT * FROM users WHERE lower(email) = lower('Test@Mail.com');
```

---

## `EXPLAIN` — план запроса

```sql
EXPLAIN SELECT * FROM users WHERE email = 'x@y.z';
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'x@y.z';
```

---

## Последовательности (serial / identity)

```sql
SELECT last_value FROM users_id_seq;
SELECT pg_get_serial_sequence('users', 'id');

-- Сброс после импорта (осторожно)
SELECT setval(pg_get_serial_sequence('users', 'id'), (SELECT max(id) FROM users));
```

---

## Vacuum / analyze (обслуживание)

```sql
VACUUM ANALYZE users;
VACUUM FULL users;   -- блокирует таблицу, редко на prod без окна

ANALYZE users;
```

Обычно autovacuum справляется сам; ручной `ANALYZE` после массового импорта.

---

## Полезные one-liners из bash

```bash
# Количество строк
psql -U user -d db -t -A -c "SELECT count(*) FROM users;"

# Список таблиц
psql -U user -d db -t -A -c "SELECT tablename FROM pg_tables WHERE schemaname='public';"

# Размер БД
psql -U user -d db -t -A -c "SELECT pg_size_pretty(pg_database_size(current_database()));"
```
