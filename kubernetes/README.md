# Kubernetes — шпаргалки

| Файл | Тема |
|------|------|
| [kubectl-basics.md](kubectl-basics.md) | Контексты, namespace, `get`/`describe`, селекторы, jsonpath, алиасы |
| [kubectl-pods-logs-exec.md](kubectl-pods-logs-exec.md) | Логи, `exec`, `port-forward`, `cp`, debug-поды |
| [kubectl-workloads.md](kubectl-workloads.md) | Deployment, `rollout restart`, scale, Job/CronJob, Service |
| [kubectl-config-secrets.md](kubectl-config-secrets.md) | ConfigMap, Secret (base64), переменные окружения |
| [kubectl-troubleshooting.md](kubectl-troubleshooting.md) | CrashLoopBackOff, OOMKilled, Pending, сеть, чеклист «сервис лёг» |
| [lens-to-kubectl.md](lens-to-kubectl.md) | **Что я кликал в Lens → какая команда**, плюс k9s |
| [kluster-lens-kubeconfig.md](kluster-lens-kubeconfig.md) | `kluster`, kubeconfig, CA-сертификат, krew, настройка Lens |
| [kafka.md](kafka.md) | Топики, консьюмеры, consumer groups, offsets |
| [rabbitmq.md](rabbitmq.md) | Очереди, vhost, `purge_queue`, management API |
| [postgres-in-k8s.md](postgres-in-k8s.md) | psql в поде, port-forward, дампы из кластера |

---

## Установка

```bash
brew install kubectl kubectx stern k9s
source <(kubectl completion zsh)     # в ~/.zshrc
alias k=kubectl
```

---

## Ежедневный минимум

```bash
kubectl config current-context                  # где я
kubectl config use-context netgame-stage-ams5   # переключить кластер
kubens common-stage                             # переключить namespace

kubectl get pods                                # список
kubectl get pods -A | grep antifraud            # найти под
kubectl describe pod <pod>                      # детали + Events
kubectl logs -f <pod>                           # логи
kubectl logs --previous <pod>                   # логи упавшего
kubectl exec -it <pod> -- bash                  # внутрь
kubectl port-forward svc/postgres 5433:5432     # порт на localhost
kubectl rollout restart deploy/<name>           # перезапустить сервис
```

---

## Три правила, на которых спотыкаются

1. **Namespace.** Без `-n` смотришь в `default` и «ничего не находишь». Поставь дефолтный
   через `kubens` или `kubectl config set-context --current --namespace=...`.
2. **Контекст.** Перед любой destructive-командой — `kubectl config current-context`.
   Легко случайно оказаться в prod.
3. **`--` в `exec`.** Всё после `--` уходит в контейнер. Без него флаги съест kubectl.

---

## Работа с сервисами в подах

| Что нужно | Куда |
|-----------|------|
| Прочитать/удалить/создать топик Kafka | [kafka.md](kafka.md) |
| Почистить очередь RabbitMQ | [rabbitmq.md](rabbitmq.md) |
| Зайти в Postgres, снять дамп | [postgres-in-k8s.md](postgres-in-k8s.md) |
| Понять, почему под не поднимается | [kubectl-troubleshooting.md](kubectl-troubleshooting.md) |

---

## См. также

- [../docker/](../docker/) — то же самое, но локально в Compose
- [../postgres/](../postgres/) — psql и SQL без привязки к кластеру
- [../symfony/messenger.md](../symfony/messenger.md) — Messenger поверх Kafka/Rabbit
- [../cron/app-differences.md](../cron/app-differences.md) — CronJob antifraud vs классический cron skg
