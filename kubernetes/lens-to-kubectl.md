# Lens → kubectl: что я кликал → что печатать

Перевод привычных действий из Lens в команды. Lens ничего волшебного не делает —
он вызывает тот же API, что и `kubectl`.

Дальше везде подразумевается `-n <namespace>`; чтобы не писать каждый раз:

```bash
kubectl config set-context --current --namespace=common-stage
```

---

## Навигация

| В Lens | В терминале |
|--------|-------------|
| Выбрать кластер в списке слева | `kubectl config use-context netgame-stage-ams5` |
| Дропдаун Namespace вверху | `kubens common-stage` или `kubectl config set-context --current --namespace=common-stage` |
| Cluster → Overview | `kubectl get nodes` + `kubectl top nodes` |
| Cluster → Nodes | `kubectl get nodes -o wide` |
| Workloads → Overview | `kubectl get all` |
| Workloads → Pods | `kubectl get pods -o wide` |
| Workloads → Deployments | `kubectl get deploy` |
| Workloads → StatefulSets | `kubectl get sts` |
| Workloads → Jobs / CronJobs | `kubectl get jobs` / `kubectl get cj` |
| Config → ConfigMaps | `kubectl get cm` |
| Config → Secrets | `kubectl get secrets` |
| Network → Services | `kubectl get svc` |
| Network → Ingresses | `kubectl get ing` |
| Storage → PVC | `kubectl get pvc` |
| Events | `kubectl get events --sort-by=.lastTimestamp` |
| Поиск по имени в списке | `kubectl get pods -A \| grep kafka` |

---

## Работа с подом

| В Lens | В терминале |
|--------|-------------|
| Клик на под → правая панель | `kubectl describe pod <pod>` |
| Вкладка **Logs** | `kubectl logs <pod>` |
| Logs с включённым «Follow» | `kubectl logs -f <pod>` |
| Logs → «Show previous terminated container» | `kubectl logs --previous <pod>` |
| Logs → выбор контейнера в дропдауне | `kubectl logs <pod> -c php-fpm` |
| Logs → «Show timestamps» | `kubectl logs --timestamps <pod>` |
| Logs → поле поиска | `kubectl logs <pod> \| grep -i error` |
| Logs → Download | `kubectl logs <pod> > pod.log` |
| Кнопка **Shell** (иконка терминала) | `kubectl exec -it <pod> -- bash` |
| Shell в конкретный контейнер | `kubectl exec -it <pod> -c php-fpm -- bash` |
| Иконка **Edit** (карандаш) | `kubectl edit pod <pod>` |
| Меню «⋮» → **Delete** | `kubectl delete pod <pod>` |
| Вкладка **Events** у пода | `kubectl get events --field-selector involvedObject.name=<pod>` |
| Просмотр YAML справа | `kubectl get pod <pod> -o yaml` |

---

## Deployment / StatefulSet

| В Lens | В терминале |
|--------|-------------|
| «⋮» → **Restart** | `kubectl rollout restart deploy/antifraud-service` |
| Слайдер / поле **Scale** | `kubectl scale deploy/antifraud-service --replicas=3` |
| Поставить replicas = 0 | `kubectl scale deploy/antifraud-service --replicas=0` |
| Смотреть ход выкатки | `kubectl rollout status deploy/antifraud-service` |
| ReplicaSets в деталях деплоймента | `kubectl get rs -l app=antifraud-service` |
| Откатить на прошлую версию | `kubectl rollout undo deploy/antifraud-service` |
| Поменять image в YAML-редакторе | `kubectl set image deploy/antifraud-service php=registry/php:1.2.3` |
| Список подов деплоймента | `kubectl get pods -l app=antifraud-service` |
| Логи всех подов деплоймента | `kubectl logs -f deploy/antifraud-service --all-containers --prefix` |

---

## Port forwarding

| В Lens | В терминале |
|--------|-------------|
| Кнопка **Forward** у порта сервиса | `kubectl port-forward svc/postgres 5433:5432` |
| Forward у пода | `kubectl port-forward pod/<pod> 8080:8080` |
| Список активных форвардов | процессы: `ps aux \| grep port-forward` |
| Остановить форвард | `Ctrl+C` (или `kill <pid>`) |

Lens держит форварды в фоне, `kubectl` — пока открыт терминал. Для фона:

```bash
kubectl port-forward svc/postgres 5433:5432 > /dev/null 2>&1 &
```

---

## Secrets

| В Lens | В терминале |
|--------|-------------|
| Клик на «глаз» у значения secret | `kubectl get secret app-secrets -o jsonpath='{.data.KEY}' \| base64 -d` |
| Показать все значения | `kubectl get secret app-secrets -o jsonpath='{.data}' \| jq -r 'to_entries[] \| "\(.key)=\(.value \| @base64d)"'` |
| Редактировать secret | `kubectl edit secret app-secrets` |

---

## ConfigMaps

| В Lens | В терминале |
|--------|-------------|
| Открыть ConfigMap | `kubectl get cm app-config -o yaml` |
| Посмотреть одно значение | `kubectl get cm app-config -o jsonpath='{.data.KEY}'` |
| Отредактировать и сохранить | `kubectl edit cm app-config` |
| (Lens не напомнит) — применить изменения | `kubectl rollout restart deploy/antifraud-service` |

---

## Чего в Lens нет, а в CLI есть

Ради этого и стоит переходить:

```bash
# логи со всех подов сервиса в один поток
stern antifraud -n common-stage --since 10m

# логи в pipeline: посчитать ошибки по типам
kubectl logs --since=1h deploy/antifraud-service \
  | grep -oE 'Exception: [A-Za-z]+' | sort | uniq -c | sort -rn

# выполнить одно и то же в нескольких подах
for p in $(kubectl get pods -l app=antifraud-service -o name); do
  echo "== $p"; kubectl exec "$p" -- php -r 'echo PHP_VERSION;'
done

# что изменится перед применением манифеста
kubectl diff -f deployment.yaml

# подсадить debug-контейнер в живой под
kubectl debug -it <pod> --image=nicolaka/netshoot --target=php

# запустить CronJob прямо сейчас со всем его окружением
kubectl create job --from=cronjob/alerts-archive-overdue manual-$(date +%s)

# скопировать файл из пода
kubectl cp common-stage/<pod>:/app/var/log/prod.log ./prod.log

# массовые операции
kubectl delete pod -l app=antifraud-service

# сравнить конфиг двух окружений
diff <(kubectl get cm app-config -n common-stage -o yaml) \
     <(kubectl get cm app-config -n common-prod  -o yaml)
```

---

## k9s — если хочется TUI вместо кликов

Промежуточный вариант между Lens и голым kubectl, работает в терминале:

```bash
brew install k9s
k9s -n common-stage
```

Основные клавиши:

| Клавиша | Действие |
|---------|----------|
| `:pods`, `:deploy`, `:svc`, `:secret` | перейти к типу ресурса |
| `/` | фильтр по имени |
| `l` | логи |
| `p` | логи предыдущего контейнера |
| `s` | shell в под |
| `d` | describe |
| `y` | YAML |
| `e` | edit |
| `Ctrl+D` | удалить |
| `Shift+F` | port-forward |
| `:ctx` | сменить кластер |
| `:ns` | сменить namespace |
| `Esc` / `q` | назад / выход |

---

## См. также

- [kubectl-basics.md](kubectl-basics.md)
- [kubectl-pods-logs-exec.md](kubectl-pods-logs-exec.md)
- [kluster-lens-kubeconfig.md](kluster-lens-kubeconfig.md) — настройка Lens и kubeconfig
