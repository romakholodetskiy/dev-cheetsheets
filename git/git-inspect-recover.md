# Git — раскопки в истории и восстановление

Что делать, когда «я всё сломал» или «когда и кто это сломал».

---

## `reflog` — журнал всех перемещений HEAD

Главная страховка Git. Помнит, где был HEAD, даже если коммиты уже не в ветке.
Хранится локально ~90 дней.

```bash
git reflog
git reflog show feature/x         # для конкретной ветки
git reflog --date=iso             # с нормальными датами
```

Вывод:

```
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
d4e5f6g HEAD@{1}: commit: feat: фильтры алертов
h7i8j9k HEAD@{2}: checkout: moving from main to feature/x
```

### Восстановить после `reset --hard`

```bash
git reflog                        # найти хэш до reset
git reset --hard d4e5f6g
```

### Восстановить удалённую ветку

```bash
git reflog | grep feature/AF-123
git switch -c feature/AF-123 d4e5f6g
```

### Отменить неудачный rebase / merge

```bash
git reflog
git reset --hard HEAD@{5}         # состояние до rebase
```

Или проще, если rebase был последним действием:

```bash
git reset --hard ORIG_HEAD
```

`ORIG_HEAD` Git ставит автоматически перед `merge`, `rebase`, `reset`.

---

## Найти висячие коммиты

Если reflog не помог (например, коммит был в другой ветке):

```bash
git fsck --lost-found
git fsck --unreachable --no-reflogs

# посмотреть, что за коммит
git show <hash>
git log --oneline <hash> -5
```

Восстановленные объекты падают в `.git/lost-found/`.

---

## Восстановить конкретный файл

```bash
# из последнего коммита (отменить локальные правки)
git restore path/to/file.php

# из другого коммита / ветки
git restore --source=HEAD~3 path/to/file.php
git restore --source=main path/to/file.php
git checkout main -- path/to/file.php       # старый синтаксис, работает так же

# просто посмотреть содержимое, не восстанавливая
git show HEAD~3:path/to/file.php
git show main:config/packages/doctrine.yaml
```

### Файл удалили давно, коммит неизвестен

```bash
# найти коммиты, где файл трогали (включая удаление)
git log --all --full-history --oneline -- '**/PlayerFlags.php'

# восстановить из коммита ПЕРЕД удалением
git checkout <deleting-commit>~1 -- path/to/PlayerFlags.php
```

---

## Поиск по истории

### По содержимому изменений — `-S` и `-G`

Самый недооценённый инструмент. «Когда появилась/исчезла эта строка?»

```bash
# коммиты, где число вхождений строки изменилось (добавили или удалили)
git log -S 'APP_ESB_PAYMENT_SYNC_TOPIC_NAME' --oneline

# то же, но с diff
git log -S 'calculateRiskScore' -p

# по регулярке
git log -G 'function\s+calculate\w+' --oneline

# ограничить файлом/папкой
git log -S 'kafka' --oneline -- config/
```

### По тексту сообщения

```bash
git log --grep='AF-123' --oneline
git log --grep='fix' --grep='alert' --all-match --oneline
git log --grep='hotfix' -i --oneline
```

### По автору и дате

```bash
git log --author='Ivan' --since='2 weeks ago' --oneline
git log --since='2026-08-01' --until='2026-08-20' --oneline
git log --author='Ivan' --numstat --since='1 month ago'   # сколько строк
```

### История конкретных строк файла

```bash
git log -L 40,80:src/Domain/Alert/AlertIncident.php
git log -L :calculateRiskScore:src/Service/RiskService.php   # по имени функции
```

Показывает, как менялся именно этот кусок, коммит за коммитом.

---

## `blame` — кто написал строку

```bash
git blame src/Service/RiskService.php
git blame -L 40,80 src/Service/RiskService.php      # диапазон
git blame -w src/Service/RiskService.php            # игнорировать пробелы
git blame -C -C src/Service/RiskService.php         # отслеживать перенос кода из других файлов
git blame <commit> -- file.php                       # blame на момент коммита
```

### Игнорировать «мусорные» коммиты в blame

Массовое переформатирование (ECS, Rector) забивает blame. Заведи файл со списком:

```bash
echo "a1b2c3d4e5f6  # ECS: массовое форматирование" >> .git-blame-ignore-revs
git config blame.ignoreRevsFile .git-blame-ignore-revs
git blame src/Service/RiskService.php    # теперь показывает осмысленных авторов
```

---

## `bisect` — двоичный поиск сломавшего коммита

«Месяц назад работало, сейчас нет, коммитов 200». Git найдёт нужный за ~8 шагов.

```bash
git bisect start
git bisect bad                    # текущий коммит сломан
git bisect good v1.4.0            # здесь работало (тег, хэш или ветка)

# Git чекаутит середину. Проверяешь и говоришь:
git bisect good                   # или git bisect bad
# ... повторяешь, пока не выведет "<hash> is the first bad commit"

git bisect reset                  # вернуться к исходной ветке
```

### Автоматический bisect

Если есть команда/тест, отличающий «хорошо» от «плохо» (exit code 0 = good):

```bash
git bisect start HEAD v1.4.0
git bisect run ./vendor/bin/phpunit --filter testAlertIncidentCreated
git bisect reset
```

Для skg/antifraud удобно так:

```bash
git bisect run sh -c 'cd project && ./vendor/bin/phpunit -c phpunit.dist.xml --testsuite=unit'
```

Пропустить коммит, который не собирается:

```bash
git bisect skip
```

---

## `worktree` — несколько веток одновременно

