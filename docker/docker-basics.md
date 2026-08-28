# Docker — основы (без compose)

> Для **мульти-сервисных** проектов (PHP + Postgres + Redis + …) почти всегда используй [docker-compose.md](docker-compose.md).  
> Этот файл — когда один контейнер или нужно понять базовые команды.

---

## Термины

| Термин | Что это |
|--------|---------|
| **Image** | Шаблон (read-only): PHP 8.2, nginx, postgres:15 |
| **Container** | Запущенный экземпляр образа |
| **Volume** | Постоянные данные (БД, uploads) |
| **Port mapping** | `8080:80` — хост:контейнер |
| **Network** | Связь контейнеров между собой |

---

## Проверка установки

```bash
docker --version
docker compose version          # плагин v2 (рекомендуется)
# старый вариант: docker-compose --version
```

---

## Образы

```bash
# Список образов локально
docker images
docker image ls

# Скачать образ с Docker Hub
docker pull postgres:15-alpine
docker pull nginx:alpine

# Удалить образ
docker rmi image:tag
docker image prune                 # неиспользуемые
```

---

## Контейнеры — жизненный цикл

```bash
# Запуск в foreground (терминал занят, логи в консоль)
docker run --rm -it nginx:alpine sh

# Запуск в фоне
docker run -d --name my-nginx -p 8080:80 nginx:alpine

# Список
docker ps                         # только запущенные
docker ps -a                      # все (включая stopped)

# Остановить / удалить
docker stop my-nginx
docker start my-nginx
docker rm my-nginx
docker rm -f my-nginx             # принудительно (если running)

# Логи
docker logs my-nginx
docker logs -f my-nginx           # follow (как tail -f)
docker logs --tail 100 my-nginx

# Зайти внутрь контейнера (shell)
docker exec -it my-nginx sh
docker exec -it my-nginx bash     # если есть bash

# Выполнить одну команду без входа
docker exec my-nginx ls -la /var/www
```

| Флаг `docker run` | Значение |
|-------------------|----------|
| `-d` | detached (фон) |
| `-it` | интерактив + TTY (shell) |
| `--rm` | удалить контейнер после stop |
| `--name` | имя контейнера |
| `-p 8080:80` | проброс порта |
| `-v /host:/container` | volume mount |
| `-e KEY=val` | env переменная |
| `--network` | подключить к сети |

---

## Volumes (данные)

```bash
# Список
docker volume ls

# Создать
docker volume create mydata

# При run
docker run -d -v mydata:/var/lib/postgresql/data postgres:15

# Bind mount (папка с хоста)
docker run -d -v $(pwd):/app -w /app php:8.2-cli php -v

# Удалить неиспользуемые
docker volume prune
```

**Bind mount** — код с Mac/Linux в контейнере (dev).  
**Named volume** — данные БД, лучше для prod.

---

## Сети

```bash
docker network ls
docker network create mynet
docker run -d --network mynet --name app myimage
```

В compose сети создаются автоматически.

---

## Сборка своего образа (Dockerfile)

```bash
# В папке с Dockerfile
docker build -t myapp:dev .
docker build -t myapp:dev -f docker/Dockerfile .

# Запуск собранного
docker run -d -p 9000:9000 --name myapp myapp:dev
```

```dockerfile
# Минимальный пример Dockerfile
FROM php:8.2-fpm
WORKDIR /app
COPY . /app
RUN composer install --no-dev
```

---

## Очистка (когда место кончилось)

> Подробнее: удаление конкретного сервиса/образа, `compose rm`, admin-ui, `manifest unknown` → [images-containers-cleanup-and-build.md](images-containers-cleanup-and-build.md)

```bash
docker system df                  # сколько занято
docker container prune            # stopped контейнеры
docker image prune -a             # неиспользуемые образы (осторожно)
docker volume prune
docker system prune -a            # всё неиспользуемое (осторожно!)
```

---

## Типичные проблемы

| Симптом | Что проверить |
|---------|----------------|
| `port is already allocated` | `lsof -i :8080` или сменить порт в `-p` |
| `Cannot connect to Docker daemon` | Docker Desktop не запущен (Mac) |
| Изменения кода не видны | bind mount `-v $(pwd):/app` |
| БД пустая после restart | нет volume для data dir |
