# kubectl — поды: логи, exec, port-forward, копирование

Ежедневная работа: посмотреть логи, зайти внутрь, пробросить порт, вытащить файл.

---

## Найти под

```bash
kubectl get pods -n common-stage
kubectl get pods -A | grep antifraud
kubectl get pods -l app=antifraud-service -n common-stage
```

Имя пода деплоймента меняется при каждом рестарте (`antifraud-service-7d9f8b6c4-xk2mp`).
Не хардкодь его в скриптах — бери через label:

```bash
POD=$(kubectl get pod -n common-stage -l app=antifraud-service -o jsonpath='{.items[0].metadata.name}')
echo "$POD"
```

---

## Логи

```bash
kubectl logs <pod>
kubectl logs <pod> -n common-stage

kubectl logs -f <pod>                  # follow (tail -f)
kubectl logs --tail=200 <pod>          # последние 200 строк
kubectl logs --since=15m <pod>         # за последние 15 минут
kubectl logs --since=1h <pod>
kubectl logs --since-time=2026-08-27T09:00:00Z <pod>
kubectl logs --timestamps <pod>        # добавить время к каждой строке
```

### Логи упавшего/перезапущенного контейнера

Самое важное при `CrashLoopBackOff` — логи **предыдущего** запуска:

```bash
kubectl logs --previous <pod>
kubectl logs -p <pod> -c <container>
```

### Несколько контейнеров в поде

```bash
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].name}'   # какие есть

kubectl logs <pod> -c php-fpm
kubectl logs <pod> --all-containers=true
kubectl logs <pod> --all-containers --prefix        # префикс с именем контейнера
```

### Логи со всех подов сервиса сразу

```bash
# по label — kubectl сам соберёт со всех подов
kubectl logs -l app=antifraud-service -n common-stage --tail=100 --prefix

# следить за всеми
kubectl logs -f -l app=antifraud-service -n common-stage --max-log-requests=10

# логи деплоймента (возьмёт под из него)
kubectl logs deploy/antifraud-service
kubectl logs sts/kafka
kubectl logs job/migration
```

`stern` удобнее для многоподовых логов:

```bash
stern antifraud -n common-stage
stern antifraud -n common-stage --since 10m
stern '.*' -n common-stage --container php
```

### Фильтрация

```bash
kubectl logs --tail=2000 <pod> | grep -i error
kubectl logs --tail=2000 <pod> | grep -E 'ERROR|CRITICAL|Exception'
kubectl logs -f <pod> | grep --line-buffered 'alert_incident'

# JSON-логи через jq
kubectl logs --tail=500 <pod> | jq -r 'select(.level=="error") | .message'

# сохранить в файл для разбора
kubectl logs --since=2h <pod> > /tmp/af.log
```

---

## `exec` — зайти внутрь пода

```bash
# интерактивный shell
kubectl exec -it <pod> -n common-stage -- bash
kubectl exec -it <pod> -n common-stage -- sh      # если bash нет (alpine)

# конкретный контейнер
kubectl exec -it <pod> -c php-fpm -- bash

# через deployment (kubectl сам выберет под)
kubectl exec -it deploy/antifraud-service -- bash
```

Одна команда без входа внутрь:

```bash
kubectl exec <pod> -- ls -la /app
kubectl exec <pod> -- php bin/console debug:router
kubectl exec <pod> -- env | sort
kubectl exec <pod> -- cat /etc/hosts
```

**`--` обязательно** перед командой — иначе kubectl попытается разобрать её флаги как свои.

Флаги в команде внутри пода:

```bash
# ПЛОХО: -n уйдёт в kubectl
kubectl exec <pod> -- grep -n foo file

# норм, если после -- : всё после -- уходит в контейнер
kubectl exec <pod> -- grep -n foo /app/file.txt
```

### Типовые команды внутри пода приложения

```bash
kubectl exec -it deploy/antifraud-service -- php bin/console list
kubectl exec -it deploy/antifraud-service -- php bin/console debug:config
kubectl exec -it deploy/antifraud-service -- php -i | grep memory_limit
kubectl exec -it deploy/antifraud-service -- composer show
```

---

## `port-forward` — сервис на localhost

Пробрасывает порт пода/сервиса на твой Mac. Работает, пока команда запущена.

```bash
# под
kubectl port-forward pod/<pod> 8080:80

# сервис (устойчивее — переживает рестарт пода не всегда, но выбирает под сам)
kubectl port-forward svc/antifraud-service 8080:80

# deployment / statefulset
kubectl port-forward deploy/antifraud-service 8080:80
kubectl port-forward sts/postgres 5433:5432
```

