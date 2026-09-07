# skg — Makefile, Docker, тесты, линтеры

Монолит: Yii 1.1, PHP 7.4, PostgreSQL 14, Redis, Memcached, RabbitMQ, Kafka, Centrifugo.
Два региона: **EU** (slotoking) и **US** (funrize) — у каждого свой compose-файл.

```bash
cd ~/PhpstormProjects/skg
```

---

## Первый запуск

```bash
make init-run-eu PROJECT=slotoking     # EU
make init-run-us PROJECT=funrize       # US
```

Под капотом: `docker-start-*` → `setup-config` → `setup-composer` → `docker-di-prod`.

---

## Makefile — все цели

### Docker

| Цель | Что делает |
|------|-----------|
| `make docker-login` | логин в `docker-prod.infng.net` |
| `make docker-start-eu` | `docker compose -p backend -f docker-compose.eu.yml up -d` |
| `make docker-start-us` | то же для `docker-compose.us.yml` |
| `make docker-stop-eu` / `docker-stop-us` | `down --remove-orphans` |
| `make docker-restart-eu` / `docker-restart-us` | stop + start |
| `make docker-stop-all` | погасить оба стека |
| `make docker-cleanup-eu` | остановить оба стека и снести `.tmp` |
| `make php-shell` | `bash` в `backend-php-1-1`, рабочая папка `/app` |

### Настройка и зависимости

| Цель | Что делает |
|------|-----------|
| `make setup-config PROJECT=slotoking` | `php init.php <project>` в контейнере |
| `make setup-composer` | скачать `composer.phar` и `composer install` |
| `make docker-di-prod` | `php yiic dicachewarmup` в контейнере |
| `make di-full` | локально прогреть DI для prod + test + dev |
| `make di-prod` | локально только prod |

### БД

| Цель | Что делает |
|------|-----------|
| `make db-migrate` | `php yiic migrate --interactive=0` в контейнере |
| `make db-setup-from-stage HASH=...` | забрать дамп со stage по SSH и залить в `project_db` |

### Качество и тесты

| Цель | Что делает |
|------|-----------|
| `make run-test` | создать `project_db_test` и запустить `./phpunit.sh` |
| `make phpstan` | `./common/vendor/bin/phpstan analyse -c phpstan.neon` |
| `make ecs-fix` | `./common/vendor/bin/ecs check --fix` |

Все «контейнерные» цели ходят в `backend-php-1-1`. Если контейнер называется иначе
(`docker ps`), запускай команду напрямую:

```bash
docker exec -it -w /app <container> php yiic migrate --interactive=0
```

---

## Порты локально

| Что | Порт |
|-----|------|
| Фронт (proxy) | 80 |
| Админка | 3011 |
| Callbacks | 3012 |
| Front API | 3013 |
| Status | 3014 |
| Front-node | 3015 |
| Front-nginx | 3016 |
| PostgreSQL | 5432 |
| Redis (ext) | 6378 |
| Memcached (ext) | 11212 |
| Centrifugo | 8000 (ext 8001) |
| RabbitMQ / UI | 5672 / 15672 |

---

## Тесты

PHPUnit 9, конфиг `tests/phpunit.xml` (не в корне!), вендор в `common/vendor/`.

```bash
./phpunit.sh                                   # весь tests/Features
./phpunit.sh tests/Features/Gifts              # папка
./phpunit.sh tests/Features/Gifts/GiftsManagerTest.php
./phpunit.sh tests/Features/Gifts dev          # второй аргумент dev — не сбрасывать DEV_MODE

make run-test                                  # + создание тестовой БД
```

Что делает `phpunit.sh` по шагам:

```sh
php yiit DICacheWarmUp --env=test
php yiit migrate --interactive=0
php init-configs.php slotoking
php common/vendor/bin/phpunit --config ./tests/phpunit.xml <path>
```

Напрямую, если окружение уже готово (быстрее — не гоняет миграции):

```bash
php common/vendor/bin/phpunit --config ./tests/phpunit.xml \
  --filter testCreateGiftRequest tests/Features/Gifts/GiftsManagerTest.php
```

CI-вариант — `./phpunit-ci.sh` (сам копирует `.env-example`, задаёт `APP_DATABASE_*`,
инициализирует проект `king`).

### Структура тестов

| Папка | Что |
|-------|-----|
| `tests/Features/` | интеграционные (БД, сервисы) — основная масса |
| `tests/Unit/` | юниты |
| `tests/Fixtures/` | PHP-массивы с данными, разложены по пути тест-класса |
| `tests/Mocks/` | тест-дублёры (`HttpClient/FakeHttpClient.php`) |
| `tests/Sweepstakes/` | тесты sweepstakes + свой базовый класс |
| `tests/Hooks/` | `BypassFinalHook` (`dg/bypass-finals`) |
| `tests/config/`, `tests/configs/` | конфиги тестового окружения |

### Фикстуры

Свой `FixtureManager` (`common/models/FixtureManager.php`), не Doctrine.

```php
final class GiftsManagerTest extends BaseTestCase
{
    public $fixtures = ['gifts_requests', 'players', 'gifts_types', 'gifts_reasons'];
}
```

Каждое имя — таблица; данные грузятся из `tests/Fixtures/<Путь/К/ТестКлассу>/<table>.php`:

```php
// tests/Fixtures/Gifts/GiftsManagerTest/players.php
return [
    'regularPlayer_1' => [
        'id' => 1,
        'login' => 'root1',
        'email' => 'root@root.com',
    ],
];
```

Тест выполняется в транзакции: при успехе — rollback, при падении — commit
(чтобы можно было руками посмотреть, что осталось в БД).

