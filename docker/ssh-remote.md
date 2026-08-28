# SSH — удалённый доступ к серверу

Подключение к **Linux-серверу** (stage, prod, VM), работа с Docker и БД на удалённой машине.

---

## Базовое подключение

```bash
# Логин по паролю
ssh user@hostname
ssh user@192.168.1.10
ssh -p 2222 user@host          # нестандартный порт SSH

# Выйти
exit
# или Ctrl+D
```

---

## SSH-ключ (без пароля каждый раз)

### Создать ключ (один раз на Mac)

```bash
ssh-keygen -t ed25519 -C "your@email.com"
# Enter → ~/.ssh/id_ed25519
# passphrase — по желанию
```

### Скопировать ключ на сервер

```bash
ssh-copy-id user@hostname
# или вручную: содержимое ~/.ssh/id_ed25519.pub → сервер ~/.ssh/authorized_keys
```

### Подключиться по ключу

```bash
ssh user@hostname
```

---

## Config `~/.ssh/config` — алиасы

Удобно не помнить IP и пользователя.

```bash
nano ~/.ssh/config
```

```
Host stage
    HostName kube01-ams5.stage.example.com
    User deploy
    Port 22
    IdentityFile ~/.ssh/id_ed25519

Host prod-db
    HostName 10.0.0.5
    User admin
    LocalForward 5433 localhost:5432
```

```bash
ssh stage                       # как ssh deploy@kube01-...
```

Права на файл:
```bash
chmod 600 ~/.ssh/config
```

---

## Полезные флаги SSH

```bash
ssh -v user@host               # verbose — отладка
ssh -o ConnectTimeout=10 user@host
ssh -t user@host 'docker ps'   # выполнить команду на сервере
```

---

## Копирование файлов

### `scp` — один файл / папка

```bash
# На сервер
scp localfile.txt user@host:/remote/path/

# С сервера
scp user@host:/remote/file.txt ./

# Папка рекурсивно
scp -r ./dist user@host:/var/www/app/
```

### `rsync` — синхронизация (лучше для деплоя)

```bash
rsync -avz --progress ./public/ user@host:/var/www/app/public/
rsync -avz --exclude node_modules --exclude .git ./ user@host:/app/
```

| Флаг | Значение |
|------|----------|
| `-a` | archive (права, время) |
| `-v` | verbose |
| `-z` | сжатие |
| `--progress` | прогресс |
| `--exclude` | пропустить папки |

---

## Туннель — доступ к порту на сервере (localhost)

### Local forward (самый частый)

**Смысл:** на Mac открываешь `localhost:5433` → попадаешь в Postgres **на сервере** `localhost:5432`.

```bash
ssh -L 5433:localhost:5432 user@host
# держи сессию открытой

# в другом терминале на Mac:
psql -h 127.0.0.1 -p 5433 -U user -d dbname
```

Формат: `-L [local_ip:]local_port:remote_host:remote_port`

```bash
# БД на сервере слушает 5432
ssh -L 5433:127.0.0.1:5432 user@stage

# Docker на сервере: контейнер проброшен на 127.0.0.1:5432 сервера
ssh -L 5433:127.0.0.1:5432 user@stage

# Adminer / web на сервере порт 8080
ssh -L 8080:127.0.0.1:8080 user@stage
# открыть в браузере Mac: http://localhost:8080
```

### В фоне

```bash
ssh -f -N -L 5433:127.0.0.1:5432 user@host
# -f фон, -N не выполнять shell
```

Закрыть: найти процесс `ps aux | grep ssh` или `kill` PID.

### В `~/.ssh/config`

```
Host stage-db
    HostName stage.example.com
    User deploy
    LocalForward 5433 127.0.0.1:5432
```

```bash
ssh stage-db
```

---

## Docker на **удалённом** сервере

### Зайти на сервер и работать с compose

```bash
ssh user@stage
cd /var/www/project
docker compose ps
docker compose logs -f php
docker compose exec php bash
```

### Docker с **локального** Mac (через SSH)

Docker Desktop может использовать remote context — реже.  
Обычно: **SSH на сервер** → там `docker compose`.

```bash
ssh user@stage 'cd /app && docker compose ps'
```

### Просмотр логов без интерактивного shell

```bash
ssh user@stage 'docker compose -f /path/docker-compose.yml logs --tail 100 php'
```

---

## SSH + kubectl (если kubeconfig на сервере)

Иногда kubeconfig только на jump-host:

```bash
ssh user@jump-host
kubectl get ns
```

Или туннель к API (зависит от setup).

---

## `tmux` / `screen` на сервере

Долгие команды не оборвутся при разрыве SSH.

```bash
ssh user@host
tmux new -s work
# ... docker compose up ...
# Ctrl+B, D — от detach

tmux attach -t work
```

---

## Безопасность — кратко

- Ключи: `chmod 600 ~/.ssh/id_ed25519`
- Не коммитить приватные ключи и `.env` с паролями
- На сервере: `~/.ssh/authorized_keys` только нужные ключи
- Prod: по возможности VPN/bastion, не открывать БД в интернет

---

## Типичные проблемы

| Ошибка | Решение |
|--------|---------|
| `Permission denied (publickey)` | ключ не на сервере / wrong user / `ssh-add` |
| `Connection refused` | неверный порт / firewall / сервер down |
| `Host key verification failed` | сменился сервер — правка `~/.ssh/known_hosts` |
| Туннель не работает | сервис слушает `127.0.0.1` на сервере? SSH сессия жива? |
| `Too open permissions` на key | `chmod 600` на ключ и config |

```bash
# Добавить ключ в agent (Mac)
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

---

## Связка: локальная разработка ↔ stage

1. Код — локально в PhpStorm.
2. БД stage — через туннель:
   ```bash
   ssh -L 5433:127.0.0.1:5432 user@stage
   ```
3. В `.env.local`: `DATABASE_URL=...@127.0.0.1:5433/...`
4. Логи приложения на stage:
   ```bash
   ssh user@stage 'docker compose logs -f --tail 200 php'`
   ```
