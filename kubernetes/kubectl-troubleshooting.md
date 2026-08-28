# kubectl — отладка: статусы, ошибки, что смотреть

Порядок действий почти всегда один и тот же:

```bash
kubectl get pods -n common-stage          # 1. какой статус
kubectl describe pod <pod>                # 2. Events внизу вывода
kubectl logs <pod> --previous             # 3. что писал перед падением
```

---

## Статусы пода и что они значат

| STATUS | Причина | Куда смотреть |
|--------|---------|---------------|
| `Running` | работает | если ещё и `READY 0/1` — не проходит readiness probe |
| `Pending` | под не назначен на ноду | `describe` → Events: нет ресурсов, nodeSelector, PVC не привязан |
| `ContainerCreating` | тянет образ / монтирует volume | если >2 мин — `describe` → Events |
| `ImagePullBackOff` / `ErrImagePull` | нет образа или нет доступа к registry | тег, `imagePullSecrets` |
| `CrashLoopBackOff` | стартует и падает по кругу | `logs --previous` |
| `Error` | контейнер завершился с ненулевым кодом | `logs --previous` |
| `OOMKilled` | превысил `resources.limits.memory` | поднять лимит / искать утечку |
| `Completed` | нормально для Job, ненормально для Deployment | процесс не должен завершаться |
| `Terminating` (надолго) | не отпускает finalizer или graceful shutdown | `--grace-period=0 --force` |
| `Evicted` | нода вытеснила под (нет диска/памяти) | `describe node` |
| `Init:0/2` | не прошли initContainers | `logs <pod> -c <init-container>` |

---

## `READY 0/1`, но статус `Running`

Контейнер жив, но readiness probe не проходит — трафик на под не идёт.

```bash
kubectl describe pod <pod> | grep -A5 -i readiness
kubectl get pod <pod> -o jsonpath='{.spec.containers[0].readinessProbe}' | jq

# проверить endpoint руками изнутри
kubectl exec <pod> -- curl -sS -o /dev/null -w '%{http_code}\n' localhost:8080/health
```

Частое: probe стучится не в тот порт/путь, или приложение стартует дольше,
чем `initialDelaySeconds`.

---

## CrashLoopBackOff — разбор

```bash
# 1. логи прошлого запуска — там и лежит ошибка
kubectl logs <pod> --previous
kubectl logs <pod> --previous -c php-fpm

# 2. код выхода и причина
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].lastState.terminated}' | jq
kubectl describe pod <pod> | grep -A10 'Last State'

# 3. сколько раз перезапускался
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].restartCount}'
```

Коды выхода:

| Exit code | Обычно значит |
|-----------|---------------|
| `0` | завершился штатно (для Deployment — ошибка конфигурации: процесс не демон) |
| `1` | необработанное исключение приложения |
| `137` | SIGKILL — чаще всего **OOMKilled** |
| `139` | segfault |
| `143` | SIGTERM — штатное завершение при выкатке |

Если под падает мгновенно и логов нет — подними копию с shell:

```bash
kubectl debug <pod> -it --copy-to=<pod>-dbg --container=php -- sh
# внутри руками запускаешь команду из спеки и смотришь ошибку
kubectl delete pod <pod>-dbg
```

---

## OOMKilled

```bash
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'
# → OOMKilled

# текущие лимиты
kubectl get pod <pod> -o jsonpath='{.spec.containers[0].resources}' | jq

# фактическое потребление
kubectl top pod <pod> --containers
```

Поднять лимит (временно, на stage):

```bash
kubectl set resources deploy/antifraud-service -c php --limits=memory=1Gi --requests=memory=512Mi
```

Для PHP отдельно проверь `memory_limit` — он может быть выше лимита контейнера:

```bash
kubectl exec <pod> -- php -i | grep memory_limit
```

---

## ImagePullBackOff

```bash
kubectl describe pod <pod> | grep -A5 Events

# какой тег запрашивается
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].image}'

# есть ли секрет для registry
kubectl get pod <pod> -o jsonpath='{.spec.imagePullSecrets}'
kubectl get secret regcred -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | jq
```

