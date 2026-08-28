# SSH — stage / prod (jump host)

---

## Stage (пример)

```bash
ssh -J gateway@23.109.14.108 dev@urzduhkwee
```

`-J` (ProxyJump) — сначала вход на bastion `gateway@23.109.14.108`, затем на целевой хост.

---

## ~/.ssh/config (удобный алиас)

```sshconfig
Host gateway-stage
    HostName 23.109.14.108
    User gateway

Host urzduhkwee-stage
    HostName urzduhkwee
    User dev
    ProxyJump gateway-stage
```

Подключение:

```bash
ssh urzduhkwee-stage
```

---

## После входа

```bash
hostname
whoami
# PHP/nginx → nginx-php-fpm.md
```

Общие команды SSH → [../docker/ssh-remote.md](../docker/ssh-remote.md).
