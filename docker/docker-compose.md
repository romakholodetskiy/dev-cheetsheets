# Docker Compose — шпаргалка

> **Compose** — один файл (или несколько) описывает **все сервисы** проекта: app, db, redis, nginx.  
> Одна команда поднимает/гасит весь стек.

Файлы:
- `docker-compose.yml` — основной
- `docker-compose.override.yml` — локальные правки (часто gitignore)
- `compose.yaml` — то же, новое имя (Compose v2)

---

## Базовые команды (Compose V2)

```bash
# В корне проекта, где лежит docker-compose.yml
cd ~/PhpstormProjects/my-project

docker compose up                  # поднять все сервисы (логи в терминал)
docker compose up -d               # detached — в фоне (чаще всего)
docker compose down                # остановить и удалить контейнеры
docker compose down -v             # + удалить volumes (БД сотрётся!)
docker compose stop                # остановить, не удалять
docker compose start               # запустить снова
docker compose restart             # перезапуск
docker compose restart php         # один сервис
```

| Команда | Когда |
|---------|--------|
| `up -d` | начать работу |
| `down` | закончить, освободить порты |
| `down -v` | сбросить БД/volumes |
| `restart` | после смены env без rebuild |

---

## Статус и логи

```bash
docker compose ps                  # статус сервисов
docker compose ps -a
docker compose logs                # все сервисы
docker compose logs -f             # follow
docker compose logs -f php         # один сервис
docker compose logs --tail=200 db
```

---

## Exec — зайти в контейнер / выполнить команду

```bash
# Shell в сервисе (имя из compose, не container_name)
docker compose exec php bash
docker compose exec php sh
docker compose exec db psql -U user -d dbname

# Одна команда
docker compose exec php php bin/console cache:clear
docker compose exec php composer install

# Если сервис не запущен — run (одноразовый контейнер)
docker compose run --rm php php -v
docker compose run --rm php composer install
```

| | `exec` | `run` |
|---|--------|--------|
| Контейнер | уже запущенный сервис | новый одноразовый |
| Типично | shell, console | migrate, composer |

---

## Сборка образов

```bash
docker compose build               # собрать все с build:
docker compose build php           # один сервис
docker compose up -d --build       # up + пересборка
docker compose build --no-cache      # без кэша слоёв
```

---

## Несколько файлов compose

```bash
# Явно указать файлы (порядок важен — последний перекрывает)
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Prod
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

**override** — `docker-compose.override.yml` подхватывается **автоматически** рядом с основным.

---

## Пример `docker-compose.yml` (типовой PHP + DB)

```yaml
services:
  php:
    build:
      context: .
      dockerfile: docker/php/Dockerfile
    volumes:
      - .:/app                    # код с хоста в контейнер
    environment:
      DATABASE_URL: postgres://user:pass@db:5432/app
    depends_on:
      - db
    networks:
      - appnet

  nginx:
    image: nginx:alpine
    ports:
      - "8080:80"                 # localhost:8080 → nginx
    volumes:
      - .:/app
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - php
    networks:
      - appnet

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"               # доступ с хоста (опционально)
    networks:
      - appnet

volumes:
  pgdata:

networks:
  appnet:
```

**Важно:** сервис `db` внутри сети доступен по hostname **`db`**, не `localhost`.

---

## Полезные ключи в compose

### `services.*.ports`

```yaml
ports:
  - "8080:80"       # хост:контейнер
  - "127.0.0.1:5432:5432"   # только localhost
```

### `volumes`

```yaml
volumes:
  - .:/app                          # bind — dev
  - ./var:/app/var
  - named_vol:/data                   # named volume
```

### `environment` и `.env`

```yaml
environment:
  APP_ENV: dev
env_file:
  - .env
```

Compose читает `.env` для **подстановки** `${VAR}` в yaml:
```yaml
ports:
  - "${APP_PORT:-8080}:80"
```

### `depends_on`

```yaml
depends_on:
  - db
```

Только порядок старта, **не ждёт** готовности БД. Для healthcheck — см. ниже.

### `healthcheck`

```yaml
db:
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U user -d app"]
    interval: 5s
    timeout: 3s
    retries: 5
php:
  depends_on:
    db:
      condition: service_healthy
```

### `profiles` — сервисы не всегда

```yaml
  mailhog:
    image: mailhog/mailhog
    profiles: ["dev"]
```

```bash
docker compose --profile dev up -d
```

---

## Переменные и конфиг

```bash
# Какие env видит compose
docker compose config              # итоговый YAML после merge
docker compose config --services   # список сервисов
docker compose config --volumes
```

---

## Масштабирование (несколько реплик)

```bash
docker compose up -d --scale worker=3
```

---

## Типичные сценарии

### Первый запуск проекта

```bash
cp .env.example .env
docker compose build
docker compose up -d
docker compose ps
docker compose logs -f
```

### После pull (новый compose / Dockerfile)

```bash
docker compose down
docker compose up -d --build
```

### Миграции БД (Symfony)

```bash
docker compose exec php php bin/console doctrine:migrations:migrate
```

### Yii / skg (пример — путь зависит от проекта)

```bash
docker compose exec php php yii migrate
```

### Composer

```bash
docker compose exec php composer install
docker compose run --rm php composer require package/name
```

### Очистить всё и начать с нуля

```bash
docker compose down -v
docker compose up -d --build
```

### Порт занят

```bash
lsof -i :8080
# сменить в compose "8081:80" или убить процесс
```

### Посмотреть IP сервиса в сети

```bash
docker compose exec php ping db
docker network inspect $(docker compose ps -q php | xargs docker inspect -f '{{range .NetworkSettings.Networks}}{{.NetworkID}}{{end}}' | head -1) 2>/dev/null
# проще: docker compose exec php getent hosts db
```

---

## Docker Compose vs старый `docker-compose`

| | Compose V2 | Старый |
|---|------------|--------|
| Команда | `docker compose` | `docker-compose` |
| Установка | плагин к Docker | отдельный binary |

В шпаргалках используй **`docker compose`** (с пробелом).

---

## Makefile (часто в проектах)

```makefile
up:
	docker compose up -d
down:
	docker compose down
logs:
	docker compose logs -f
bash:
	docker compose exec php bash
```

```bash
make up
make bash
```
