# PostgreSQL — подключение из bash

---

## Установка клиента (Mac)

```bash
brew install libpq
brew link --force libpq          # если psql не в PATH

psql --version
```

Только клиент без сервера: `libpq`. Полный сервер локально: `brew install postgresql@15`.

---

## Формат подключения

```
postgresql://USER:PASSWORD@HOST:PORT/DATABASE
```

| Параметр | Пример |
|----------|--------|
| host | `localhost`, `db`, `127.0.0.1` |
| port | `5432` (по умолчанию) |
| user | `postgres`, `app_user` |
| database | `app`, `postgres` |

---

## `psql` — интерактивная сессия

```bash
# Минимум (спросит пароль, если нужен)
psql -h localhost -p 5432 -U myuser -d mydb

# С паролем в переменной (не светить в history — см. .pgpass)
PGPASSWORD='secret' psql -h localhost -U myuser -d mydb

# Одна строка URL
psql "postgresql://myuser:secret@localhost:5432/mydb"

# Только localhost, порт по умолчанию
psql -U postgres -d postgres
```

| Флаг | Значение |
|------|----------|
| `-h` | host |
| `-p` | port |
| `-U` | user |
| `-d` | database |
| `-W` | всегда запросить пароль |
| `-w` | никогда не спрашивать пароль |
| `-c` | выполнить SQL и выйти |
| `-f` | выполнить файл SQL |
| `-t` | только строки (без заголовков) |
| `-A` | unaligned вывод |
| `-P pager=off` | без less |

### Одна команда без входа в psql

```bash
psql -h localhost -U myuser -d mydb -c "SELECT version();"
psql -h localhost -U myuser -d mydb -c "\dt"
psql -h localhost -U myuser -d mydb -f migration.sql
```

---

## Переменные окружения

```bash
export PGHOST=localhost
export PGPORT=5432
export PGUSER=myuser
export PGDATABASE=mydb
export PGPASSWORD='secret'          # осторожно: видно в ps/env

psql                              # подключится по env
```

В Symfony / Yii часто в `.env`:

```
DATABASE_URL=postgresql://user:pass@127.0.0.1:5432/app?serverVersion=15
```

Подключение тем же URL:

```bash
psql "$DATABASE_URL"
```

---

## `~/.pgpass` — пароль без ввода (безопаснее PGPASSWORD)

```bash
chmod 600 ~/.pgpass
nano ~/.pgpass
```

Формат строки (четыре двоеточия):

```
hostname:port:database:username:password
```

Примеры:

```
localhost:5432:mydb:myuser:secret
*:5432:*:myuser:secret
127.0.0.1:5433:app:deploy:stage_pass
```

```bash
psql -h localhost -U myuser -d mydb    # пароль из .pgpass
```

---

## Docker / docker compose

Сервис в compose обычно называется `db`:

```bash
# Из хоста (если порт проброшен "5432:5432")
psql -h 127.0.0.1 -p 5432 -U user -d app

# Внутри контейнера (без проброса порта)
docker compose exec db psql -U user -d app

# От пользователя postgres
docker compose exec db psql -U postgres

# Одна команда
docker compose exec -T db psql -U user -d app -c "SELECT 1"
```

`-T` — без TTY (удобно для скриптов и pipe).

### Если `psql` нет на Mac, только в контейнере

```bash
docker compose exec db psql -U user -d app
```

---

## SSH-туннель → локальный `psql`

На сервере Postgres слушает `127.0.0.1:5432`. На Mac:

```bash
# Терминал 1 — держать открытым
ssh -L 5433:127.0.0.1:5432 user@stage-server

# Терминал 2
psql -h 127.0.0.1 -p 5433 -U app_user -d app
```

См. также [../docker/ssh-remote.md](../docker/ssh-remote.md).

---

## Проверка: сервер доступен?

```bash
# TCP
nc -zv localhost 5432

# Через psql
psql -h localhost -U myuser -d mydb -c "SELECT 1 AS ok;"

# Версия сервера
psql -h localhost -U myuser -d mydb -c "SELECT version();"
```

---

## Типичные ошибки

| Сообщение | Что сделать |
|-----------|-------------|
| `connection refused` | сервер не запущен / неверный host-port / Docker не up |
| `password authentication failed` | user/pass, `.pgpass` |
| `database "x" does not exist` | `-d` или создать БД |
| `role "x" does not exist` | пользователь не создан |
| `no pg_hba.conf entry` | сервер не разрешает подключение с этого IP |
| `SSL required` | `psql "postgresql://...?sslmode=require"` |

```bash
# SSL
psql "postgresql://user:pass@host:5432/db?sslmode=require"
```

---

## Другие CLI-утилиты (рядом с psql)

```bash
pg_dump -h localhost -U myuser -d mydb > dump.sql
pg_restore ...
createdb -h localhost -U postgres mydb
dropdb -h localhost -U postgres mydb
```

Подробнее: [backup-restore.md](backup-restore.md).
