# Composer — шпаргалка

---

## Установка пакетов

```bash
composer install                    # по composer.lock — так делают всегда, кроме обновления
composer install --no-dev           # без dev-зависимостей (прод)
composer install --no-scripts       # не запускать post-install скрипты
composer install --prefer-dist      # из архивов, быстрее (по умолчанию)
composer install --prefer-source    # склонировать git-репо (нужно для правки вендора)

composer require symfony/messenger
composer require --dev phpunit/phpunit
composer require symfony/messenger:^7.4
composer require symfony/messenger --no-update    # только в composer.json, без установки

composer remove symfony/messenger
```

**`install` vs `update`:**

| Команда | Что делает |
|---------|-----------|
| `composer install` | ставит **ровно** то, что в `composer.lock` |
| `composer update` | пересчитывает версии по `composer.json` и **переписывает** lock |

В CI и на проде — только `install`. `update` — осознанное действие, попадающее в отдельный MR.

---

## Обновление

```bash
composer update                              # всё (осторожно)
composer update symfony/messenger            # один пакет
composer update symfony/*                    # по маске
composer update --with-dependencies vendor/pkg
composer update --dry-run                    # показать, что изменилось бы

composer outdated                            # какие версии доступны
composer outdated --direct                   # только прямые зависимости
composer outdated --major-only

composer update --lock                       # пересчитать хэш lock после правки composer.json вручную
```

---

## Что и почему установлено

```bash
composer show                                # все пакеты
composer show symfony/messenger              # детали одного
composer show --tree                         # дерево зависимостей
composer show --direct                       # только из composer.json
composer show --latest                       # текущая и последняя версии

composer depends symfony/console             # кто требует этот пакет
composer depends symfony/console --tree
composer prohibits symfony/console 7.0       # что мешает поставить эту версию
composer why-not php 8.5                     # почему нельзя PHP 8.5
```

`composer depends` и `prohibits` — главные инструменты, когда обновление
упирается в конфликт версий.

---

## Autoload

```bash
composer dump-autoload
composer dump-autoload -o                    # optimized: classmap, быстрее (прод)
composer dump-autoload --classmap-authoritative
composer dump-autoload --no-dev
```

Нужен после добавления новых namespace в `composer.json` или классов вне PSR-4.

```json
{
    "autoload": {
        "psr-4": {
            "Domain\\": "src/Domain/",
            "Application\\": "src/Application/"
        }
    },
    "autoload-dev": {
        "psr-4": { "Tests\\": "tests/" }
    }
}
```

---

## Проверки

```bash
composer validate                            # корректность composer.json
composer validate --strict
composer check-platform-reqs                 # хватает ли версии PHP и расширений
composer diagnose                            # проблемы окружения, сети, прав
composer audit                               # известные уязвимости в зависимостях
composer audit --format=json
```

`composer audit` стоит гонять в CI.

---

## Скрипты

```json
{
    "scripts": {
        "test": "vendor/bin/phpunit -c phpunit.dist.xml",
        "lint": ["vendor/bin/ecs check", "vendor/bin/phpstan analyse"],
        "fix": "vendor/bin/ecs check --fix"
    }
}
```

```bash
composer test
composer lint
composer run-script test
composer run-script test -- --testsuite=unit    # аргументы после --
composer run-script --list                       # какие скрипты есть
```

---

## Ограничения версий

| Запись | Значит |
|--------|--------|
| `1.2.3` | ровно эта версия |
| `^1.2.3` | `>=1.2.3 <2.0.0` — можно minor и patch |
| `~1.2.3` | `>=1.2.3 <1.3.0` — только patch |
| `~1.2` | `>=1.2 <2.0` — как `^1.2` |
| `1.2.*` | `>=1.2 <1.3` |
| `>=1.2 <2.0` | явный диапазон |
| `7.4.*` | все патчи 7.4 (так задан Symfony в antifraud) |
| `dev-master` | ветка (нестабильно) |
| `*` | что угодно (не используй) |

`^` для стабильных пакетов, `~` — когда боишься minor-обновлений.

---

## Диагностика проблем

```bash
composer install -vvv                        # подробный лог
composer clear-cache                         # почистить кэш загрузок
composer install --profile                   # тайминги

# конфликт версий — понять причину
composer why-not symfony/console 7.4
composer update symfony/console --dry-run -v
```

| Ошибка | Что делать |
|--------|-----------|
| `Your requirements could not be resolved` | читай вывод снизу вверх — там настоящая причина; `composer why-not` |
| `requires ext-rdkafka * -> it is missing` | поставить расширение или `--ignore-platform-req=ext-rdkafka` |
| `Your lock file does not contain a compatible set` | `composer update --lock` |
| `Allowed memory size exhausted` | `COMPOSER_MEMORY_LIMIT=-1 composer update` |
| `Failed to download ... 401` | нужен `auth.json` или токен |
| lock конфликтует в git | решить конфликт в `composer.json`, затем `composer update --lock` |

Пропустить требования платформы (только локально, не в CI):

```bash
composer install --ignore-platform-req=ext-rdkafka
composer install --ignore-platform-reqs
```

---

## Приватные репозитории

```json
{
    "repositories": [
        { "type": "composer", "url": "https://repo.infng.net" },
        { "type": "vcs", "url": "git@gitlab.infng.net:group/lib.git" },
        { "type": "path", "url": "../local-lib" }
    ]
}
```

`auth.json` рядом с `composer.json` (в `.gitignore`!):

```json
{
    "http-basic": {
        "repo.infng.net": { "username": "user", "password": "token" }
    },
    "gitlab-token": { "gitlab.infng.net": "glpat-xxx" }
}
```

Или через CLI, чтобы не хранить в файле:

```bash
composer config --global http-basic.repo.infng.net user token
composer config --global gitlab-token.gitlab.infng.net glpat-xxx
```

`type: path` — удобно для локальной разработки библиотеки: Composer сделает симлинк.

---

## Конфигурация

```bash
composer config --list
composer config --global --list
composer config platform.php 8.4             # зафиксировать версию PHP для резолвинга
composer config minimum-stability dev
composer config prefer-stable true
composer config --global process-timeout 600 # долгие установки
```

`platform.php` важен, когда локальный PHP отличается от продового: Composer
будет резолвить зависимости под продовую версию.

---

## Composer в проектах

### antifraud (Symfony)

```bash
cd ~/PhpstormProjects/antifraud
docker compose exec php-antifraud sh
composer install
composer show | grep symfony
```

### skg (Yii, нестандартный vendor)

Вендор в `common/vendor/`, а не `vendor/`, и composer часто вызывается через локальный phar:

```bash
cd ~/PhpstormProjects/skg
php composer.phar install
make setup-composer            # то же в контейнере

./common/vendor/bin/phpunit --config ./tests/phpunit.xml
./common/vendor/bin/ecs check
./common/vendor/bin/phpstan analyse -c phpstan.neon
```

Пути к бинарникам заданы в `composer.json`:

```json
{ "config": { "vendor-dir": "common/vendor" } }
```

---

## Что коммитить

| Файл | В git? |
|------|--------|
| `composer.json` | да |
| `composer.lock` | **да** для приложений; нет для библиотек |
| `vendor/` | нет |
| `auth.json` | **нет** — токены |

Lock-файл в git — это воспроизводимость: на всех машинах и в CI встанут
ровно те же версии.

---

## См. также

- [../symfony/console.md](../symfony/console.md)
- [../yii1/skg-workflow.md](../yii1/skg-workflow.md)
- [../code-quality/](../code-quality/)