Сервисы в тестах берутся из контейнера:

```php
$manager = ServiceContainer::get(GiftsRequestsManager::class);
```

Моки — штатные PHPUnit (`createMock`), Mockery не используется:

```php
$payment = $this->createMock(Payments::class);
$payment->expects($this->once())->method('isDeposit')->willReturn(true);
```

Общая теория по assert'ам и мокам — [../phpunit/assertions.md](../phpunit/assertions.md)
и [../phpunit/test-doubles.md](../phpunit/test-doubles.md).
Отличия от antifraud: PHPUnit 9 (аннотации `@dataProvider`, а не атрибуты),
`stopOnError`/`stopOnFailure` включены — прогон встаёт на первой ошибке.

---

## Линтеры

```bash
make ecs-fix                                    # автофикс в контейнере
make phpstan                                    # уровень 5

./phpanalyzers.sh                               # phpstan + phpmd + ecs в *.log
./phpstan.sh                                    # phpstan → phpstan.log

./common/vendor/bin/ecs check                   # как в CI
./common/vendor/bin/ecs check --fix
./common/vendor/bin/phpstan analyse -c phpstan.neon
```

Только свои изменения (перед коммитом):

```bash
git diff --name-only --diff-filter=ACMR HEAD -- '*.php' \
  | xargs -r ./common/vendor/bin/ecs check --fix

git diff --name-only --diff-filter=ACMR origin/master -- '*.php' \
  | xargs -r ./common/vendor/bin/phpstan analyse -c phpstan.neon
```

Эталон стиля — **ECS** (`ecs.php`), не `phpcs`. Подробнее — [../code-quality/skg.md](../code-quality/skg.md).

---

## Где что искать в коде

| Путь | Что там |
|------|---------|
| `console/commands/` | ~253 консольные команды |
| `common/services/` | бизнес-логика (сюда смотрят PHPStan/ECS/PHPMD) |
| `common/services/MicroServiceModules/` | интеграция с микросервисами через Kafka |
| `common/models/` | ActiveRecord-модели |
| `backend/modules/players/` | админка: карточка игрока |
| `backend/modules/players/widgets/fields/views/` | поля карточки |
| `backend/www/js/` | JS админки |
| `backend/config/main.php` | подключение assets, версии `?v=` |
| `frontends/default/messages/` | переводы `Yii::t` |
| `api/`, `callback/`, `health/` | точки входа других приложений |
| `.helm/apps/` | описания workload'ов для Kubernetes |
| `.deploy/ubuntu/etc/supervisor/conf.d/` | воркеры на bare-metal |

```bash
rg -n "class PlayersItemsController" backend/
rg -n "APP_ESB_PAYMENT_SYNC_TOPIC_NAME" .
ls console/commands/ | grep -i bonus
```

---

## Env-переменные

Порядок загрузки: `.env.local` перекрывает `.env`.

Ключевые группы:

```bash
APP_DATABASE_HOST / APP_DATABASE_PORT / APP_DATABASE_NAME
APP_REDIS_HOST / APP_REDIS_PORT / APP_REDIS_KEY_PREFIX
APP_BUS_RABBITMQ_VHOST

APP_KAFKA_BROKER_LIST                       # localhost:9092
APP_KAFKA_CONSUMER_GROUP                    # monolith
APP_MICRO_SERVICE_EVENT_BUS_TOPIC           # events
APP_ESB_PLAYER_SYNC_TOPIC_NAME              # player_events
APP_ESB_PLAYER_GAME_PLAY_SYNC_TOPIC_NAME    # player_game_events
APP_ESB_GAME_CATALOG_SYNC_TOPIC_NAME        # game_catalog_events
APP_ESB_PAYMENT_SYNC_TOPIC_NAME             # payment_events
APP_ESB_OPERATION_SYNC_TOPIC_NAME           # operation_events
APP_ESB_GT_EVENT_TOPIC_NAME                 # game_transactions
APP_ESB_PLAYER_SYNC_IS_ENABLED=true
APP_ESB_PAYMENT_SYNC_IS_ENABLED=true
APP_ESB_PLAYER_GAME_PLAY_SYNC_IS_ENABLED=true
APP_ESB_GAME_CATALOG_SYNC_IS_ENABLED=true
```

Эти же топики читает antifraud — см. [../kubernetes/kafka.md](../kubernetes/kafka.md).

---

## Дамп со stage

```bash
make db-setup-from-stage HASH=<hash>
```

Вручную (SSH + `pg_dump` → локальная БД) — см. [../postgres/backup-restore.md](../postgres/backup-restore.md)
и [../repositories/ssh-servers.md](../repositories/ssh-servers.md).

---

## Типичные проблемы

| Симптом | Решение |
|---------|---------|
| `Service "X" not found` | `make docker-di-prod` или `php yiic dicachewarmup` |
| Тесты падают на первом же тесте | это `stopOnError=true` в `tests/phpunit.xml` — смотри первую ошибку |
| `database "project_db_test" does not exist` | `make run-test` (создаёт БД) |
| Правка конфига не подхватилась | `dicachewarmup` для нужного `--env` |
| `Could not find container backend-php-1-1` | стек не поднят или другое имя: `docker ps` |
| Composer ставит не то | вендор в `common/vendor/`, а не `vendor/` |
| ECS ругается на чужой код | проверяй только свои файлы через `git diff --name-only` |

---

## См. также

- [yii1-console.md](yii1-console.md) — команды `yiic`
- [../code-quality/skg.md](../code-quality/skg.md) — ECS/PHPStan подробно
- [../docker/docker-compose.md](../docker/docker-compose.md)
- [../postgres/](../postgres/)