Второй рабочий каталог того же репозитория. Не надо stash'ить, чтобы глянуть хотфикс.

```bash
git worktree add ../antifraud-hotfix hotfix/AF-999
cd ../antifraud-hotfix            # полноценная копия на другой ветке

git worktree list
git worktree remove ../antifraud-hotfix
git worktree prune                # почистить записи об удалённых вручную
```

Новая ветка сразу:

```bash
git worktree add -b feature/AF-500 ../antifraud-af500 origin/main
```

Одну ветку нельзя открыть в двух worktree одновременно. `.git` во втором каталоге —
файл-ссылка, а не папка; общий объектный сторадж значит, что копия почти ничего не весит.

Полезно для: сравнить поведение двух веток, гонять долгие тесты на одной ветке,
пока работаешь в другой, собрать docker-образ с main.

---

## Что вообще изменилось между X и Y

```bash
git diff main...feature --stat            # сводка по файлам
git diff main...feature --name-status     # A/M/D по файлам
git log --oneline main..feature           # список коммитов
git log --left-right --oneline main...feature   # < только в main, > только в feature

# что есть в main, но нет в feature
git log --oneline feature..main

# коммиты, уже примененные в другой ветке (по patch-id)
git cherry -v main feature
```

---

## Кто и что менял в файле/папке

```bash
# авторы по числу коммитов
git shortlog -sn -- src/Domain/Alert/

# всё за релиз
git log --oneline v1.4.0..v1.5.0
git diff v1.4.0 v1.5.0 --stat

# самые часто меняемые файлы (кандидаты на рефакторинг)
git log --pretty=format: --name-only | sort | uniq -c | sort -rn | head -20
```

---

## Найти коммит по описанию

```bash
git rev-parse HEAD                    # хэш текущего
git rev-parse --short HEAD
git rev-parse main
git rev-parse origin/main

git describe --tags                   # ближайший тег + смещение
git name-rev --name-only <hash>       # в какой ветке этот коммит
git branch --contains <hash>          # какие ветки содержат коммит
git tag --contains <hash>             # в какие релизы вошёл
```

Синтаксис ссылок:

| Запись | Значение |
|--------|----------|
| `HEAD` | текущий коммит |
| `HEAD~3` | на 3 коммита назад по первому родителю |
| `HEAD^` | первый родитель |
| `HEAD^2` | второй родитель (у merge-коммита) |
| `HEAD@{2}` | по reflog |
| `HEAD@{yesterday}` | где HEAD был вчера |
| `main@{upstream}` / `@{u}` | отслеживаемая ветка |
| `:/fix alert` | последний коммит, чьё сообщение начинается с текста |

---

## Восстановление типовых ситуаций

| Ситуация | Решение |
|----------|---------|
| Сделал `reset --hard`, потерял коммиты | `git reflog` → `git reset --hard <hash>` |
| Удалил ветку с работой | `git reflog` → `git switch -c branch <hash>` |
| Rebase всё испортил | `git reset --hard ORIG_HEAD` |
| Закоммитил не в ту ветку | `git reset --soft HEAD~1`, `git stash`, `git switch right`, `git stash pop` |
| Запушил не в ту ветку | `git push origin +<good-hash>:branch` (осторожно) или `git revert` |
| Закоммитил секрет | переписать историю (`git filter-repo`) + **сменить сам секрет** |
| Забыл файл в коммит | `git add file && git commit --amend --no-edit` |
| Нужно разделить коммит | `git reset HEAD~1`, затем `git add -p` частями |
| Случайно `git clean -fd` | не восстановить — untracked файлов Git не знал |
| Конфликт при cherry-pick | правка → `git add` → `git cherry-pick --continue` |

### Коммит ушёл не в ту ветку (ещё не запушен)

```bash
git switch correct-branch
git cherry-pick <hash>            # перенести коммит сюда

git switch wrong-branch
git reset --hard HEAD~1           # убрать оттуда
```

### Разделить один коммит на два

```bash
git reset HEAD~1                  # коммит убран, изменения в рабочей копии
git add -p                        # набрать первую часть
git commit -m "feat: часть 1"
git add -A
git commit -m "feat: часть 2"
```

---

## Чего Git не восстановит

- Файлы, которые **никогда не были** в индексе или коммите (`git clean -fd`, untracked).
- Изменения, потерянные `git checkout -- file` / `git restore file`.
- Stash после `git stash drop` — почти всегда, но попробуй `git fsck --unreachable`.

Отсюда практическое правило: перед рискованной операцией сделай коммит-заглушку
или `git stash push -u`, тогда всё будет доставаемо через reflog.

```bash
git commit -am "wip: перед рискованным rebase"
```

---

## Полезные настройки для раскопок

```bash
git config --global alias.lg "log --oneline --graph --all --decorate -20"
git config --global alias.last "log -1 HEAD --stat"
git config --global alias.unstage "restore --staged"
git config --global alias.wip "commit -am 'wip'"
git config --global alias.amend "commit --amend --no-edit"
git config --global alias.who "shortlog -sn --no-merges"

# автоисправление опечаток в командах (через 1 сек)
git config --global help.autocorrect 10

# помнить разрешения конфликтов и применять автоматически
git config --global rerere.enabled true
```

`rerere` (reuse recorded resolution) особенно выручает при долгих rebase:
один и тот же конфликт разрешается вручную только один раз.

---

## См. также

- [git-commands.md](git-commands.md) — базовые команды и флаги
- [git-workflow.md](git-workflow.md) — типовые сценарии
- [git-phpstorm-to-cli.md](git-phpstorm-to-cli.md) — UI шторма → CLI
