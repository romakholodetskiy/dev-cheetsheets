# Docker — удаление, образы, локальная сборка front-ui

> Дополнение к [docker-basics.md](docker-basics.md) и [docker-compose.md](docker-compose.md).  
> Сценарии: почистить контейнеры/образы, понять `build` vs `pull`, собрать `admin-ui` локально, типичные ошибки (`manifest unknown`, `docker.local`).

---

## Посмотреть, что есть

```bash
docker ps                           # запущенные контейнеры
docker ps -a                        # все (включая stopped)
docker images                       # локальные образы
docker compose ps                   # сервисы текущего compose-проекта
docker system df                    # сколько места занято
```

Фильтр по имени:

```bash
docker ps -a --filter "name=front-ui"
docker images 'dhub.infng.net/admin-ui/*'
```

---

## Удаление контейнеров

### Один контейнер

```bash
docker stop CONTAINER_NAME_OR_ID    # остановить
docker rm CONTAINER_NAME_OR_ID      # удалить (только если stopped)
docker rm -f CONTAINER_NAME_OR_ID   # stop + remove сразу
```

### Через compose (предпочтительно в проекте)

```bash
cd ~/PhpstormProjects/verification-center

docker compose stop front-ui        # остановить сервис
docker compose rm -f front-ui       # удалить контейнер сервиса
docker compose down                 # все сервисы проекта: stop + remove контейнеров
docker compose down -v              # + удалить volumes (БД сотрётся!)
```

| Команда | Что удаляет |
|---------|-------------|
| `stop` | только останавливает |
| `rm` | контейнер(ы) |
| `down` | контейнеры + сеть compose (образы **не** трогает) |
| `down -v` | как `down` + named volumes |

---

## Удаление образов

```bash
docker rmi IMAGE:TAG                # по имени:тегу
docker rmi IMAGE_ID                 # по ID
docker rmi -f IMAGE:TAG             # принудительно
```

Пример (образ front-ui для verification-center / antifraud):

```bash
docker rmi dhub.infng.net/admin-ui/dev:latest
```

### Если `image is being used`

Образ привязан к контейнеру (даже stopped). Сначала контейнер:

```bash
docker ps -a | grep admin-ui
docker rm -f verification-center-front-ui-1
docker rmi dhub.infng.net/admin-ui/dev:latest
```

### Массовая очистка

```bash
docker container prune              # все stopped-контейнеры
docker image prune                  # dangling (<none>)
docker image prune -a               # все образы без контейнеров (осторожно)
docker volume prune
docker system prune -a              # всё неиспользуемое (осторожно!)
```

**Dangling** — образы с тегом `<none>`, остались после пересборки.

---

## `docker compose build` → «No services to build»

Compose собирает **только** сервисы с секцией `build:` в `docker-compose.yml`.

```yaml
front-ui:
  image: dhub.infng.net/admin-ui/dev:latest   # только image — pull, не build
```

```bash
docker compose build front-ui       # No services to build — нормально
docker compose pull front-ui        # скачать из registry
docker compose up -d front-ui       # up сам попробует pull, если образа нет локально
```

Сервисы **с** `build:` (пример verification-center):

```bash
docker compose build php-verification-center nginx-verification-center
```

---

## Ошибка: `manifest unknown` при `up` / `pull`

```
manifest for dhub.infng.net/admin-ui/dev:latest not found: manifest unknown
```

**Причина:** тега `:latest` (или другого указанного) **нет в registry**, а локально образа тоже нет.

| Ситуация | Поведение |
|----------|-----------|
| Образ есть локально | `compose up` работает без pull |
| Образа нет, в registry тоже нет | ошибка `manifest unknown` |
| CI публикует другие теги (`antifraud-1.1`, …) | `:latest` может не существовать |

**Решение для dev:** собрать образ локально и дать тот же тег, что в `docker-compose.yml`.

---

## admin-ui — локальная сборка dev-образа

Общий фронт: репозиторий `~/PhpstormProjects/admin-ui`.  
В compose (antifraud, verification-center) обычно:

