# kubectl — база: контексты, namespace, get/describe

Всё, что ты кликаешь в Lens, — это `kubectl`. Lens просто рисует ответ API-сервера.
Понимание трёх вещей закрывает 80% работы:

1. **Контекст** — к какому кластеру подключён.
2. **Namespace** — в каком «разделе» кластера ищем.
3. **Ресурс** — pod / deployment / service / secret / …

---

## Установка и автодополнение (macOS)

```bash
brew install kubectl
kubectl version --client

# автодополнение в zsh (~/.zshrc)
source <(kubectl completion zsh)

# короткий алиас + автодополнение для него
alias k=kubectl
compdef __start_kubectl k
```

Полезные утилиты рядом:

```bash
brew install kubectx      # kubectx / kubens — быстрое переключение
brew install stern        # логи из нескольких подов сразу
brew install k9s          # TUI-замена Lens прямо в терминале
```

---

## Контексты (кластеры)

Контекст = кластер + пользователь + namespace по умолчанию. Живут в `~/.kube/config`.

```bash
kubectl config get-contexts              # список, * = текущий
kubectl config current-context           # только текущий
kubectl config use-context netgame-stage-ams5
kubectl config rename-context old new
kubectl config delete-context old

# посмотреть конфиг (секреты замаскированы)
kubectl config view
kubectl config view --minify              # только текущий контекст
```

С `kubectx`:

```bash
kubectx                     # список
kubectx netgame-stage-ams5  # переключиться
kubectx -                   # предыдущий контекст
```

В этом проекте контексты подключаются скриптами `kluster` → см. [kluster-lens-kubeconfig.md](kluster-lens-kubeconfig.md).

**Всегда проверяй контекст перед destructive-командой:**

```bash
kubectl config current-context
```

---

## Namespace

Без `-n` kubectl смотрит в namespace по умолчанию (обычно `default`) — и ты «ничего не находишь».

```bash
kubectl get ns                     # список namespace
kubectl get pods -n common-stage   # в конкретном
kubectl get pods -A                # во всех (--all-namespaces)

# сменить namespace по умолчанию для текущего контекста
kubectl config set-context --current --namespace=common-stage
```

С `kubens`:

```bash
kubens                 # список
kubens common-stage    # переключиться
kubens -               # предыдущий
```

---

## Основной шаблон команды

```
kubectl <глагол> <тип-ресурса> [имя] [флаги]
```

| Глагол | Что делает |
|--------|------------|
| `get` | список / краткая инфа |
| `describe` | подробности + **events** (главное при отладке) |
| `logs` | логи контейнера |
| `exec` | выполнить команду внутри пода |
| `apply -f` | создать/обновить из YAML |
| `delete` | удалить |
| `edit` | открыть YAML в `$EDITOR` и применить при сохранении |
| `patch` | точечное изменение поля |
| `rollout` | управление выкаткой deployment/statefulset |
| `port-forward` | пробросить порт пода на localhost |
| `top` | CPU/RAM (нужен metrics-server) |

---

## Короткие имена ресурсов

Печатать `deployment` каждый раз необязательно.

| Полное | Сокращение |
|--------|-----------|
| `pods` | `po` |
| `deployments` | `deploy` |
| `statefulsets` | `sts` |
| `daemonsets` | `ds` |
| `replicasets` | `rs` |
| `services` | `svc` |
| `namespaces` | `ns` |
| `configmaps` | `cm` |
| `secrets` | — |
| `ingresses` | `ing` |
| `persistentvolumeclaims` | `pvc` |
| `cronjobs` | `cj` |
| `jobs` | — |
| `nodes` | `no` |
| `events` | `ev` |
| `horizontalpodautoscalers` | `hpa` |
| `serviceaccounts` | `sa` |

Полный список того, что вообще есть в кластере:

```bash
kubectl api-resources                    # все типы + сокращения + namespaced?
kubectl api-resources --namespaced=true
```

---

## `get` — списки

```bash
kubectl get pods
kubectl get pods -o wide                 # + node, IP
kubectl get pods --watch                 # -w, следить за изменениями в реальном времени
kubectl get pods --sort-by=.metadata.creationTimestamp
kubectl get pods --sort-by=.status.containerStatuses[0].restartCount

# несколько типов сразу
kubectl get deploy,svc,ing -n common-stage

# всё подряд в namespace (не буквально всё, но основное)
kubectl get all -n common-stage
```

Поиск нужного пода, когда имён много:

```bash
kubectl get pods -A | grep kafka
kubectl get pods -n common-stage | grep antifraud
```

---

## Фильтр по label (правильнее, чем grep)

Поды деплоймента всегда имеют label. Посмотреть какие:

```bash
kubectl get pods --show-labels
kubectl get pod <pod> -o jsonpath='{.metadata.labels}' | jq
```

Выборка:

