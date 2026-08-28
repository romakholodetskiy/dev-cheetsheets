# kubectl — workloads: deployment, rollout, scale, jobs

Под сам по себе почти никогда не создают руками. Его создаёт контроллер:

| Контроллер | Для чего | Имя пода |
|-----------|----------|----------|
| **Deployment** | stateless-приложения (php-fpm, nginx, API) | `name-<hash>-<rand>` |
| **StatefulSet** | stateful со стабильным именем и диском (postgres, kafka, rabbitmq) | `name-0`, `name-1` |
| **DaemonSet** | по одному поду на каждую ноду (агенты логов, метрик) | `name-<rand>` |
| **Job** | разовая задача до успешного завершения (миграция) | `name-<rand>` |
| **CronJob** | Job по расписанию | `name-<ts>-<rand>` |

Цепочка: `Deployment` → `ReplicaSet` → `Pod`.

---

## Просмотр

```bash
kubectl get deploy -n common-stage
kubectl get sts -n common-stage
kubectl get ds -A
kubectl get rs -n common-stage           # ReplicaSet'ы (история версий deployment)

kubectl describe deploy antifraud-service
kubectl get deploy antifraud-service -o yaml
```

Колонки `get deploy`:

```
NAME                READY   UP-TO-DATE   AVAILABLE   AGE
antifraud-service   3/3     3            3           14d
```

- `READY` — готовых / желаемых
- `UP-TO-DATE` — с новой версией шаблона
- `AVAILABLE` — прошли readiness и держатся `minReadySeconds`

Если `READY 2/3` долго — смотри поды и events.

---

## Rollout — выкатка и откат

```bash
kubectl rollout status deploy/antifraud-service          # ждать завершения выкатки
kubectl rollout status deploy/antifraud-service --timeout=120s
kubectl rollout history deploy/antifraud-service          # список ревизий
kubectl rollout history deploy/antifraud-service --revision=3
```

### Перезапуск (самая частая команда)

Мягкий rolling restart — поднимает новые поды, потом гасит старые. Без даунтайма:

```bash
kubectl rollout restart deploy/antifraud-service
kubectl rollout restart sts/kafka
kubectl rollout restart ds/fluent-bit
```

Нужен после смены ConfigMap/Secret — поды не перечитывают их сами (кроме смонтированных файлов, и то с задержкой).

### Откат

```bash
kubectl rollout undo deploy/antifraud-service              # на предыдущую ревизию
kubectl rollout undo deploy/antifraud-service --to-revision=3
```

### Пауза / продолжение

Чтобы накатить несколько изменений одной выкаткой:

```bash
kubectl rollout pause deploy/antifraud-service
kubectl set image deploy/antifraud-service php=registry/php:1.2.3
kubectl set resources deploy/antifraud-service -c php --limits=memory=1Gi
kubectl rollout resume deploy/antifraud-service
```

---

## Scale

```bash
kubectl scale deploy/antifraud-service --replicas=3
kubectl scale deploy/antifraud-service --replicas=0        # «выключить» сервис
kubectl scale sts/kafka --replicas=1

# только если сейчас именно 3 (защита от гонки)
kubectl scale deploy/antifraud-service --current-replicas=3 --replicas=5

# все deployment в namespace
kubectl scale deploy --all --replicas=0 -n common-stage
```

`--replicas=0` + `--replicas=N` — грубый способ полностью перезапустить сервис (с даунтаймом).
Обычно лучше `rollout restart`.

### HPA (автоскейлинг)

```bash
kubectl get hpa -n common-stage
kubectl describe hpa antifraud-service
```

Если HPA есть — ручной `scale` он вернёт обратно.

---

## Смена образа / переменных

```bash
kubectl set image deploy/antifraud-service php=dhub.infng.net/antifraud/php:1.5.2
kubectl set env deploy/antifraud-service APP_DEBUG=0
kubectl set env deploy/antifraud-service --from=configmap/app-config
kubectl set env deploy/antifraud-service APP_DEBUG-          # удалить переменную
kubectl set env deploy/antifraud-service --list              # показать текущие
```

В проектах с Helm/GitLab CI такие правки перетрутся при следующем деплое — годится
для быстрой проверки на stage, не для постоянных изменений.

---

## Редактирование ресурса

```bash
kubectl edit deploy antifraud-service        # откроет YAML в $EDITOR, применит при :wq
kubectl edit cm app-config
```

