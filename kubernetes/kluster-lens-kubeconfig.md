# kluster, Lens, kubeconfig (macOS)

## kluster

Скрипты кластеров: `~/.kluster/<имя>`  
Обёртка: `~/bin/kluster`

```bash
kluster netgame-stage-ams5   # подключить контекст
ls ~/.kluster
chmod +x ~/.kluster/*
```

`~/.zshrc`:
```bash
export PATH="$HOME/bin:$PATH"
export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH"
```

## Сертификат CA

Файл: `~/.kube/ca/<cluster>.crt`

В `~/.kube/config` — **абсолютный** путь (для Lens):
```yaml
certificate-authority: /Users/admin/.kube/ca/netgame-stage-ams5.crt
```

Ошибка Lens `.../var/folders/.../T/ca/....crt: no such file` — Lens ищет cert во temp.  
Fix: абсолютный путь + переподключить кластер в Lens.

```bash
sed -i '' 's|certificate-authority: ca/CLUSTER.crt|certificate-authority: /Users/admin/.kube/ca/CLUSTER.crt|' ~/.kube/config
```

## krew / oidc-login

```bash
kubectl krew install oidc-login
sudo ln -sf ~/.krew/bin/kubectl-oidc-login /usr/local/bin/kubectl-oidc-login
```

Lens не читает `~/.zshrc` — симлинк в `/usr/local/bin` или `open -a Lens` из терминала после `source ~/.zshrc`.

## Lens

- Удалить кластер: ПКМ → **Remove from kubeconfig**
- Не путать с `demo-k8s` — выбирать нужный контекст
- Kubeconfig: `~/.kube/config`

## Проверка

```bash
kubectl config current-context
kubectl get ns
kubectl auth can-i --list -n common-stage   # что мне вообще разрешено
```

## См. также

- [kubectl-basics.md](kubectl-basics.md) — работа с контекстами и namespace
- [lens-to-kubectl.md](lens-to-kubectl.md) — переход с Lens на терминал
