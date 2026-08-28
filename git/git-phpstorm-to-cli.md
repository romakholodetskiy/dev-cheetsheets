# PhpStorm → git CLI: что я кликал → что печатать

Перевод действий из UI шторма в команды. Порядок — как в меню и в окне Git.

---

## Панель Commit (Cmd+0)

| В PhpStorm | В терминале |
|-----------|-------------|
| Список Changes | `git status -sb` |
| Галочка у файла (включить в коммит) | `git add path/to/file.php` |
| Снять галочку | `git restore --staged path/to/file.php` |
| Двойной клик по файлу → diff | `git diff path/to/file.php` |
| Diff уже застейдженного | `git diff --staged path/to/file.php` |
| Кнопка **Commit** | `git commit -m "feat: ..."` |
| **Commit and Push** | `git commit -m "..." && git push` |
| **Amend commit** (галочка) | `git commit --amend` |
| Amend без смены сообщения | `git commit --amend --no-edit` |
| Выбрать отдельные строки для коммита | `git add -p path/to/file.php` |
| Unversioned Files | `git status --porcelain \| grep '^??'` |
| Правый клик → **Rollback** | `git restore path/to/file.php` |
| Rollback всего | `git restore .` |
| Правый клик → **Add to .gitignore** | добавить строку в `.gitignore` вручную |

`git add -p` — интерактивный режим: `y` взять кусок, `n` пропустить, `s` разбить мельче,
`e` править вручную, `q` выйти.

---

## Ветки (виджет ветки внизу справа)

| В PhpStorm | В терминале |
|-----------|-------------|
| Branches → **New Branch** | `git switch -c feature/AF-123` |
| Клик по ветке → **Checkout** | `git switch feature/AF-123` |
| Checkout удалённой ветки | `git switch feature/AF-123` (Git сам создаст tracking) |
| Явно от remote | `git switch -c feature/x origin/feature/x` |
| **Rename** | `git branch -m new-name` |
| **Delete** | `git branch -d feature/old` |
| Delete принудительно | `git branch -D feature/old` |
| Удалить remote-ветку | `git push origin --delete feature/old` |
| Список веток | `git branch -vv` |
| **Update Project** (Cmd+T) | `git pull --rebase` или `git pull` |
| **Push** (Cmd+Shift+K) | `git push` / `git push -u origin HEAD` |
| **Fetch** | `git fetch --all --prune` |
| Быстрое переключение назад | `git switch -` |

`git push -u origin HEAD` — пушит текущую ветку под тем же именем, не надо печатать имя.

---

## Merge и Rebase

| В PhpStorm | В терминале |
|-----------|-------------|
| Branches → **Merge into Current** | `git merge feature/x` |
| Branches → **Rebase Current onto Selected** | `git rebase main` |
| **Pull into Current using Rebase** | `git pull --rebase origin main` |
| **Interactively Rebase from Here** (в логе) | `git rebase -i <commit>~1` |
| Abort при конфликте | `git merge --abort` / `git rebase --abort` |
| Continue после разрешения | `git add .` + `git rebase --continue` |
| **Squash Commits** (в логе) | `git rebase -i HEAD~3`, поменять `pick` → `squash` |
| **Drop Commit** | `git rebase -i`, строку → `drop` |
| **Edit Commit Message** (в логе) | `git rebase -i`, строку → `reword` |

Интерактивный rebase — команды в редакторе:

```
pick   a1b2c3  feat: первый
squash d4e5f6  fix: опечатка       # склеить с предыдущим, сообщения объединить
fixup  g7h8i9  fix: ещё опечатка   # склеить, сообщение выбросить
reword j1k2l3  feat: второй        # поменять сообщение
edit   m4n5o6  feat: третий        # остановиться и поправить содержимое
drop   p7q8r9  wip                 # выбросить коммит
```

Строки можно менять местами — порядок коммитов изменится.

---

## Разрешение конфликтов (окно Merge)

| В PhpStorm | В терминале |
|-----------|-------------|
| Список конфликтных файлов | `git status` (секция `Unmerged paths`) или `git diff --name-only --diff-filter=U` |
| **Accept Yours** | `git checkout --ours file.php` |
| **Accept Theirs** | `git checkout --theirs file.php` |
| **Merge…** (трёхпанельный редактор) | `git mergetool` или правка руками |
| Пометить как разрешённый | `git add file.php` |
| Завершить merge | `git commit` |
| Завершить rebase | `git rebase --continue` |

Осторожно: при **rebase** значения `--ours` и `--theirs` меняются местами
(«ours» = ветка, на которую перекладываем). При сомнениях правь руками.

Убрать маркеры `<<<<<<<`, `=======`, `>>>>>>>` полностью — иначе они уедут в коммит:

```bash
rg -n '^(<{7}|={7}|>{7})' --glob '!.git'
```

---

## Shelve / Stash

PhpStorm различает Shelf (свой формат) и Stash (git). В CLI — только stash.

| В PhpStorm | В терминале |
|-----------|-------------|
| **Shelve Changes** / Stash Changes | `git stash push -m "wip: фильтры"` |
| Включая untracked-файлы | `git stash push -u -m "wip"` |
| Только выбранные файлы | `git stash push -m "wip" path/to/file.php` |
| Список Shelf/Stash | `git stash list` |
| **Unshelve** / Unstash (с удалением) | `git stash pop` |
| Применить, оставив в стеше | `git stash apply stash@{0}` |
| Посмотреть содержимое | `git stash show -p stash@{0}` |
| Удалить | `git stash drop stash@{0}` |
| Очистить всё | `git stash clear` |
| Создать ветку из стеша | `git stash branch feature/x stash@{0}` |

