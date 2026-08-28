# Symfony — bin/console

Ориентир: **antifraud** (Symfony 7.4, PHP 8.4+, код в `project/`).
Все команды запускаются из каталога с `bin/console` — в контейнере это `/app`.

```bash
cd ~/PhpstormProjects/antifraud
docker compose exec php-antifraud sh
php bin/console list
```

---

## Основы

```bash
php bin/console                          # список всех команд
php bin/console list doctrine            # команды одного namespace
php bin/console help doctrine:migrations:migrate
php bin/console about                    # версия, окружение, пути кэша
```

Сокращения имён работают, пока имя однозначно:

```bash
php bin/console d:m:m         # doctrine:migrations:migrate
php bin/console c:c           # cache:clear
php bin/console d:s:u         # doctrine:schema:update
```

### Глобальные флаги

| Флаг | Значение |
|------|----------|
| `--env=test` / `-e test` | окружение (`dev`, `test`, `prod`) |
| `--no-interaction` / `-n` | не задавать вопросов (обязательно в CI и Job'ах) |
| `-v` / `-vv` / `-vvv` | подробность; `-vvv` показывает stack trace |
| `-q` | тишина |
| `--no-debug` | без профайлера, быстрее |
| `--ansi` / `--no-ansi` | цвет |

```bash
php bin/console doctrine:migrations:migrate --no-interaction --env=prod
```

---

## Кэш

```bash
php bin/console cache:clear
php bin/console cache:clear --env=prod
php bin/console cache:warmup
php bin/console cache:pool:clear cache.app
php bin/console cache:pool:list
php bin/console cache:pool:prune            # выкинуть протухшее
```

Если `cache:clear` падает из-за битого кэша — снести руками:

```bash
rm -rf var/cache/dev && php bin/console cache:warmup
```

---

## Doctrine: база и схема

```bash
php bin/console doctrine:database:create
php bin/console doctrine:database:drop --force
php bin/console doctrine:database:create --env=test

# показать разницу между сущностями и реальной схемой (не применяя)
php bin/console doctrine:schema:update --dump-sql

# применить напрямую — только на dev, в обход миграций
php bin/console doctrine:schema:update --force

php bin/console doctrine:schema:validate     # маппинг vs схема
```

`doctrine:schema:validate` перед созданием миграции экономит время: сразу видно,
если маппинг сущности не совпал с БД.

---

## Doctrine: миграции

```bash
php bin/console doctrine:migrations:status
php bin/console doctrine:migrations:list

php bin/console make:migration                        # сгенерировать по diff сущностей
php bin/console doctrine:migrations:diff              # то же без MakerBundle
php bin/console doctrine:migrations:generate          # пустой шаблон

php bin/console doctrine:migrations:migrate --no-interaction
php bin/console doctrine:migrations:migrate prev      # откатить одну
php bin/console doctrine:migrations:migrate next
php bin/console doctrine:migrations:migrate 'DoctrineMigrations\Version20260801120000'

php bin/console doctrine:migrations:execute --up   'DoctrineMigrations\Version20260801120000'
php bin/console doctrine:migrations:execute --down 'DoctrineMigrations\Version20260801120000'

# посмотреть SQL, ничего не выполняя
php bin/console doctrine:migrations:migrate --dry-run

# пометить как выполненную, не запуская (когда накатили руками)
php bin/console doctrine:migrations:version --add 'DoctrineMigrations\Version20260801120000'
php bin/console doctrine:migrations:version --delete '...'
```

---

## Doctrine: запросы и данные

```bash
php bin/console doctrine:query:sql "SELECT count(*) FROM alert_incident"
php bin/console doctrine:query:dql "SELECT a FROM Domain\Alert\Entity\AlertIncident a" --limit=5

php bin/console doctrine:fixtures:load --no-interaction
php bin/console doctrine:fixtures:load --append              # не чистить таблицы
php bin/console doctrine:fixtures:load --group=alerts

php bin/console doctrine:mapping:info                        # все сущности и их состояние
php bin/console doctrine:cache:clear-metadata
php bin/console doctrine:cache:clear-query
php bin/console doctrine:cache:clear-result
```

### Полная пересборка test-БД (antifraud)

```bash
php bin/console doctrine:database:drop --force --env=test \
  && php bin/console doctrine:database:create --env=test \
  && php bin/console doctrine:migrations:migrate --no-interaction --env=test \
  && php bin/console doctrine:fixtures:load --no-interaction --env=test
```

---

## debug:* — что реально настроено

Самая полезная группа команд. Отвечает на «а что там в контейнере/конфиге».

```bash
php bin/console debug:router                     # все маршруты
php bin/console debug:router api_v1_alerts_list  # один маршрут подробно
php bin/console router:match /api/v1/antifraud/alerts --method=GET

php bin/console debug:container                            # все сервисы
php bin/console debug:container AlertIncidentRepository    # поиск по имени
php bin/console debug:container --parameters                # параметры контейнера
php bin/console debug:container --parameter=kernel.environment
php bin/console debug:container --env-vars                  # какие env использует приложение
php bin/console debug:container --show-arguments AlertHandler

php bin/console debug:autowiring                 # что можно затайпхинтить
php bin/console debug:autowiring Repository      # с фильтром

php bin/console debug:config                     # список бандлов
php bin/console debug:config doctrine            # итоговый конфиг бандла
php bin/console debug:config framework messenger # секция конфига
php bin/console config:dump-reference doctrine   # все возможные опции с дефолтами

php bin/console debug:event-dispatcher           # слушатели событий
php bin/console debug:event-dispatcher kernel.request

php bin/console debug:messenger                  # какой хендлер у какого сообщения
php bin/console debug:validator 'Domain\Alert\Entity\AlertIncident'
php bin/console debug:firewall                   # security
php bin/console debug:dotenv                     # откуда взялась каждая переменная
php bin/console debug:translation ru
php bin/console debug:twig
```

`debug:dotenv` бесценен, когда переменная «не та»: покажет, какой из
`.env`, `.env.local`, `.env.test` победил.

---

## Lint — проверка конфигов

```bash
php bin/console lint:yaml config/
php bin/console lint:yaml config/ --parse-tags
php bin/console lint:twig templates/
php bin/console lint:xliff translations/
php bin/console lint:container            # проверить корректность DI на этапе сборки
```

`lint:container` хорошо ставить в CI: ловит битые зависимости до деплоя.

---

## Messenger

Подробнее — [messenger.md](messenger.md).

```bash
php bin/console messenger:setup-transports
php bin/console messenger:consume async -vv
php bin/console messenger:stats
php bin/console messenger:failed:show
php bin/console messenger:failed:retry
php bin/console messenger:stop-workers
```

---

## Security / JWT

```bash
php bin/console security:hash-password
php bin/console lexik:jwt:generate-keypair
php bin/console lexik:jwt:generate-keypair --overwrite --no-interaction --env=test
php bin/console lexik:jwt:check-config
```

---

## MakerBundle (dev)

```bash
php bin/console make:entity
php bin/console make:migration
php bin/console make:controller
php bin/console make:command app:do-something
php bin/console make:test
php bin/console make:form
php bin/console make:validator
php bin/console make:serializer:normalizer
php bin/console make:voter
```

---

## Кастомные команды antifraud

```bash
php bin/console app:jwt:init
php bin/console devtool:admin:create

php bin/console alerts:incidents:archive-overdue
php bin/console alerts:incidents:dispatch-pending-retryable-actions
php bin/console alerts:incidents:resolve-overdue-processing-actions
php bin/console alerts:operational:check-operator-silence

php bin/console player:attribute:rebuild
php bin/console attributes:stoplist:rebuild
php bin/console attributes:ip:cleanup
```

Как всегда, полный актуальный список — `php bin/console list`.

---

## Написать свою команду

```php
<?php

declare(strict_types=1);

namespace UI\Cli\Command;

use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputArgument;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Input\InputOption;
use Symfony\Component\Console\Output\OutputInterface;
use Symfony\Component\Console\Style\SymfonyStyle;

#[AsCommand(
    name: 'app:player:recalculate',
    description: 'Пересчитать риск-скор игроков',
)]
final class RecalculatePlayerRiskCommand extends Command
{
    public function __construct(private readonly PlayerRiskService $riskService)
    {
        parent::__construct();
    }

    protected function configure(): void
    {
        $this
            ->addArgument('playerId', InputArgument::OPTIONAL, 'ID игрока; без него — все')
            ->addOption('dry-run', null, InputOption::VALUE_NONE, 'Не сохранять результат')
            ->addOption('limit', 'l', InputOption::VALUE_REQUIRED, 'Максимум игроков', '1000');
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        $io = new SymfonyStyle($input, $output);
        $limit = (int) $input->getOption('limit');

        $io->title('Пересчёт риск-скора');

        foreach ($io->progressIterate($this->riskService->iterate($limit)) as $player) {
            $this->riskService->recalculate($player, dryRun: $input->getOption('dry-run'));
        }

        $io->success('Готово');

        return Command::SUCCESS;
    }
}
```

Коды возврата: `Command::SUCCESS` (0), `Command::FAILURE` (1), `Command::INVALID` (2).
Важно для CronJob в Kubernetes — по коду решается, считать ли запуск упавшим.

### SymfonyStyle — вывод

```php
$io->title('Заголовок');
$io->section('Секция');
$io->text('Обычный текст');
$io->listing(['первый', 'второй']);
$io->table(['ID', 'Статус'], [[1, 'new'], [2, 'done']]);
$io->success('Успех');
$io->warning('Предупреждение');
$io->error('Ошибка');
$io->note('Заметка');
$io->progressStart(100);  $io->progressAdvance();  $io->progressFinish();

// интерактив (не сработает с --no-interaction)
$name = $io->ask('Имя?', 'default');
$ok = $io->confirm('Продолжить?', false);
$choice = $io->choice('Окружение', ['dev', 'prod'], 'dev');
```

Уровни вербозности в коде:

```php
if ($output->isVerbose())    { /* -v   */ }
if ($output->isVeryVerbose()){ /* -vv  */ }
if ($output->isDebug())      { /* -vvv */ }
```

---

## Запуск в разных средах

```bash
# локально в Docker
docker compose exec php-antifraud php bin/console app:jwt:init

# на stage/prod в Kubernetes
kubectl exec -it deploy/antifraud-service -- php bin/console debug:router
kubectl exec -it deploy/antifraud-service -- php bin/console doctrine:migrations:status

# разовая задача правильным Job'ом (со всем окружением CronJob)
kubectl create job manual-archive-$(date +%s) --from=cronjob/alerts-archive-overdue
kubectl logs -f job/manual-archive-<ts>
```

Долгие команды в поде лучше запускать через Job, а не `exec`: `exec` умрёт вместе
с твоим терминалом или при рестарте пода.

---

## Типичные проблемы

| Симптом | Причина |
|---------|---------|
| `Command "x" is not defined` | другое окружение (`--env`), команда `dev`-only, или не почищен кэш |
| `You have requested a non-existent service` | сервис `private` — для тестов сделай `public` в `services_test.yaml` |
| Команда видит не те переменные | `debug:dotenv` покажет, какой файл победил |
| `SQLSTATE[08006] connection refused` | запускаешь с хоста, а хост БД — имя контейнера; заходи в контейнер |
| Изменил конфиг, ничего не поменялось | `cache:clear` (в prod — обязательно) |
| Миграция «уже выполнена», а таблиц нет | таблица `doctrine_migration_versions` рассинхронизирована: `migrations:version --delete` |

---

## См. также

- [messenger.md](messenger.md) — очереди, Kafka/Rabbit транспорты
- [../phpunit/](../phpunit/) — тесты
- [../kubernetes/](../kubernetes/) — запуск команд в кластере
- [../code-quality/](../code-quality/) — ECS, PHPStan
