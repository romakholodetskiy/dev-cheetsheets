# kubectl — ConfigMap, Secret, переменные окружения

Частая задача: «какое значение переменной реально в поде на stage?»

---

## ConfigMap

```bash
kubectl get cm -n common-stage
kubectl describe cm app-config                 # значения видно в открытую
kubectl get cm app-config -o yaml
```

Одно значение:

```bash
kubectl get cm app-config -o jsonpath='{.data.DATABASE_URL}'
kubectl get cm app-config -o jsonpath='{.data}' | jq
```

Файл целиком (когда ConfigMap хранит конфиг-файл):

```bash
kubectl get cm nginx-config -o jsonpath='{.data.default\.conf}'
```

Точку в имени ключа нужно экранировать: `default\.conf`.

### Создание / обновление

```bash
kubectl create cm app-config --from-literal=APP_ENV=prod --from-literal=APP_DEBUG=0
kubectl create cm nginx-config --from-file=./default.conf
kubectl create cm app-config --from-env-file=./.env

# обновить существующий (create сам по себе упадёт с AlreadyExists)
kubectl create cm app-config --from-env-file=./.env \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl edit cm app-config
```

---

## Secret

Secret в Kubernetes — это **base64, а не шифрование**. Кто может читать secret, тот видит пароль.

```bash
kubectl get secrets -n common-stage
kubectl describe secret app-secrets           # покажет ключи и размеры, не значения
```

### Декодировать

```bash
# все значения разом — самый удобный вариант
kubectl get secret app-secrets -o jsonpath='{.data}' \
  | jq -r 'to_entries[] | "\(.key)=\(.value | @base64d)"'

# одно значение
kubectl get secret app-secrets -o jsonpath='{.data.DATABASE_PASSWORD}' | base64 -d; echo

# начиная с kubectl 1.30 есть готовый флаг
kubectl get secret app-secrets -o yaml --show-managed-fields=false
```

Через `-o go-template`:

```bash
kubectl get secret app-secrets -o go-template='
{{range $k,$v := .data}}{{$k}}={{$v | base64decode}}{{"\n"}}{{end}}'
```

### Вытащить файл из secret (сертификат, ключ)

```bash
kubectl get secret jwt-keys -o jsonpath='{.data.private\.pem}' | base64 -d > private.pem
kubectl get secret tls-cert -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -text
```

### Создание

```bash
kubectl create secret generic app-secrets \
  --from-literal=DATABASE_PASSWORD='s3cret' \
  --from-literal=APP_SECRET='abc'

kubectl create secret generic jwt-keys \
  --from-file=private.pem=./config/jwt/private.pem \
  --from-file=public.pem=./config/jwt/public.pem

kubectl create secret tls my-tls --cert=./tls.crt --key=./tls.key

# docker registry (для приватного dhub)
kubectl create secret docker-registry regcred \
  --docker-server=dhub.infng.net \
  --docker-username=user --docker-password=pass
```

Обновить:

```bash
kubectl create secret generic app-secrets --from-literal=DATABASE_PASSWORD='new' \
  --dry-run=client -o yaml | kubectl apply -f -
```

---

## Переменные окружения в поде

**Что видит процесс на самом деле** (учитывает ConfigMap, Secret, defaults образа):

```bash
kubectl exec deploy/antifraud-service -- env | sort
kubectl exec deploy/antifraud-service -- printenv DATABASE_URL
kubectl exec deploy/antifraud-service -- env | grep -i kafka
```

Это надёжнее, чем читать манифест — там значение может приходить из `valueFrom`.

**Что объявлено в манифесте:**

```bash
kubectl get deploy antifraud-service -o jsonpath='{.spec.template.spec.containers[0].env}' | jq
kubectl set env deploy/antifraud-service --list
kubectl set env deploy/antifraud-service --list --resolve   # раскрыть valueFrom
```

---

## Что смонтировано в под

```bash
kubectl describe pod <pod> | sed -n '/Mounts:/,/Conditions:/p'

kubectl get pod <pod> -o jsonpath='{.spec.volumes}' | jq
kubectl get pod <pod> -o jsonpath='{.spec.containers[0].volumeMounts}' | jq

# посмотреть файл внутри
kubectl exec <pod> -- cat /etc/nginx/conf.d/default.conf
kubectl exec <pod> -- ls -la /var/run/secrets
```

---

## Важно: под не перечитывает ConfigMap/Secret

| Как подключено | Обновляется в поде? |
|----------------|---------------------|
| `envFrom` / `env.valueFrom` | **нет** — только при рестарте пода |
| смонтировано как volume (файлы) | да, с задержкой ~1 мин (kubelet sync) |
| `subPath`-монтирование | **нет** — никогда, только рестарт |

Поэтому после правки конфига:

```bash
kubectl rollout restart deploy/antifraud-service
kubectl rollout status deploy/antifraud-service
```

Приложение к тому же обычно кэширует конфиг (Symfony `var/cache`), так что рестарт нужен почти всегда.

---

## ServiceAccount и права

```bash
kubectl get sa -n common-stage
kubectl describe sa default -n common-stage
kubectl get rolebinding,clusterrolebinding -A -o wide | grep <sa-name>

# от имени сервис-аккаунта
kubectl auth can-i get secrets \
  --as=system:serviceaccount:common-stage:antifraud -n common-stage
```

---

## См. также

- [kubectl-workloads.md](kubectl-workloads.md) — rollout restart
- [kubectl-basics.md](kubectl-basics.md) — jsonpath, форматы вывода