---

## Git Log (вкладка Git, Alt+9)

| В PhpStorm | В терминале |
|-----------|-------------|
| Дерево коммитов | `git log --oneline --graph --all --decorate` |
| Фильтр по автору | `git log --author="Ivan"` |
| Фильтр по дате | `git log --since="2 weeks ago" --until="yesterday"` |
| Фильтр по ветке | `git log feature/x` |
| Поиск по тексту коммита | `git log --grep="AF-123"` |
| Поиск по содержимому изменений | `git log -S 'functionName'` |
| Клик по коммиту → изменённые файлы | `git show --stat <commit>` |
| Клик по коммиту → полный diff | `git show <commit>` |
| **Copy Revision Number** | `git rev-parse HEAD` |
| **Cherry-Pick** | `git cherry-pick <commit>` |
| **Revert Commit** | `git revert <commit>` |
| **Reset Current Branch to Here** → Soft | `git reset --soft <commit>` |
| … → Mixed | `git reset --mixed <commit>` |
| … → Hard | `git reset --hard <commit>` |
| **Create Branch from Here** | `git switch -c new-branch <commit>` |
| **New Tag** | `git tag -a v1.0.0 <commit> -m "Release"` |
| **Checkout Revision** (detached HEAD) | `git checkout <commit>` |
| Показать только мои коммиты в ветке | `git log --oneline origin/main..HEAD` |

---

## Сравнение (Compare)

| В PhpStorm | В терминале |
|-----------|-------------|
| **Compare with Branch** | `git diff main` |
| Compare with Branch, только имена | `git diff --name-only main` |
| **Compare with Latest Repository Version** | `git diff origin/main` |
| Что уйдёт в MR | `git diff origin/main...HEAD` |
| Список коммитов, которые уйдут в MR | `git log --oneline origin/main..HEAD` |
| **Show Diff** между двумя коммитами | `git diff <c1> <c2>` |
| Compare файла между ветками | `git diff main feature/x -- path/to/file.php` |
| Открыть файл из другой ветки | `git show main:path/to/file.php` |

Разница `..` и `...`:

| Синтаксис | Что показывает |
|-----------|----------------|
| `git diff main..feature` | разница между кончиками веток |
| `git diff main...feature` | **только изменения feature** от точки расхождения — это и есть diff в MR |

---

## Annotate / History

| В PhpStorm | В терминале |
|-----------|-------------|
| Правый клик по номерам строк → **Annotate with Git Blame** | `git blame path/to/file.php` |
| Blame по диапазону строк | `git blame -L 40,80 path/to/file.php` |
| Blame, игнорируя переформатирование | `git blame -w -C path/to/file.php` |
| **Show History** для файла | `git log --follow -p -- path/to/file.php` |
| History, только сообщения | `git log --oneline --follow -- path/to/file.php` |
| **Show History for Selection** | `git log -L 40,80:path/to/file.php` |
| История удалённого файла | `git log --all --full-history -- path/to/deleted.php` |
| Вернуть удалённый файл | `git checkout <commit>~1 -- path/to/deleted.php` |

`git log -L` — очень полезная и малоизвестная команда: покажет всю историю
изменений именно этих строк.

---

## Local History (это не git!)

Local History шторма — его собственная фича, в git её нет. Ближайшие аналоги:

| Ситуация | Команда |
|----------|---------|
| Откатить незакоммиченное | `git restore file.php` |
| Найти «потерянный» коммит | `git reflog` |
| Найти оборванные коммиты | `git fsck --lost-found` |
| Восстановить после `reset --hard` | `git reflog` + `git reset --hard <hash>` |

Подробнее — [git-inspect-recover.md](git-inspect-recover.md).

---

## Остальное

| В PhpStorm | В терминале |
|-----------|-------------|
| VCS → **Clone** | `git clone git@gitlab...:group/repo.git` |
| Clone с подмодулями | `git clone --recurse-submodules <url>` |
| **Manage Remotes** | `git remote -v`, `git remote add origin <url>` |
| **Create Patch** | `git diff > my.patch` / `git format-patch -1` |
| **Apply Patch** | `git apply my.patch` / `git am my.patch` |
| Настройки → Git User | `git config user.name` / `user.email` |
| Открыть проект в новом окне из ветки | `git worktree add ../repo-hotfix hotfix/x` |

`git worktree` — то, чего в UI шторма толком нет: два рабочих каталога одного репо
одновременно, без stash и переключений. См. [git-inspect-recover.md](git-inspect-recover.md).

---

## Типовое флоу задачи целиком в CLI

```bash
git switch main
git pull --rebase
git switch -c feature/AF-123-alert-filters

# ... работа ...
git add -p                                  # выбираем, что коммитим
git commit -m "feat(alerts): фильтр по статусу инцидента"

# подтянуть свежий main
git fetch origin
git rebase origin/main                      # конфликты → правка → git rebase --continue

# проверить, что уйдёт в MR
git log --oneline origin/main..HEAD
git diff origin/main...HEAD --stat

git push -u origin HEAD
# → ссылка на создание MR появится прямо в выводе push
```

---

## См. также

- [git-commands.md](git-commands.md) — справочник команд и флагов
- [git-workflow.md](git-workflow.md) — типовые сценарии
- [git-inspect-recover.md](git-inspect-recover.md) — reflog, bisect, поиск по истории
