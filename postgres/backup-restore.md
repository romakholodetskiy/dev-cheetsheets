# PostgreSQL — бэкап и восстановление

---

## `pg_dump` — логический дамп

```bash
# Весь дамп в SQL-файл (plain)
pg_dump -h localhost -U myuser -d mydb > backup_$(date +%Y%m%d).sql

# Сжатый custom format (удобно для pg_restore)
pg_dump -h localhost -U myuser -d mydb -Fc -f backup.dump

# Только схема / только данные
pg_dump -h localhost -U myuser -d mydb --schema-only > schema.sql
pg_dump -h localhost -U myuser -d mydb --data-only > data.sql

# Одна таблица
pg_dump -h localhost -U myuser -d mydb -t users > users.sql

# Несколько таблиц
pg_dump -h localhost -U myuser -d mydb -t users -t orders > partial.sql
```

| Флаг | Значение |
|------|----------|
| `-Fc` | custom binary (для pg_restore) |
| `-Fd` | directory format |
| `-t` | таблица |
| `--no-owner` | без OWNER (при restore на другой сервер) |
| `--no-acl` | без GRANT |

---

## Восстановление

### Из plain SQL

```bash
psql -h localhost -U myuser -d mydb < backup.sql

# В новую пустую БД
createdb -U postgres mydb_restored
psql -h localhost -U myuser -d mydb_restored < backup.sql
```

### Из custom (`-Fc`)

```bash
pg_restore -h localhost -U myuser -d mydb_restored -Fc backup.dump

# Создать БД и залить
createdb -U postgres mydb_restored
pg_restore -h localhost -U myuser -d mydb_restored --no-owner --no-acl backup.dump
```

### Очистить и залить заново (осторожно)

```bash
pg_restore -h localhost -U myuser -d mydb --clean --if-exists backup.dump
```

---

## Через Docker

```bash
# Дамп из контейнера на хост
docker compose exec -T db pg_dump -U user app > backup.sql

# Custom
docker compose exec -T db pg_dump -U user -Fc app > backup.dump

# Восстановить
docker compose exec -T db psql -U user -d app < backup.sql

cat backup.sql | docker compose exec -T db psql -U user -d app
```

---

## Быстрый дамп одной таблицы в CSV

```bash
psql -h localhost -U user -d db -c "\copy users TO '/tmp/users.csv' CSV HEADER"
```

Или на сервере (нужны права на файл сервера):

```sql
COPY users TO '/var/lib/postgresql/users.csv' CSV HEADER;
```

---

## Клон БД на том же сервере

```bash
createdb -U postgres app_copy -T app
```

Или:

```bash
pg_dump -U postgres app | psql -U postgres app_copy
```

---

## Prod — кратко

- Дампы по cron + хранение вне сервера
- Перед restore на prod — согласование, бэкап текущего состояния
- `--no-owner --no-acl` при переносе между окружениями
- Большие БД: `-Fc`, сжатие, `pg_restore -j 4` (параллель)

```bash
pg_restore -j 4 -U user -d mydb backup.dump
```
