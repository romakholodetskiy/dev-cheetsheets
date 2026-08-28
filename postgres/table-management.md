# PostgreSQL — управление таблицами и данными

Подключись: `psql -U user -d db` → см. [connect.md](connect.md).

Осторожно с `DROP`, `TRUNCATE`, `DELETE`, `UPDATE`: сначала проверь `SELECT`, затем запускай изменение в транзакции.

---

## Безопасный шаблон

```sql
BEGIN;

-- 1. Проверить, что будет изменено
SELECT *
FROM public.users
WHERE id = 123;

-- 2. Изменить данные или структуру
UPDATE public.users
SET status = 'blocked'
WHERE id = 123;

-- 3. Проверить результат
SELECT *
FROM public.users
WHERE id = 123;

-- Если все ок
COMMIT;

-- Если ошибка
-- ROLLBACK;
```

---

## Создание таблицы

```sql
CREATE TABLE public.users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(255),
    status VARCHAR(50) NOT NULL DEFAULT 'active',
    balance NUMERIC(12, 2) NOT NULL DEFAULT 0,
    is_verified BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMP WITHOUT TIME ZONE NOT NULL DEFAULT now(),
    updated_at TIMESTAMP WITHOUT TIME ZONE
);
```

```sql
-- Создать таблицу только если ее нет
CREATE TABLE IF NOT EXISTS public.user_logs (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    action VARCHAR(100) NOT NULL,
    created_at TIMESTAMP WITHOUT TIME ZONE NOT NULL DEFAULT now()
);
```

```sql
-- Создать таблицу из результата SELECT
CREATE TABLE public.active_users AS
SELECT id, email, name
FROM public.users
WHERE status = 'active';
```

---

## Удаление таблицы

```sql
-- Удалить таблицу
DROP TABLE public.user_logs;

-- Удалить, если существует
DROP TABLE IF EXISTS public.user_logs;

-- Удалить вместе с зависимостями (осторожно)
DROP TABLE IF EXISTS public.user_logs CASCADE;

-- Запретить удаление, если есть зависимости
DROP TABLE IF EXISTS public.user_logs RESTRICT;
```

---

## Очистка таблицы

```sql
-- Удалить все строки, но оставить таблицу
TRUNCATE TABLE public.user_logs;

-- Очистить и сбросить sequence/id
TRUNCATE TABLE public.user_logs RESTART IDENTITY;

-- Очистить с зависимыми таблицами
TRUNCATE TABLE public.user_logs CASCADE;
```

---

## Добавление колонок

```sql
-- Добавить nullable-колонку
ALTER TABLE public.users
ADD COLUMN phone VARCHAR(50);

-- Добавить колонку со значением по умолчанию
ALTER TABLE public.users
ADD COLUMN source VARCHAR(50) NOT NULL DEFAULT 'manual';

-- Добавить несколько колонок
ALTER TABLE public.users
ADD COLUMN last_login_at TIMESTAMP WITHOUT TIME ZONE,
ADD COLUMN login_count INTEGER NOT NULL DEFAULT 0;

-- Добавить колонку, если ее нет
ALTER TABLE public.users
ADD COLUMN IF NOT EXISTS locale VARCHAR(10);
```

---

## Изменение колонок

```sql
-- Переименовать колонку
ALTER TABLE public.users
RENAME COLUMN name TO full_name;

-- Изменить тип колонки
ALTER TABLE public.users
ALTER COLUMN balance TYPE NUMERIC(14, 2);

-- Изменить тип с явным преобразованием
ALTER TABLE public.users
ALTER COLUMN id TYPE BIGINT USING id::BIGINT;

-- Сделать колонку NOT NULL
ALTER TABLE public.users
ALTER COLUMN email SET NOT NULL;

-- Разрешить NULL
ALTER TABLE public.users
ALTER COLUMN phone DROP NOT NULL;

-- Добавить default
ALTER TABLE public.users
ALTER COLUMN status SET DEFAULT 'active';

-- Удалить default
ALTER TABLE public.users
ALTER COLUMN status DROP DEFAULT;
```

---

## Удаление колонок

```sql
-- Удалить колонку
ALTER TABLE public.users
DROP COLUMN phone;

-- Удалить колонку, если существует
ALTER TABLE public.users
DROP COLUMN IF EXISTS phone;

-- Удалить несколько колонок
ALTER TABLE public.users
DROP COLUMN IF EXISTS source,
DROP COLUMN IF EXISTS locale;

-- Удалить колонку вместе с зависимостями (осторожно)
ALTER TABLE public.users
DROP COLUMN IF EXISTS old_field CASCADE;
```

---

## Переименование

```sql
-- Переименовать таблицу
ALTER TABLE public.users
RENAME TO app_users;

-- Переименовать индекс
ALTER INDEX public.idx_users_email
RENAME TO idx_app_users_email;

-- Переименовать constraint
ALTER TABLE public.users
RENAME CONSTRAINT users_email_key TO uq_users_email;
```

---

## Индексы

```sql
-- Обычный индекс
CREATE INDEX idx_users_status
ON public.users (status);

-- Уникальный индекс
CREATE UNIQUE INDEX uq_users_email
ON public.users (email);

-- Составной индекс
CREATE INDEX idx_users_status_created_at
ON public.users (status, created_at);

-- Частичный индекс
CREATE INDEX idx_users_active_email
ON public.users (email)
WHERE status = 'active';

-- Индекс без долгой блокировки записи (вне транзакции)
CREATE INDEX CONCURRENTLY idx_users_created_at
ON public.users (created_at);
```

```sql
-- Посмотреть индексы таблицы
SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename = 'users';
```

