# Nginx: какая версия PHP используется (stage / prod)

Nginx работает с **php-fpm**, не с `php` из CLI. Версии могут отличаться.

---

## 1. Подключиться на сервер

С jump host (пример stage):

```bash
ssh -J gateway@23.109.14.108 dev@urzduhkwee
```

Другие хосты → [ssh-servers.md](ssh-servers.md).

---

## 2. Куда nginx отдаёт PHP

```bash
# все fastcgi_pass
sudo grep -rE 'fastcgi_pass|\.php' /etc/nginx/sites-enabled/ 2>/dev/null | grep -v '#'

# только upstream к FPM
sudo grep -rh fastcgi_pass /etc/nginx/sites-enabled/
```

Типичный вывод:

```text
fastcgi_pass unix:/run/php/php8.2-fpm.sock;
# или
fastcgi_pass 127.0.0.1:9000;
```

По **имени сокета** видно версию (`php8.2-fpm.sock` → PHP 8.2 FPM).

---

## 3. Какой php-fpm запущен

```bash
systemctl list-units 'php*-fpm*' --all
ps aux | grep '[p]hp-fpm' | head
ls -la /run/php/ /var/run/php/ 2>/dev/null
```

---

## 4. Версия FPM (не CLI)

```bash
# подставь версию из сокета
php-fpm8.2 -v 2>/dev/null || php-fpm -v

ls /usr/sbin/php-fpm* 2>/dev/null
```

CLI для сравнения (может быть другой бинарь):

```bash
php -v
which php
```

---

## 5. Конфиг пула FPM

```bash
# путь зависит от версии, например 8.2
grep -E '^listen\s*=' /etc/php/8.2/fpm/pool.d/www.conf
```

`listen` должен совпадать с `fastcgi_pass` в nginx (тот же сокет или порт).

---

## 6. Проверка через HTTP (если можно)

Временный файл в docroot (удалить после проверки):

```php
<?php phpinfo(INFO_GENERAL);
```

```bash
curl -s https://<host>/check.php | grep "PHP Version"
```

Или заголовок (если включён):

```bash
curl -sI https://<host>/ | grep -i x-powered-by
```

---

## 7. PHP в Docker / Kubernetes

На сервере:

```bash
docker ps | grep -E 'php|fpm|nginx'
docker exec <php-container> php -v
docker exec <nginx-container> grep fastcgi_pass /etc/nginx/conf.d/*.conf
```

В k8s — зайти в pod nginx/php и те же команды:

```bash
kubectl exec -it <pod> -n <namespace> -- sh
```

---

## Быстрый чеклист

| Шаг | Команда | Зачем |
|-----|---------|--------|
| 1 | `grep fastcgi_pass` в nginx | сокет / порт FPM |
| 2 | `ls /run/php/` | какие сокеты есть |
| 3 | `php-fpmX.Y -v` | версия FPM |
| 4 | `php -v` | сравнить с CLI |

**Итог:** смотри цепочку `nginx fastcgi_pass` → сокет → `php-fpm -v`.