```yaml
front-ui:
  image: dhub.infng.net/admin-ui/dev:latest
  ports:
    - "5175:5173"    # хост:контейнер — внутри Vite на 5173
  environment:
    - VITE_API_BASE_URL=/api/v1/verification-center/
    - VITE_API_PROXY_TARGET=http://nginx-verification-center
    - VITE_API_MODE=real
```

### Какая ветка admin-ui

`docker build` копирует **текущие файлы на диске** (`COPY . .`), git внутри не участвует.

Правило из CI бэкендов: ветка admin-ui **совпадает по имени** с веткой бэкенда (`branch: $CI_COMMIT_REF_NAME`).

| Бэкенд | Ветка бэкенда | Ветка admin-ui перед build |
|--------|---------------|----------------------------|
| antifraud | `features/default/roma-dev-ua` | `features/default/roma-dev-ua` |
| verification-center | `master` | `master` (или та, где лежит нужный UI) |

```bash
cd ~/PhpstormProjects/admin-ui
git checkout features/default/roma-dev-ua   # пример для antifraud
git status
```

### Команда сборки

Использовать **`.ci/node24.dockerfile`**, target **`dev`** (Vite dev-server), **не** корневой `Dockerfile` (prod + nginx:80).

```bash
cd ~/PhpstormProjects/admin-ui

docker build \
  -f .ci/node24.dockerfile \
  --target dev \
  -t dhub.infng.net/admin-ui/dev:latest \
  .
```

| Часть команды | Зачем |
|---------------|--------|
| `-f .ci/node24.dockerfile` | dev-Dockerfile (npm install + `npm run dev`) |
| `--target dev` | не собирать prod-стадию `builder` |
| `-t dhub.infng.net/admin-ui/dev:latest` | имя как в `docker-compose.yml` |
| `.` | контекст = корень admin-ui |

Запуск в проекте бэкенда:

```bash
cd ~/PhpstormProjects/verification-center
docker compose up -d front-ui
```

Проверка: `http://localhost:5175` (порт смотри в compose).

### Альтернатива без Docker для фронта

```bash
cd ~/PhpstormProjects/admin-ui
npm install
npm run dev
```

В `.env.local` — `VITE_API_PROXY_TARGET=http://localhost:8094` (порт nginx бэкенда на хосте).

---

## verification-center — порядок сборки php → nginx

`nginx.dockerfile` в первой стадии делает `FROM $php_image` и копирует `/app/public` из **уже собранного** php-образа:

```dockerfile
ARG php_image
FROM $php_image AS php
...
COPY --from=php /app/public /app/public
```

`php_image` = `docker.local/temp/php-verification-center` — **локальный тег**, не registry.

Если `docker compose build` гоняет php и nginx **параллельно**, nginx может стартовать раньше php → ошибка:

```
lookup docker.local: no such host
failed to resolve docker.local/temp/php-verification-center
```

**Правильно — сначала php, потом всё остальное:**

```bash
cd ~/PhpstormProjects/verification-center

docker compose build php-verification-center
docker compose build nginx-verification-center
docker compose up -d
```

Или одной цепочкой:

```bash
docker compose build php-verification-center && docker compose up -d --build
```

---

## Проверка образа в registry (опционально)

```bash
docker manifest inspect dhub.infng.net/admin-ui/dev:latest
# no such manifest — тега в registry нет
```

Локально образ может быть, даже если в registry его нет (собран вручную или старый pull).

---

## Шпаргалка «с нуля front-ui для verification-center»

```bash
# 1. Ветка admin-ui под бэкенд
cd ~/PhpstormProjects/admin-ui
git checkout master
git pull

# 2. Собрать dev-образ
docker build -f .ci/node24.dockerfile --target dev -t dhub.infng.net/admin-ui/dev:latest .

# 3. Поднять стек
cd ~/PhpstormProjects/verification-center
docker compose build php-verification-center
docker compose up -d

# 4. Проверить
docker compose ps
docker compose logs -f front-ui
```

---

## Связанные файлы

- [docker-basics.md](docker-basics.md) — `docker run`, volumes, базовый `rmi`
- [docker-compose.md](docker-compose.md) — `up`, `exec`, `logs`, override
- [../repositories/projects-and-paths.md](../repositories/projects-and-paths.md) — пути к репозиториям
