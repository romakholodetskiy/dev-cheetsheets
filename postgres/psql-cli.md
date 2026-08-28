# psql — команды внутри клиента

После `psql -U user -d db` приглашение: `mydb=#` (суперпользователь) или `mydb=>`.

---

## Мета-команды (начинаются с `\`)

| Команда | Действие |
|---------|----------|
| `\?` | справка по `\` командам |
| `\h` | справка по SQL |
| `\q` | выйти |
| `\c dbname` | переключить БД |
| `\c dbname user` | БД + пользователь |
| `\conninfo` | текущее подключение |
| `\dt` | таблицы в public |
| `\dt *.*` | все таблицы всех схем |
| `\dt schema.*` | таблицы схемы |
| `\d table` | структура таблицы |
| `\d+ table` | + размер, описание |
| `\di` | индексы |
| `\dv` | views |
| `\df` | функции |
| `\dn` | схемы |
| `\du` | роли / пользователи |
| `\l` | список баз данных |
| `\x` | expanded вывод (вертикально) |
| `\timing` | время выполнения запросов |
| `\e` | открыть редактор (запрос) |
| `\i file.sql` | выполнить файл |
| `\o file.txt` | писать вывод в файл |
| `\copy` | импорт/экспорт CSV (от имени клиента) |
| `\watch 2` | повторять последний запрос каждые 2 сек |
| `\password username` | сменить пароль |

### Поиск

```sql
-- в psql: таблицы с именем like
\dt *player*
\dt public.*user*
```

```sql
\d+ players
```

---

## Полезные настройки сессии

```sql
\timing on
\x auto
\set PROMPT1 '%/%R%# '
```

Или при запуске:

```bash
psql -h localhost -U user -d db -P expanded=auto
```

---

## `\copy` — CSV без прав суперпользователя на сервере

```sql
-- экспорт в файл на машине, где запущен psql (твой Mac)
\copy (SELECT id, email FROM users WHERE active) TO '/tmp/users.csv' CSV HEADER

-- импорт
\copy users(id, email) FROM '/tmp/users.csv' CSV HEADER
```

Отличие от `COPY ... TO FILE`: `\copy` идёт через клиент.

---

## История и отмена

- `↑` / `↓` — история команд
- `Ctrl+C` — отменить текущий запрос
- `Ctrl+D` — выход (как `\q`)

---

## SQL в одну строку из bash (напоминание)

```bash
psql -U user -d db -c "SELECT count(*) FROM users;"
psql -U user -d db -t -A -c "SELECT count(*) FROM users;"   # только число
```

Скрипт:

```bash
psql -U user -d db <<'SQL'
BEGIN;
UPDATE settings SET value = '1' WHERE key = 'flag';
COMMIT;
SQL
```

---

## Красивый вывод для скриптов

```bash
# CSV
psql -U user -d db -c "COPY (SELECT * FROM users LIMIT 10) TO STDOUT CSV HEADER"

# JSON (PostgreSQL 9.4+)
psql -U user -d db -t -A -c "SELECT row_to_json(t) FROM (SELECT * FROM users LIMIT 5) t;"
```

PostgreSQL 12+:

```sql
SELECT json_agg(t) FROM (SELECT * FROM users LIMIT 5) t;
```
