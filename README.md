# dev-cheatsheets

Личная коллекция шпаргалок по разработке, DevOps и инструментам.
Ориентир — проекты **antifraud** (Symfony 7.4 / PHP 8.4) и **skg** (Yii 1.1 / PHP 7.4).

## Разделы

| Папка | Содержимое |
|-------|------------|
| [`kubernetes/`](kubernetes/) | **kubectl** целиком: поды, логи, rollout, secrets, отладка, [Lens → CLI](kubernetes/lens-to-kubectl.md), [Kafka](kubernetes/kafka.md), [RabbitMQ](kubernetes/rabbitmq.md), [Postgres в кластере](kubernetes/postgres-in-k8s.md) |
| [`git/`](git/) | [Команды и флаги](git/git-commands.md), [сценарии](git/git-workflow.md), [PhpStorm → CLI](git/git-phpstorm-to-cli.md), [reflog / bisect / восстановление](git/git-inspect-recover.md) |
| [`phpunit/`](phpunit/) | [Основы](phpunit/phpunit-basics.md), [все assert'ы](phpunit/assertions.md), [моки и тест-дублёры](phpunit/test-doubles.md), [тесты antifraud](phpunit/antifraud.md) |
| [`symfony/`](symfony/) | [`bin/console`](symfony/console.md), [Messenger + Kafka/Rabbit](symfony/messenger.md) |
| [`yii1/`](yii1/) | [`yiic`](yii1/yii1-console.md), [Makefile / Docker / тесты skg](yii1/skg-workflow.md) |
| [`cron/`](cron/) | [`/etc/crontab` vs `crontab -e`, Ansible-managed crontab](cron/os-crontab.md), [Yii1 vs Symfony vs Kubernetes CronJob](cron/app-differences.md) |
| [`php/`](php/) | [Composer](php/composer.md) |
| [`postgres/`](postgres/) | [Подключение](postgres/connect.md), [psql](postgres/psql-cli.md), [SQL](postgres/queries.md), [таблицы](postgres/table-management.md), [дампы](postgres/backup-restore.md), [роли](postgres/databases-users.md) |
| [`docker/`](docker/) | [Основы](docker/docker-basics.md), [Compose](docker/docker-compose.md), [очистка и сборка](docker/images-containers-cleanup-and-build.md), [SSH](docker/ssh-remote.md) |
| [`console/`](console/) | [Навигация](console/shell-navigation.md), [find / grep / rg](console/files-search.md), [правка файлов](console/files-edit.md), [zsh и macOS](console/macos-terminal.md) |
| [`code-quality/`](code-quality/) | ECS, PHPStan, проверка только изменённых файлов: [skg](code-quality/skg.md), [multiadmin](code-quality/multiadmin.md) |
| [`repositories/`](repositories/) | [Локальные проекты](repositories/projects-and-paths.md), [SSH на stage](repositories/ssh-servers.md), [версия PHP у nginx](repositories/nginx-php-fpm.md) |
| [`concepts/`](concepts/) | [IT-термины простыми словами](concepts/software-terms.md) |
| `Monolith_testing/` | Рабочие заметки по ручному тестированию монолита |
| `mac_starter_pach/` | Черновик заметок по настройке Mac |

---

## Частые задачи → куда смотреть

| Задача | Файл |
|--------|------|
| Посмотреть логи пода на stage | [kubernetes/kubectl-pods-logs-exec.md](kubernetes/kubectl-pods-logs-exec.md) |
| Под в CrashLoopBackOff | [kubernetes/kubectl-troubleshooting.md](kubernetes/kubectl-troubleshooting.md) |
| Перечитать/пересоздать топик Kafka | [kubernetes/kafka.md](kubernetes/kafka.md) |
| Почистить очередь RabbitMQ | [kubernetes/rabbitmq.md](kubernetes/rabbitmq.md) |
| Снять дамп БД со stage | [kubernetes/postgres-in-k8s.md](kubernetes/postgres-in-k8s.md) |
| Достать пароль из secret | [kubernetes/kubectl-config-secrets.md](kubernetes/kubectl-config-secrets.md) |
| Найти, когда сломалось | [git/git-inspect-recover.md](git/git-inspect-recover.md) |
| Сделал `reset --hard`, всё пропало | [git/git-inspect-recover.md](git/git-inspect-recover.md) |
| Написать тест с моками | [phpunit/test-doubles.md](phpunit/test-doubles.md) |
| Вспомнить нужный assert | [phpunit/assertions.md](phpunit/assertions.md) |
| Прогнать миграции | [symfony/console.md](symfony/console.md) / [yii1/yii1-console.md](yii1/yii1-console.md) |
| Крон вроде есть, а не выполняется | [cron/README.md](cron/README.md) |
| Проверить стиль только своих файлов | [code-quality/README.md](code-quality/README.md) |
| Конфликт версий в composer | [php/composer.md](php/composer.md) |

---

## Быстрый старт с нуля на новой машине

```bash
brew install kubectl kubectx stern k9s ripgrep jq libpq
source <(kubectl completion zsh)      # в ~/.zshrc
```

```bash
# ~/.zshrc
alias k=kubectl
alias skg='cd ~/PhpstormProjects/skg'
alias af='cd ~/PhpstormProjects/antifraud/project'
alias cheats='cd ~/PhpstormProjects/dev-cheatsheets'
```

---

## Как добавлять

1. Файл `topic-name.md` в нужной папке, `kebab-case`, одна тема = один файл.
2. Заголовки `##` — по ним ищешь глазами и через `rg '^## ' -g '*.md'`.
3. Команды — в блоках ` ```bash ` целиком копируемыми строками.
4. Добавь ссылку в README папки и, если раздел новый, в этот README.

Поиск по всем шпаргалкам:

```bash
cd ~/PhpstormProjects/dev-cheatsheets
rg -n 'port-forward'
rg -l 'kafka'
rg '^## ' -g '*.md'          # все заголовки
```

---

## ⚠️ Секреты и персональные данные

`Monolith_testing/BankIdentityVerification.md` — рабочий рунбук по ручному
тестированию KYCAID, но внутри реальный `APP_KYCAID_TOKEN` и персональные данные
(ФИО, дата рождения, ИНН, номер паспорта). **Не пушить в публичный remote**;
перед этим заменить значения на плейсхолдеры.

Репозиторий сейчас не под git (есть `.gitignore`, но нет `.git`). Если заводить —
сначала убрать секреты:

```bash
cd ~/PhpstormProjects/dev-cheatsheets
git init
git add -A && git commit -m "init: dev cheatsheets"
```