Точечно, без редактора:

```bash
kubectl patch deploy antifraud-service -p '{"spec":{"replicas":2}}'

kubectl patch deploy antifraud-service --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/image","value":"php:8.5"}]'
```

---

## Apply / delete из файла

```bash
kubectl apply -f deployment.yaml
kubectl apply -f ./k8s/                      # вся папка
kubectl apply -k ./overlays/stage            # kustomize
kubectl apply -f https://example.com/x.yaml

kubectl delete -f deployment.yaml
kubectl delete deploy antifraud-service
kubectl delete pod,svc -l app=antifraud-service
```

Перед apply полезно:

```bash
kubectl diff -f deployment.yaml              # что изменится
kubectl apply -f deployment.yaml --dry-run=server
```

---

## Jobs

Разовая задача — миграции, бэкфилл, импорт.

```bash
kubectl get jobs -n common-stage
kubectl describe job migration
kubectl logs job/migration
kubectl logs -f job/migration
kubectl delete job migration                 # удалит и его поды
```

### Запустить свою задачу

```bash
# простая
kubectl create job manual-migrate --image=dhub.infng.net/antifraud/php:1.5.2 \
  -- php bin/console doctrine:migrations:migrate --no-interaction

# из существующего CronJob (с его env, volumes, secrets — самый удобный вариант)
kubectl create job manual-run-1 --from=cronjob/alerts-archive-overdue
```

Второй вариант ценен тем, что не надо вручную повторять весь набор переменных и монтирований.

### Job зависла

```bash
kubectl get pods -l job-name=migration
kubectl logs -l job-name=migration --tail=200
kubectl describe job migration               # backoffLimit, Failed pods
```

---

## CronJobs

```bash
kubectl get cj -n common-stage
kubectl describe cj alerts-archive-overdue
kubectl get jobs -n common-stage --sort-by=.metadata.creationTimestamp   # история запусков

# приостановить / включить
kubectl patch cj alerts-archive-overdue -p '{"spec":{"suspend":true}}'
kubectl patch cj alerts-archive-overdue -p '{"spec":{"suspend":false}}'

# запустить прямо сейчас, не дожидаясь расписания
kubectl create job --from=cronjob/alerts-archive-overdue alerts-manual-$(date +%s)
```

Посмотреть расписание и команду:

```bash
kubectl get cj -o custom-columns=NAME:.metadata.name,SCHEDULE:.spec.schedule,SUSPEND:.spec.suspend,LAST:.status.lastScheduleTime
kubectl get cj alerts-archive-overdue -o jsonpath='{.spec.jobTemplate.spec.template.spec.containers[0].args}'
```

---

## Services и Ingress

```bash
kubectl get svc -n common-stage
kubectl get svc -o wide                      # + SELECTOR
kubectl describe svc antifraud-service
kubectl get endpoints antifraud-service      # какие поды реально за сервисом
kubectl get ing -n common-stage
kubectl describe ing antifraud-service
```

**`endpoints` пустой** = сервис ни на что не указывает: не совпадает селектор или поды не Ready.
Это причина №1 для «502 от ingress».

DNS внутри кластера:

```
<service>.<namespace>.svc.cluster.local
postgres.common-stage.svc.cluster.local
```

Внутри своего namespace достаточно короткого имени: `postgres`, `kafka-bootstrap-lb`.

---

## PVC / хранилище

```bash
kubectl get pvc -n common-stage
kubectl get pv
kubectl describe pvc postgres-data-postgres-0

# сколько занято внутри пода
kubectl exec sts/postgres -- df -h /var/lib/postgresql/data
```

У StatefulSet PVC называется `<volumeClaimTemplate>-<sts>-<ordinal>` и **не удаляется**
вместе с подом — это ожидаемое поведение.

---

## Кто владеет подом

```bash
kubectl get pod <pod> -o jsonpath='{.metadata.ownerReferences}' | jq
```

Покажет ReplicaSet → по нему найдёшь Deployment. Полезно, когда имя пода ни о чём не говорит.

---

## См. также

- [kubectl-basics.md](kubectl-basics.md)
- [kubectl-config-secrets.md](kubectl-config-secrets.md) — ConfigMap/Secret и рестарт после их смены
- [kubectl-troubleshooting.md](kubectl-troubleshooting.md)
