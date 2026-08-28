# Code Quality — линтеры и статический анализ

Шпаргалки по инструментам проверки кода в проектах SKG. Что есть, как запускать
и **как применять только к изменённым файлам** (perfect для прекоммита / перед PR).

| Файл | Проект | PHP | Главные инструменты |
|------|--------|-----|---------------------|
| [skg.md](skg.md) | `skg` (монолит, Yii) | 7.4 | ECS, PHPStan (lvl 5), PHPMD, parallel-lint, PHPUnit |
| [multiadmin.md](multiadmin.md) | `multiadmin_2` (Symfony 7.3) | 8.4 | ECS, PHPStan (lvl 1), PHPUnit |

## TL;DR — проверить только свои изменения

```bash
# SKG (запуск из корня репо skg)
git diff --name-only --diff-filter=ACMR HEAD -- '*.php' \
  | xargs -r ./common/vendor/bin/ecs check --fix

# multiadmin (запуск из multiadmin_2/project)
git diff --name-only --diff-filter=ACMR HEAD -- '*.php' \
  | xargs -r vendor/bin/ecs check --fix
```

`--diff-filter=ACMR` = Added / Copied / Modified / Renamed (без удалённых).
`xargs -r` не запустит команду, если список пуст.

## Что есть общего

- **ECS** (`symplify/easy-coding-standard`) — единый форматтер-стандарт обоих проектов
  (обёртка над PHP-CS-Fixer + PHP_CodeSniffer). Именно он, а не `phpcs`, считается
  эталоном. `check` — проверка, `check --fix` — автоисправление.
- **PHPStan** — статический анализатор типов/ошибок. Конфиг `phpstan.neon`.

## Эталон именно ECS

В `skg` `phpcs` идёт как транзитивная зависимость, но в CI его нет.
Не путай вывод `phpcs --standard=PSR12` с реальным стандартом проекта — правила
заданы в `ecs.php` (PSR-12 + ARRAY + STRICT + NAMESPACES + no-unused-imports и т.д.).

См. также: [../git/](../git/), [../docker/](../docker/).
