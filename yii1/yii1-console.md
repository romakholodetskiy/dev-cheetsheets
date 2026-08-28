# Yii 1 — консоль (`yiic`)

Монолит **skg** (`di-just/slotoking`): Yii 1.1, PHP 7.4, PostgreSQL 14.
Вендор лежит нестандартно — в `common/vendor/`.

---

## Точки входа

| Скрипт | Что делает |
|--------|-----------|
| `./yiic` | обычная консоль → `console/yiic.php` |
| `./yiit` | то же, но с `define('TESTS', 1)` → тестовое окружение |
| `bin/console` | тот же бутстрап, используется в Kubernetes Job/CronJob |
| `console/cron.php` | точка входа для supervisor на bare-metal |

```bash
cd ~/PhpstormProjects/skg
php yiic                      # список команд
php yiic help <command>       # справка по команде
./yiic <command>              # скрипт исполняемый, можно и так
```

Бутстрап (`common/BootStrap.php`) грузит `.env.local`, затем `.env`, мержит конфиги
из `common/configs/` и `console/config/main.php`, потом создаёт консольное приложение.

---

## Как формируется имя команды

Yii 1 берёт имя класса из `console/commands/`, отбрасывает суффикс `Command`
и приводит к нижнему регистру:

| Класс | Команда |
|-------|---------|
| `DICacheWarmUpCommand` | `dicachewarmup` |
| `MicroserviceEventBusCommand` | `microserviceeventbus` |
| `TournamentAssignPrizesCommand` | `tournamentassignprizes` |

Регистр в вызове не важен: `php yiic DICacheWarmUp` и `php yiic dicachewarmup` — одно и то же.

Публичные методы `actionXxx()` становятся подкомандами:

```bash
php yiic <command> <action> --option=value
php yiic queue listen --queueInstance=common_events
```

Метод `run()` вместо `actionXxx` — команда без подкоманд.

Всего в проекте ~253 класса в `console/commands/`. Найти нужный:

```bash
ls console/commands/ | grep -i tournament
rg -n 'class \w+Command' console/commands/ | grep -i payment
```

---

## Ежедневный минимум

```bash
php yiic check                                  # health check, печатает ok
php yiic migrate --interactive=0                # миграции
php yiic dicachewarmup                          # прогреть DI-контейнер (Symfony DI внутри Yii)
php yiic dicachewarmup --env=test
php yiic dicachewarmup --env=dev
php yiic seed run                               # сидеры
```

**`dicachewarmup` — почти всегда первое, что нужно после `git pull` или правки
DI-конфигов.** Если приложение падает с непонятным «service not found» — прогрей кэш.

---

## Очереди и консьюмеры

```bash
# RabbitMQ
php yiic queue listen --queueInstance=common_events
php yiic queue listen --queueInstance=long_events
php yiic reports consume                        # очередь reports.created
php yiic emails process
php yiic systemevents consume --queueName=<name>

# Kafka
php yiic microserviceeventbus consume           # топик events
php yiic tournamentassignprizes consume         # топик assign_prizes
php yiic tournamentassignprizes dlq             # DLQ

# устаревший процессор событий
php yiic events process --operationsQuantity=100
```

В проде это supervisor-процессы (`.deploy/ubuntu/etc/supervisor/conf.d/`) или
воркеры в Kubernetes (`.helm/apps/worker-*.yaml`).

---

## Синхронизация с antifraud

```bash
php yiic antifraudservice syncConfirmedPlayers   # бэкфилл подтверждённых игроков в Kafka
php yiic antifraudservice syncPayments           # реплей платежей
php yiic operationSyncBackfill <action>          # реплей операций (шлёт заголовок X-Replay)
```

Полезно, когда в antifraud нужно набить данные на stage. Проверяй результат
консьюмером Kafka — см. [../kubernetes/kafka.md](../kubernetes/kafka.md).

---

## Прочие частые команды

```bash
php yiic tournamentcache warmup
php yiic bonuses rejectExpiredPlayersBonuses
php yiic promotions newDayUpdate
php yiic bonusChain processChains
php yiic playtoearn processClicks
php yiic playtoearn processReferrals
php yiic playeridentityverification pingStatusSmartId
php yiic altenarEvents processBonus
php yiic altenarEvents processMarketingFeed
```

