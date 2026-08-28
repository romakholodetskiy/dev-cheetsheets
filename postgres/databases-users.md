# PostgreSQL — базы, пользователи, права

Выполнять от суперпользователя (`postgres`) или роли с `CREATEDB` / `CREATEROLE`.

```bash
psql -U postgres -d postgres
# или
docker compose exec db psql -U postgres
```

---

## Базы данных

```sql
-- Список
\l
SELECT datname FROM pg_database;

-- Создать
CREATE DATABASE app
    ENCODING 'UTF8'
    LC_COLLATE 'en_US.UTF-8'
    LC_CTYPE 'en_US.UTF-8'
    TEMPLATE template0;

-- Проще (наследует locale кластера)
CREATE DATABASE app;

-- Удалить (осторожно)
DROP DATABASE app;

-- Переименовать
ALTER DATABASE app RENAME TO app_old;

-- Владелец
ALTER DATABASE app OWNER TO app_user;
```

Из bash:

```bash
createdb -U postgres app
dropdb -U postgres app
```

---

## Пользователи (роли)

В PostgreSQL **роль = пользователь** (логин) или группа.

```sql
-- Создать пользователя с паролем
CREATE USER app_user WITH PASSWORD 'strong_password';

-- То же через ROLE
CREATE ROLE app_user LOGIN PASSWORD 'strong_password';

-- Суперпользователь (только dev!)
CREATE USER dev_admin WITH SUPERUSER PASSWORD 'dev';

-- Удалить
DROP ROLE app_user;

-- Сменить пароль
ALTER USER app_user WITH PASSWORD 'new_pass';
```

```sql
-- Список ролей
\du
SELECT rolname, rolcanlogin, rolsuper FROM pg_roles;
```

---

## Права на базу и схему

```sql
-- Доступ к БД
GRANT CONNECT ON DATABASE app TO app_user;

-- Схема public
GRANT USAGE ON SCHEMA public TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;

-- Будущие таблицы
ALTER DEFAULT PRIVILEGES IN SCHEMA public
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_user;

-- Только чтение
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_user;
```

```sql
-- Отозвать
REVOKE ALL ON DATABASE app FROM app_user;
```

---

## Схемы

```sql
CREATE SCHEMA IF NOT EXISTS billing;
GRANT USAGE ON SCHEMA billing TO app_user;
GRANT ALL ON ALL TABLES IN SCHEMA billing TO app_user;

-- Поиск по схемам (search_path)
SET search_path TO public, billing;
SHOW search_path;

-- Для пользователя по умолчанию
ALTER USER app_user SET search_path TO public, billing;
```

---

## Подключение к другой БД из psql

```sql
\c app
\c app app_user
```

---

## Расширения (часто в проектах)

```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS citext;

\dx    -- список расширений
```

---

## Миграции (контекст)

| Стек | Команда |
|------|---------|
| Symfony Doctrine | `php bin/console doctrine:migrations:migrate` |
| Yii | `php yii migrate` |
| raw SQL | `psql -f migration.sql` или `\i migration.sql` |

Проверить применённые миграции Doctrine:

```sql
SELECT * FROM doctrine_migration_versions ORDER BY executed_at;
```

---

## Типичный setup для приложения (dev)

```sql
CREATE USER app_user WITH PASSWORD 'app';
CREATE DATABASE app OWNER app_user;
GRANT ALL PRIVILEGES ON DATABASE app TO app_user;

\c app
GRANT ALL ON SCHEMA public TO app_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO app_user;
```