Типичные причины: опечатка в теге, образ не запушен в registry, `regcred` не в том namespace
(секреты не шарятся между namespace).

---

## Pending — под не шедулится

```bash
kubectl describe pod <pod> | grep -A15 Events
```

| Сообщение в Events | Причина |
|--------------------|---------|
| `Insufficient cpu` / `Insufficient memory` | нет свободных ресурсов на нодах |
| `node(s) had untolerated taint` | нужен toleration |
| `didn't match Pod's node affinity/selector` | `nodeSelector` не совпал |
| `pod has unbound immediate PersistentVolumeClaims` | PVC не привязался |
| `0/5 nodes are available` | смотри уточнение в той же строке |

```bash
kubectl get nodes
kubectl describe node <node> | grep -A10 'Allocated resources'
kubectl get pvc                            # STATUS должен быть Bound
```

---

## Сеть: сервис не отвечает

```bash
# 1. есть ли за сервисом поды
kubectl get endpoints <svc>
# пусто → селектор не совпал или поды не Ready

kubectl get svc <svc> -o jsonpath='{.spec.selector}' | jq
kubectl get pods --show-labels | grep <app>

# 2. DNS и доступность изнутри кластера
kubectl run tmp-net --rm -it --image=nicolaka/netshoot --restart=Never -- bash
  nslookup antifraud-service.common-stage.svc.cluster.local
  curl -v http://antifraud-service/health
  nc -zv postgres 5432

# 3. напрямую в под, минуя сервис
kubectl port-forward pod/<pod> 8080:8080
curl localhost:8080/health
```

Порядок «502 от ingress»: ingress → service → endpoints → pod readiness.
Ломается обычно на endpoints.

---

## Ingress не пускает

```bash
kubectl describe ing <ingress>
kubectl get ing -o wide                     # HOSTS, ADDRESS, PORTS

# логи контроллера
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=100
```

---

## Нода нездорова

```bash
kubectl get nodes
kubectl describe node <node>                # Conditions: MemoryPressure, DiskPressure
kubectl top nodes
kubectl get pods -A --field-selector spec.nodeName=<node>

# вывести поды с ноды перед обслуживанием
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>
```

---

## Что вообще ломается прямо сейчас

```bash
# все поды не в Running
kubectl get pods -A --field-selector status.phase!=Running

# лидеры по рестартам
kubectl get pods -A --sort-by=.status.containerStatuses[0].restartCount | tail -20

# все warning-события
kubectl get events -A --field-selector type=Warning --sort-by=.lastTimestamp | tail -40

# кто ест память
kubectl top pods -A --sort-by=memory | head -20
```

Одна команда для «покажи всё плохое»:

```bash
kubectl get pods -A --no-headers \
  | awk '$4!="Running" && $4!="Completed" {print} $5>5 {print}'
```

---

## API-запрос напрямую (когда kubectl мало)

```bash
kubectl proxy --port=8001 &
curl -s localhost:8001/api/v1/namespaces/common-stage/pods | jq '.items[].metadata.name'

# или через сам kubectl
kubectl get --raw /api/v1/namespaces/common-stage/pods | jq
kubectl get --raw /healthz
kubectl get --raw /metrics | head
```

---

## Отладка самого kubectl

```bash
kubectl get pods -v=6        # HTTP-запросы
kubectl get pods -v=8        # + тела запросов/ответов (много)
```

Полезно, когда непонятно, почему `Forbidden` или куда вообще идёт запрос.

---

## Чеклист «сервис лёг на stage»

```bash
kubectl config current-context                          # 1. точно тот кластер?
kubectl get pods -n common-stage | grep antifraud       # 2. статусы
kubectl describe pod <pod> | tail -30                   # 3. Events
kubectl logs <pod> --previous --tail=200                # 4. лог падения
kubectl get endpoints antifraud-service                 # 5. сервис видит поды?
kubectl rollout history deploy/antifraud-service        # 6. что недавно выкатили
kubectl rollout undo deploy/antifraud-service           # 7. откат, если релиз виноват
```

---

## См. также

- [kubectl-pods-logs-exec.md](kubectl-pods-logs-exec.md)
- [kubectl-workloads.md](kubectl-workloads.md)
