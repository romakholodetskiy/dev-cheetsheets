# SKG — code quality

Проект: `~/PhpstormProjects/skg`  
PHP: **7.4** (`composer.json`: `"php": "^7.4"`)  
Бинарники: `./common/vendor/bin/` (запуск из корня репо)

## Инструменты

| Инструмент | Бинарник | Конфиг | CI (` .gitlab/app_test.yaml`) | Назначение |
|-----------|----------|--------|-------------------------------|------------|
| **ECS** | `common/vendor/bin/ecs` | `ecs.php` | `test_ecs` | PSR-12, форматирование, unused `use` |
| **PHPStan** | `common/vendor/bin/phpstan` | `phpstan.neon` | `test_phpstan` | Статический анализ, level **5** |
| **PHPMD** | `common/vendor/bin/phpmd` | `phpmd.xml` | `test_phpmd` | Mess detector (узкий scope в CI) |
| **parallel-lint** | `common/vendor/bin/parallel-lint` | — | `test_lint_syntax` | Синтаксис PHP |
| **PHPUnit** | `./phpunit-ci.sh` | — | `test_phpunit` | Тесты |
| **Rector** | `common/vendor/bin/rector` | `rector.php` | закомментирован | Рефакторинг (не в CI) |

> `phpcs` / `phpcbf` в vendor есть, но **в CI не используются**. Для стиля — только ECS.

## ECS — что проверяет

Конфиг: `ecs.php`

- **Пути по умолчанию:** `common/services/` (остальное закомментировано)
- **Sets:** `PSR_12`, `ARRAY`, `CONTROL_STRUCTURES`, `NAMESPACES`, `DOCBLOCK`, `COMMENTS`, `STRICT`
- **Правила:** `NoUnusedImportsFixer` (удаляет неиспользуемые `use`)
- **Кэш:** `.ecs_cache`

### Важно: skip-папки

В `ecs.php` в `skip` попадает, в частности, `common/services/players/`.
При полном `./common/vendor/bin/ecs check` **новые handlers в players не проверяются**.

Но если передать путь к файлу **явно** (через `git diff | xargs`), ECS всё равно
отработает — skip не мешает точечному запуску.

Аналогично в `phpstan.neon`: `common/services/players/*` в `excludePaths`, но явный
путь к файлу в `phpstan analyse` работает.

## Базовые команды

```bash
cd ~/PhpstormProjects/skg

# ECS — проверка (как в CI)
./common/vendor/bin/ecs check

# ECS — автоисправление
./common/vendor/bin/ecs check --fix

# PHPStan (как в CI)
./common/vendor/bin/phpstan analyse -c phpstan.neon

# Синтаксис (как в CI)
./common/vendor/bin/parallel-lint common --exclude common/vendor

# PHPUnit (как в CI, обычно в Docker-образе)
./phpunit-ci.sh
```

## Только изменённые файлы

### Все незакоммиченные (staged + unstaged)

```bash
cd ~/PhpstormProjects/skg

git diff --name-only --diff-filter=ACMR HEAD -- '*.php' \
  | xargs -r ./common/vendor/bin/ecs check --fix
```

### Только staged (перед коммитом)

```bash
git diff --cached --name-only --diff-filter=ACMR -- '*.php' \
  | xargs -r ./common/vendor/bin/ecs check --fix
```

### Относительно ветки (всё в PR vs `origin/master`)

```bash
git diff --name-only --diff-filter=ACMR origin/master...HEAD -- '*.php' \
  | xargs -r ./common/vendor/bin/ecs check --fix
```

### PHPStan только по изменениям

```bash
git diff --name-only --diff-filter=ACMR HEAD -- '*.php' \
  | xargs -r ./common/vendor/bin/phpstan analyse -c phpstan.neon
```

### Синтаксис только по изменениям

```bash
git diff --name-only --diff-filter=ACMR HEAD -- '*.php' \
  | xargs -r ./common/vendor/bin/parallel-lint
```

### Один файл / папка вручную

```bash
./common/vendor/bin/ecs check --fix common/services/players/Application/CommandHandler/MyHandler.php

./common/vendor/bin/ecs check --fix callback/modules/multiadmin/controllers/PlayerController.php
```

> `callback/`, `backend/`, `api/` не в дефолтных путях ECS — для них **только явный путь**
> или `git diff | xargs`.

## Рекомендуемый workflow перед коммитом

```bash
cd ~/PhpstormProjects/skg

# 1. Стиль + unused use
git diff --cached --name-only --diff-filter=ACMR -- '*.php' \
  | xargs -r ./common/vendor/bin/ecs check --fix

# 2. Статика (опционально, может быть шумно на legacy)
git diff --cached --name-only --diff-filter=ACMR -- '*.php' \
  | xargs -r ./common/vendor/bin/phpstan analyse -c phpstan.neon

# 3. Добавить автофиксы в staged
git add -u
```

## Git alias (опционально)

```bash
git config alias.ecs-fix '!f() { git diff --name-only --diff-filter=ACMR HEAD -- "*.php" | xargs -r ./common/vendor/bin/ecs check --fix; }; f'
git config alias.ecs-staged '!f() { git diff --cached --name-only --diff-filter=ACMR -- "*.php" | xargs -r ./common/vendor/bin/ecs check --fix; }; f'
```

Использование: `git ecs-fix` / `git ecs-staged` (из корня `skg`).

## PHPStan — scope

- **level:** 5
- **paths:** `common/services`
- **excludePaths:** почти все подпапки `common/services/*`, включая `players/`
- **scanDirectories:** `common/models`, `common/components`, Yii framework и др.

На практике PHPStan в CI гоняется по всему конфигу; для нового кода в `players/`
удобнее точечный запуск через `git diff | xargs`.

## PHPMD — scope в CI

В CI проверяется только узкий набор:

```bash
./common/vendor/bin/phpmd common/services/{affiliate,CardVerifier,Common,tracer}/* text phpmd.xml
```

Для своих файлов в `players/` PHPMD в CI **не запускается**.

## Что ECS исправляет автоматически

- PSR-12: скобки, пробелы, `function foo(` без пробела перед `(`
- `try {`, `if (` — пробелы после ключевых слов
- `): ReturnType` без пробела перед `:`
- Неиспользуемые `use`
- Короткий синтаксис массивов `[]`
- Trailing commas (где правила разрешают)

## Что ECS не исправит / ограничения PHP 7.4

- Явная передача `null` во 2-й аргумент, когда нужен 3-й:
  `new Result(false, null, $exception)` — на PHP 7.4 без named arguments убрать нельзя
- `new PlayerUpdateEvent($player, [], $adminId)` — `[]` обязателен, чтобы передать `$adminId`
- `sendErrorResponse($msg, $code, [], $httpCode)` — `[]` обязателен для 4-го аргумента

## Типичные пути нового кода (multiadmin support)

| Слой | Путь |
|------|------|
| Callback API | `callback/modules/multiadmin/controllers/PlayerController.php` |
| Command handlers | `common/services/players/Application/CommandHandler/` |
| Commands / Results | `common/services/players/Application/Command/` |
| DI | `common/configs/services/players.yaml` |
| Backend (legacy admin) | `backend/modules/players/controllers/PlayersItemsController.php` |

Пример проверки всего diff по задаче:

```bash
git diff --name-only HEAD -- '*.php' \
  | grep -E 'multiadmin|players/Application' \
  | xargs -r ./common/vendor/bin/ecs check --fix
```