```sql
-- Удалить индекс
DROP INDEX public.idx_users_status;

-- Удалить индекс, если существует
DROP INDEX IF EXISTS public.idx_users_status;

-- Удалить индекс без долгой блокировки записи (вне транзакции)
DROP INDEX CONCURRENTLY IF EXISTS public.idx_users_created_at;
```

---

## Primary Key, Unique, Check

```sql
-- Добавить primary key
ALTER TABLE public.users
ADD CONSTRAINT pk_users PRIMARY KEY (id);

-- Удалить primary key
ALTER TABLE public.users
DROP CONSTRAINT pk_users;

-- Добавить unique constraint
ALTER TABLE public.users
ADD CONSTRAINT uq_users_email UNIQUE (email);

-- Добавить check constraint
ALTER TABLE public.users
ADD CONSTRAINT chk_users_balance_non_negative CHECK (balance >= 0);

-- Удалить constraint
ALTER TABLE public.users
DROP CONSTRAINT IF EXISTS chk_users_balance_non_negative;
```

---

## Foreign Key

```sql
-- Добавить внешний ключ
ALTER TABLE public.user_logs
ADD CONSTRAINT fk_user_logs_user_id
FOREIGN KEY (user_id)
REFERENCES public.users (id);

-- Внешний ключ с удалением дочерних строк
ALTER TABLE public.user_logs
ADD CONSTRAINT fk_user_logs_user_id
FOREIGN KEY (user_id)
REFERENCES public.users (id)
ON DELETE CASCADE;

-- Внешний ключ с обнулением ссылки
ALTER TABLE public.user_logs
ADD CONSTRAINT fk_user_logs_user_id
FOREIGN KEY (user_id)
REFERENCES public.users (id)
ON DELETE SET NULL;

-- Удалить внешний ключ
ALTER TABLE public.user_logs
DROP CONSTRAINT IF EXISTS fk_user_logs_user_id;
```

---

## Sequences и автоинкремент

```sql
-- Посмотреть sequence для serial/bigserial
SELECT pg_get_serial_sequence('public.users', 'id');

-- Сбросить sequence на max(id)
SELECT setval(
    pg_get_serial_sequence('public.users', 'id'),
    COALESCE((SELECT max(id) FROM public.users), 1)
);

-- Задать следующее значение вручную
ALTER SEQUENCE public.users_id_seq RESTART WITH 1000;
```

---

## Добавление строк

```sql
-- Добавить одну строку
INSERT INTO public.users (email, name, status)
VALUES ('user@example.com', 'John', 'active');

-- Добавить несколько строк
INSERT INTO public.users (email, name, status)
VALUES
    ('one@example.com', 'One', 'active'),
    ('two@example.com', 'Two', 'blocked');

-- Добавить и вернуть созданную строку
INSERT INTO public.users (email, name)
VALUES ('new@example.com', 'New User')
RETURNING *;
```

---

## Изменение строк и отдельных колонок

```sql
-- Обновить одну колонку у одной строки
UPDATE public.users
SET status = 'blocked'
WHERE id = 123;

-- Обновить несколько колонок
UPDATE public.users
SET
    status = 'active',
    updated_at = now()
WHERE id = 123;

-- Увеличить числовое значение
UPDATE public.users
SET balance = balance + 100
WHERE id = 123;

-- Обновить NULL-значения
UPDATE public.users
SET name = 'Unknown'
WHERE name IS NULL;

-- Обновить по условию из другой таблицы
UPDATE public.users u
SET status = 'vip'
FROM public.user_segments s
WHERE s.user_id = u.id
  AND s.segment = 'vip';

-- Обновить и вернуть измененные строки
UPDATE public.users
SET status = 'blocked'
WHERE id = 123
RETURNING *;
```

---

## Upsert

```sql
-- Вставить или обновить по unique/primary key
INSERT INTO public.users (email, name, status)
VALUES ('user@example.com', 'John Updated', 'active')
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name,
    status = EXCLUDED.status,
    updated_at = now()
RETURNING *;

-- Вставить или ничего не делать при конфликте
INSERT INTO public.users (email, name)
VALUES ('user@example.com', 'John')
ON CONFLICT (email) DO NOTHING;
```

---

## Удаление строк

```sql
-- Сначала проверить
SELECT *
FROM public.users
WHERE status = 'deleted';

-- Удалить строки
DELETE FROM public.users
WHERE status = 'deleted';

-- Удалить одну строку и вернуть ее
DELETE FROM public.users
WHERE id = 123
RETURNING *;
```

---

## Копирование данных между таблицами

```sql
-- Скопировать строки из одной таблицы в другую
INSERT INTO public.user_logs (user_id, action, created_at)
SELECT id, 'created_from_import', now()
FROM public.users
WHERE source = 'import';

-- Создать backup-таблицу
CREATE TABLE public.users_backup AS
SELECT *
FROM public.users;
```

---

## Комментарии

```sql
-- Комментарий к таблице
COMMENT ON TABLE public.users IS 'Application users';

-- Комментарий к колонке
COMMENT ON COLUMN public.users.email IS 'User email address';
```

---

## Проверки перед изменениями

```sql
-- Описание таблицы внутри psql
\d+ public.users

-- Колонки таблицы
SELECT column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'users'
ORDER BY ordinal_position;

-- Constraints таблицы
SELECT conname, contype, pg_get_constraintdef(oid) AS definition
FROM pg_constraint
WHERE conrelid = 'public.users'::regclass;

-- Индексы таблицы
SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename = 'users';

-- Примерный размер таблицы
SELECT pg_size_pretty(pg_total_relation_size('public.users'));
```