Формат: `ЛОКАЛЬНЫЙ:УДАЛЁННЫЙ`.

```bash
# Postgres в кластере → локальный psql
kubectl port-forward -n common-stage svc/postgres 5433:5432
psql -h 127.0.0.1 -p 5433 -U postgres -d antifraud_service

# RabbitMQ management UI → http://localhost:15672
kubectl port-forward -n common-stage svc/rabbitmq 15672:15672

# Kafka
kubectl port-forward -n common-stage svc/kafka-bootstrap-lb 9092:9092

# Redis
kubectl port-forward -n common-stage svc/redis 6379:6379
```

Полезные флаги:

```bash
kubectl port-forward svc/postgres 5433:5432 --address 0.0.0.0   # доступно другим в сети
kubectl port-forward svc/postgres :5432                          # локальный порт случайный
kubectl port-forward svc/postgres 5433:5432 &                    # в фоне
```

Если порт занят: `bind: address already in use` — возьми другой локальный порт или найди процесс:

```bash
lsof -i :5433
kill <pid>
```

---

## `cp` — файлы туда-обратно

```bash
# из пода на Mac
kubectl cp common-stage/<pod>:/app/var/log/prod.log ./prod.log

# на Mac → в под
kubectl cp ./fix.sql common-stage/<pod>:/tmp/fix.sql

# конкретный контейнер
kubectl cp <pod>:/app/file.txt ./file.txt -c php-fpm
```

`kubectl cp` требует `tar` внутри контейнера. Если его нет — через поток:

```bash
# вытащить
kubectl exec <pod> -- cat /app/var/log/prod.log > ./prod.log

# залить
kubectl exec -i <pod> -- sh -c 'cat > /tmp/fix.sql' < ./fix.sql

# большая папка в архив
kubectl exec <pod> -- tar cz -C /app var/log > logs.tar.gz
```

---

## Отладочные поды

### Одноразовый под с инструментами

Когда в контейнере приложения нет `curl`, `dig`, `psql`:

```bash
# сетевой busybox
kubectl run tmp-shell --rm -it --image=busybox:1.36 --restart=Never -- sh

# полноценный набор утилит (dig, curl, nc, tcpdump)
kubectl run tmp-net --rm -it --image=nicolaka/netshoot --restart=Never -- bash

# postgres-клиент
kubectl run tmp-psql --rm -it --image=postgres:17-alpine --restart=Never -- \
  psql -h postgres -U postgres -d antifraud_service
```

`--rm` удаляет под после выхода, `--restart=Never` создаёт Pod, а не Deployment.

### Проверки изнутри кластера

```bash
kubectl run tmp-net --rm -it --image=nicolaka/netshoot --restart=Never -- bash

# внутри:
nslookup postgres.common-stage.svc.cluster.local
curl -v http://antifraud-service/health
nc -zv kafka-bootstrap-lb 9092
```

### `kubectl debug` — подсадить контейнер в живой под

Не перезапускает под, видит его процессы и сеть (K8s 1.23+):

```bash
kubectl debug -it <pod> --image=busybox:1.36 --target=php-fpm
```

Копия пода с shell вместо основной команды (для CrashLoop, когда под не поднимается):

```bash
kubectl debug <pod> -it --copy-to=<pod>-debug --container=php-fpm -- sh
kubectl delete pod <pod>-debug     # не забыть убрать
```

Отладка ноды:

```bash
kubectl debug node/<node> -it --image=busybox
```

---

## Удаление и рестарт пода

Под, управляемый deployment/statefulset, после удаления пересоздастся — это и есть «рестарт»:

```bash
kubectl delete pod <pod>
kubectl delete pod -l app=antifraud-service       # все поды сервиса
kubectl delete pod <pod> --grace-period=0 --force  # зависший Terminating (крайняя мера)
```

Правильный рестарт всего деплоймента — см. [kubectl-workloads.md](kubectl-workloads.md):

```bash
kubectl rollout restart deploy/antifraud-service
```

---

## Что реально запущено в поде

```bash
# команда и аргументы
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].command}'
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].args}'

# образ
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].image}'

# переменные окружения (как их видит процесс)
kubectl exec <pod> -- env | sort

# процессы
kubectl exec <pod> -- ps aux

# диск
kubectl exec <pod> -- df -h
```

---

## См. также

- [kubectl-basics.md](kubectl-basics.md) — контексты, get, describe
- [kubectl-troubleshooting.md](kubectl-troubleshooting.md) — разбор статусов и ошибок
- [kafka.md](kafka.md) / [rabbitmq.md](rabbitmq.md) / [postgres-in-k8s.md](postgres-in-k8s.md)