---

## Миграции

```bash
php yiic migrate                       # спросит подтверждение
php yiic migrate --interactive=0       # без вопросов (CI, Job)
php yiic migrate up 1                  # применить одну
php yiic migrate down 1                # откатить одну
php yiic migrate history
php yiic migrate new                   # что ещё не применено
php yiic migrate mark <version>        # пометить применённой без выполнения
php yiic migrate create add_player_flag_column
```

Применённые версии — в таблице `migration_log` (не в стандартной `tbl_migration`).

Файл миграции:

```php
class m260827_100000_add_player_flag extends CDbMigration
{
    public function safeUp()
    {
        $this->addColumn('players', 'is_flagged', 'boolean NOT NULL DEFAULT false');
    }

    public function safeDown()
    {
        $this->dropColumn('players', 'is_flagged');
    }
}
```

`safeUp`/`safeDown` работают в транзакции; `up`/`down` — нет.
В PostgreSQL DDL транзакционный, так что `safeUp` предпочтительнее.

---

## Своя консольная команда

`console/commands/MyTaskCommand.php`:

```php
<?php

class MyTaskCommand extends CConsoleCommand
{
    /**
     * Пересчитать флаги игроков.
     *
     * @param int  $limit  сколько обработать
     * @param bool $dryRun не сохранять
     */
    public function actionRecalculate($limit = 100, $dryRun = false)
    {
        /** @var PlayerFlagService $service */
        $service = ServiceContainer::get(PlayerFlagService::class);

        foreach ($service->iterate((int) $limit) as $player) {
            $service->recalculate($player, (bool) $dryRun);
            echo "player {$player->id} ok\n";
        }

        return 0;
    }
}
```

```bash
php yiic mytask recalculate --limit=500 --dryRun=1
```

Правила Yii 1, о которых легко забыть:

- имена параметров метода = имена опций (`--limit`, `--dryRun`);
- всё приходит **строками** — приводи типы явно;
- docblock метода попадает в `php yiic help mytask`;
- сервисы берутся из `ServiceContainer::get(...)` (Symfony DI поверх Yii);
- новый класс подхватывается автоматически, но после добавления зависимостей
  в DI-конфиг нужен `php yiic dicachewarmup`.

Логирование:

```php
logger()->info('Пересчёт запущен', ['limit' => $limit]);
```

---

## Тестовое окружение (`yiit`)

```bash
php yiit DICacheWarmUp --env=test
php yiit migrate --interactive=0
```

`yiit` определяет `TESTS=1` до бутстрапа, из-за чего подмешиваются конфиги
из `tests/config/` и `tests/configs/`. Тесты запускаются именно так — см.
[skg-workflow.md](skg-workflow.md).

---

## Запуск в Docker и Kubernetes

```bash
# локально
docker exec -it -w /app backend-php-1-1 php yiic migrate --interactive=0
make php-shell                                # bash в контейнер
make db-migrate                               # то же через Makefile

# stage/prod
kubectl exec -it deploy/skg-backend -- php /app/bin/console migrate --interactive=0
kubectl create job manual-migrate --from=cronjob/migration
kubectl logs -f job/manual-migrate
```

В Helm-джобах вызывается `bin/console`, а не `yiic` — бутстрап тот же.

---

## Типичные проблемы

| Симптом | Причина |
|---------|---------|
| `Unknown command` | опечатка в имени; проверь `php yiic` (без аргументов) |
| `Service "X" not found` | не прогрет DI-кэш: `php yiic dicachewarmup` |
| Изменил конфиг, поведение старое | тот же `dicachewarmup`, для нужного `--env` |
| Разные значения env локально | `.env.local` перекрывает `.env` |
| Команда «зависла» | это консьюмер, он и должен работать бесконечно |
| Опция не применилась | Yii 1 требует `--opt=value`, форма `--opt value` не работает |
| `CDbException: SQLSTATE[08006]` | не поднят postgres или неверный `APP_DATABASE_HOST` |

---

## См. также

- [skg-workflow.md](skg-workflow.md) — Makefile, Docker, тесты, линтеры
- [../symfony/console.md](../symfony/console.md) — то же для antifraud
- [../kubernetes/kafka.md](../kubernetes/kafka.md) — проверить, что события ушли
