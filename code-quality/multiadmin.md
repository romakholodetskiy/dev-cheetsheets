# multiadmin_2 — code quality

Проект: `~/PhpstormProjects/multiadmin_2`  
Код приложения: `project/` (Symfony)  
PHP: **8.4** (`project/composer.json`)  
Бинарники: `project/vendor/bin/`  
Docker: сервис `php-multiadmin`, рабочая директория `/app`

## Инструменты

| Инструмент | Бинарник | Конфиг | В CI | Назначение |
|-----------|----------|--------|------|------------|
| **ECS** | `vendor/bin/ecs` | `project/ecs.php` | boilerplate CI | Форматирование, unused `use` |
| **PHPStan** | `vendor/bin/phpstan` | `project/phpstan.neon` | boilerplate CI | Статический анализ, level **1** |
| **PHPUnit** | `vendor/bin/phpunit` | `project/phpunit.xml.dist` | boilerplate CI | Тесты |

В `require-dev`: `symplify/easy-coding-standard`, `phpstan/phpstan`, `phpunit/phpunit`.

Отдельного `Makefile`-таргета для ECS/PHPStan **нет** — только `make test` для PHPUnit.

## ECS — что проверяет сейчас

Конфиг: `project/ecs.php`

```php
ECSConfig::configure()
    ->withPaths([
        __DIR__ . '/config',
        __DIR__ . '/fixtures',
        __DIR__ . '/public',
        __DIR__ . '/src',
        __DIR__ . '/tests',
    ])
    ->withRules([
        NoUnusedImportsFixer::class,
    ]);
```

**Важно:** наборы PSR-12 (`withPreparedSets`) **закомментированы**. Сейчас ECS в основном
убирает неиспользуемые `use`. Полный PSR-12 пока не включён — при необходимости
раскомментировать `withPreparedSets` по одному (как советует конфиг).

Пути покрывают весь `src/`, `tests/`, `config/`.

## PHPStan

Конфиг: `project/phpstan.neon`

```yaml
parameters:
    level: 1
    paths:
        - src
```

Минимальный уровень, только `src/`.

## Docker / Makefile

```bash
cd ~/PhpstormProjects/multiadmin_2

make up          # docker compose up -d
make sh          # shell в php-multiadmin
make test        # phpunit в контейнере
make exec CMD="vendor/bin/ecs check"   # любая команда в контейнере
```

Контейнер `php-multiadmin` монтирует `./project:/app`.

## Базовые команды (локально, из `project/`)

```bash
cd ~/PhpstormProjects/multiadmin_2/project

# ECS
vendor/bin/ecs check
vendor/bin/ecs check --fix

# PHPStan
vendor/bin/phpstan analyse -c phpstan.neon

# PHPUnit
vendor/bin/phpunit
# или через Docker:
cd .. && make test
```

## Базовые команды (в Docker)

```bash
cd ~/PhpstormProjects/multiadmin_2

make exec CMD="vendor/bin/ecs check"
make exec CMD="vendor/bin/ecs check --fix"
make exec CMD="vendor/bin/phpstan analyse -c phpstan.neon"
make test
make test FILTER='--filter SomeTest'
```

## Только изменённые файлы

### Локально (из `project/`)

```bash
cd ~/PhpstormProjects/multiadmin_2/project

# все незакоммиченные
git diff --name-only --diff-filter=ACMR HEAD -- '*.php' \
  | xargs -r vendor/bin/ecs check --fix

# только staged
git diff --cached --name-only --diff-filter=ACMR -- '*.php' \
  | xargs -r vendor/bin/ecs check --fix

# vs master (для PR)
git diff --name-only --diff-filter=ACMR origin/master...HEAD -- '*.php' \
  | xargs -r vendor/bin/ecs check --fix
```

### PHPStan по изменениям

```bash
git diff --name-only --diff-filter=ACMR HEAD -- '*.php' \
  | xargs -r vendor/bin/phpstan analyse -c phpstan.neon
```

### В Docker

```bash
cd ~/PhpstormProjects/multiadmin_2

FILES=$(cd project && git diff --name-only --diff-filter=ACMR HEAD -- '*.php' | tr '\n' ' ')
make exec CMD="vendor/bin/ecs check --fix $FILES"
```

Или из shell контейнера:

```bash
make sh
cd /app
git diff --name-only --diff-filter=ACMR HEAD -- '*.php' | xargs -r vendor/bin/ecs check --fix
```

## Рекомендуемый workflow перед коммитом

```bash
cd ~/PhpstormProjects/multiadmin_2/project

git diff --cached --name-only --diff-filter=ACMR -- '*.php' \
  | xargs -r vendor/bin/ecs check --fix

git diff --cached --name-only --diff-filter=ACMR -- '*.php' \
  | xargs -r vendor/bin/phpstan analyse -c phpstan.neon

git add -u
```

## Git alias (опционально)

Из `project/` (где `.git` репозитория multiadmin):

```bash
git config alias.ecs-fix '!f() { git diff --name-only --diff-filter=ACMR HEAD -- "*.php" | xargs -r vendor/bin/ecs check --fix; }; f'
```

## Структура кода (для ориентира)

| Слой | Namespace / путь |
|------|------------------|
| UI (HTTP) | `UI\Http\Controller\V1/` |
| Application | `Application/` |
| Domain | `Domain/` |
| Infrastructure | `Infrastructure/` (Operator API, Repository, …) |

Пример недавнего кода (player support):

- `src/UI/Http/Controller/V1/PlayerController.php` — REST endpoints
- `src/Infrastructure/Operator/Api/Request/*Request.php` — клиент к callback монолита
- `src/Domain/Player/Entity/Player.php` — сущность

## Типичные проверки по задаче

Только player/operator файлы из diff:

```bash
git diff --name-only HEAD -- '*.php' \
  | grep -E 'Player|Operator/Api' \
  | xargs -r vendor/bin/ecs check --fix
```

## Отличия от SKG

| | SKG | multiadmin_2 |
|---|-----|--------------|
| PHP | 7.4 | 8.4 |
| ECS sets | PSR-12 + много правил | пока только `NoUnusedImports` |
| PHPStan level | 5 | 1 |
| Запуск | локально `./common/vendor/bin/` | локально или `make exec` в Docker |
| Callback | `callback/modules/multiadmin/` | `Infrastructure/Operator/Api/` → HTTP на монолит |

## Включить полный PSR-12 (когда понадобится)

В `project/ecs.php` раскомментировать по одному:

```php
->withPreparedSets(
    spaces: true,
    namespaces: true,
    // docblocks: true,
    // arrays: true,
    // comments: true,
)
```

После каждого шага: `vendor/bin/ecs check --fix`, коммит, повторить.
Так проще, чем включить всё сразу на большой кодовой базе.