```bash
kubectl get pods -l app=antifraud-service
kubectl get pods -l 'app in (antifraud-service,skg-backend)'
kubectl get pods -l app=antifraud-service,tier=backend    # AND
kubectl get pods -l '!job-name'                            # label отсутствует
kubectl get pods -l app!=kafka
```

Label-селектор работает почти со всеми командами: `logs`, `delete`, `describe`.

---

## Фильтр по полю

```bash
kubectl get pods --field-selector status.phase=Running
kubectl get pods --field-selector status.phase!=Running     # что не в порядке
kubectl get pods -A --field-selector spec.nodeName=node-3
kubectl get events --field-selector type=Warning
```

---

## Форматы вывода (`-o`)

```bash
kubectl get pod <pod> -o yaml            # полный манифест, как в Lens → Edit
kubectl get pod <pod> -o json
kubectl get pods -o name                 # pod/xxx pod/yyy — удобно для xargs
kubectl get pods -o wide
```

**JSONPath** — вытащить одно поле:

```bash
# образ контейнера
kubectl get deploy antifraud-service -o jsonpath='{.spec.template.spec.containers[0].image}'

# все имена подов в строку
kubectl get pods -o jsonpath='{.items[*].metadata.name}'

# имя + образ построчно
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'

# IP подов
kubectl get pods -o jsonpath='{.items[*].status.podIP}'
```

**Custom columns** — читаемее JSONPath для таблиц:

```bash
kubectl get pods -o custom-columns=\
NAME:.metadata.name,\
STATUS:.status.phase,\
RESTARTS:.status.containerStatuses[0].restartCount,\
NODE:.spec.nodeName
```

Через `jq` (часто проще):

```bash
kubectl get pods -o json | jq -r '.items[] | "\(.metadata.name) \(.status.phase)"'
```

---

## `describe` — главный инструмент отладки

```bash
kubectl describe pod <pod>
kubectl describe deploy antifraud-service
kubectl describe node node-3
```

Что читать в выводе:

| Секция | Зачем |
|--------|-------|
| `Status` / `State` / `Last State` | почему упал (`OOMKilled`, `Error`, exit code) |
| `Restart Count` | сколько раз перезапускался |
| `Image` | какой тег реально задеплоен |
| `Mounts` | какие ConfigMap/Secret/PVC подключены |
| `Conditions` | `Ready`, `PodScheduled` |
| **`Events`** | **читать в первую очередь** — pull image, scheduling, probes |

---

## Events — что вообще происходило

```bash
kubectl get events -n common-stage --sort-by=.lastTimestamp
kubectl get events -n common-stage --field-selector type=Warning
kubectl get events -A --sort-by=.lastTimestamp | tail -40
kubectl get events --watch                       # в реальном времени
```

Events живут ~1 час — если под упал вчера, событий уже не будет, смотри `logs --previous`.

---

## `explain` — документация по полям без гугла

```bash
kubectl explain pod
kubectl explain pod.spec
kubectl explain deployment.spec.strategy
kubectl explain pod.spec.containers.resources --recursive
```

---

## Dry-run и diff (безопасно)

```bash
# сгенерировать YAML, ничего не создавая
kubectl create deployment demo --image=nginx --dry-run=client -o yaml

# проверить на сервере (валидация + webhooks), но не применять
kubectl apply -f manifest.yaml --dry-run=server

# что изменится, если применить
kubectl diff -f manifest.yaml
```

---

## Права: что мне вообще можно

```bash
kubectl auth can-i delete pods -n common-stage
kubectl auth can-i '*' '*'                 # я админ?
kubectl auth can-i --list -n common-stage  # полный список разрешений
```

Полезно, когда команда падает с `Forbidden` — сразу видно, дело в правах, а не в синтаксисе.

---

## Ресурсы кластера

```bash
kubectl get nodes
kubectl get nodes -o wide
kubectl top nodes                  # CPU/RAM по нодам
kubectl top pods -n common-stage
kubectl top pods -A --sort-by=memory
kubectl top pods --containers      # разбивка по контейнерам пода
```

`top` требует metrics-server; если его нет — `error: Metrics API not available`.

---

## Быстрые алиасы (`~/.zshrc`)

```bash
alias k=kubectl
alias kg='kubectl get'
alias kd='kubectl describe'
alias kl='kubectl logs'
alias kx='kubectl exec -it'
alias kgp='kubectl get pods'
alias kgpa='kubectl get pods -A'
alias kns='kubectl config set-context --current --namespace'
alias kctx='kubectl config current-context'

# найти под по подстроке имени
kpod() { kubectl get pods -A --no-headers | grep -i "$1"; }
```

---

## См. также

- [kubectl-pods-logs-exec.md](kubectl-pods-logs-exec.md) — логи, exec, port-forward, cp
- [kubectl-workloads.md](kubectl-workloads.md) — deployment, rollout, scale, jobs
- [kubectl-troubleshooting.md](kubectl-troubleshooting.md) — CrashLoopBackOff и компания
- [lens-to-kubectl.md](lens-to-kubectl.md) — «что я кликал в Lens» → команда
