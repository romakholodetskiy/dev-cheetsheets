# Git — команды, ветки, merge, флаги

## Настройка (один раз)

```bash
git config --global user.name "Имя"
git config --global user.email "email@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false          # pull = merge (по умолчанию у многих)
git config --global core.editor "nano"         # или code --wait, vim
git config --list
```

Локально только для репо: `git config user.email "..."` (без `--global`).

---

## Статус и история

```bash
git status                    # что изменено
git status -sb                # коротко + ветка
git diff                      # unstaged изменения
git diff --staged             # staged (было --cached)
git diff main...feature       # diff между ветками (трёхточие = с merge-base)
git diff main..feature        # diff от tip main до tip feature

git log --oneline -20
git log --oneline --graph --all --decorate   # дерево веток
git log -p -1                 # последний коммит с патчем
git log --author="name" --since="2 weeks ago"
git show <commit>             # один коммит
git blame file.php            # кто менял строки
```

| Флаг | Значение |
|------|----------|
| `--oneline` | короткий hash + message |
| `--graph` | ASCII-граф веток |
| `--all` | все ветки |
| `--decorate` | имена веток/tags |
| `-n` | лимит коммитов |
| `-p` | показать diff |
| `--follow` | история с переименованием файла |

---

## Добавление и коммит

```bash
git add file.php              # в stage
git add -p                    # интерактивно по кускам
git add -A                    # все изменения (включая удаления)
git add -u                    # только tracked файлы

git commit -m "feat: описание"
git commit -am "fix: ..."       # add tracked + commit (новые файлы не включит!)
git commit --amend              # изменить последний коммит (message / состав)
git commit --amend --no-edit    # amend без смены сообщения
```

| Флаг | Значение |
|------|----------|
| `-m` | message |
| `-a` | только изменённые **уже в git** файлы |
| `--amend` | переписать HEAD (не пушить если уже на remote!) |
| `--no-verify` | пропустить hooks (осторожно) |

---

## Ветки

```bash
git branch                    # список локальных
git branch -a                 # локальные + remote
git branch -vv                # + tracking + последний коммит
git branch feature/foo        # создать
git branch -d feature/foo     # удалить (merged)
git branch -D feature/foo     # удалить принудительно

git switch feature/foo        # переключиться (Git 2.23+)
git switch -c feature/foo     # создать и переключиться
git checkout feature/foo      # старый синоним switch
git checkout -b feature/foo   # создать и переключиться

git switch -                    # предыдущая ветка
```

| Команда | Когда |
|---------|--------|
| `switch` | переключение ветки (рекомендуется) |
| `checkout` | переключение + старые сценарии |
| `-c` / `-b` | новая ветка |

---

## Remote

```bash
git remote -v
git fetch origin              # скачать коммиты, не менять рабочую копию
git fetch origin --prune        # удалить ссылки на удалённые remote-ветки
git pull origin main          # fetch + merge
git pull --rebase origin main # fetch + rebase

git push origin feature/foo
git push -u origin feature/foo   # первый push + upstream
git push                        # если upstream уже есть
git push --force-with-lease     # force безопаснее (если remote не ушёл вперёд)
git push --force                # опасно, перезаписывает remote
```

| Флаг | Значение |
|------|----------|
| `-u` / `--set-upstream` | связать ветку с remote |
| `--prune` | почистить stale remote branches |
| `--force-with-lease` | push только если remote = твой последний fetch |
| `--force` | перезаписать remote ветку |

---

## Merge

```bash
git switch main
git pull origin main
git merge feature/foo           # merge commit (если не fast-forward)
git merge --no-ff feature/foo # всегда merge commit
git merge --ff-only feature/foo # только fast-forward, иначе ошибка
git merge --abort               # отменить merge при конфликте
```

| Тип | Что происходит |
|-----|----------------|
| **Fast-forward** | main просто сдвигается на feature (линейно) |
| **Merge commit** | коммит с двумя родителями |
| **Конфликт** | правишь файлы → `git add` → `git commit` |

После merge:
```bash
git branch -d feature/foo
git push origin main
```

---

## Rebase

```bash
git switch feature/foo
git rebase main                 # переложить коммиты поверх main
git rebase -i main              # интерактивный (squash, reorder, edit)
git rebase --abort
git rebase --continue           # после разрешения конфликтов
git push --force-with-lease     # после rebase история изменилась
```

| Флаг | Значение |
|------|----------|
| `-i` | interactive: pick, squash, fixup, drop |
| `--abort` | откат rebase |
| `--continue` | после fix конфликтов |

**Правило:** не rebase ветки, которые уже пушили и используют другие (общий main).

---

## Stash

```bash
git stash                       # спрятать изменения
git stash push -m "wip feature"
git stash list
git stash show -p stash@{0}
git stash pop                   # применить и удалить
git stash apply stash@{0}       # применить, stash оставить
git stash drop stash@{0}
git stash clear
```

---

## Откат и восстановление

```bash
git restore file.php            # отменить изменения в файле (unstaged)
git restore --staged file.php   # убрать из stage
git restore --source=HEAD~1 file.php   # взять версию из коммита

git reset --soft HEAD~1         # отменить коммит, изменения в stage
git reset --mixed HEAD~1        # отменить коммит, изменения unstaged (default)
git reset --hard HEAD~1         # отменить коммит и выкинуть изменения (опасно)

git revert <commit>             # новый коммит, отменяющий старый (безопасно для shared)
```

| reset | Коммит | Рабочая копия | Stage |
|-------|--------|---------------|-------|
| `--soft` | откат | сохранены | staged |
| `--mixed` | откат | сохранены | unstaged |
| `--hard` | откат | **удалены** | — |

---

## Cherry-pick

```bash
git cherry-pick <commit-hash>    # один коммит в текущую ветку
git cherry-pick A..B            # диапазон (B не включается)
git cherry-pick --abort
```

---

## Теги

```bash
git tag v1.0.0
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0
git push origin --tags
```

---

## Полезные флаги (глобально)

```bash
git -C /path/to/repo status    # команда в другом репо
git --no-pager log -5           # без less
git clean -fd                   # удалить untracked файлы/папки (осторожно!)
git clean -fdn                  # dry-run — что удалит
```

---

## .gitignore

```gitignore
/vendor/
/node_modules/
.env
.idea/
*.log
.DS_Store
```

```bash
git rm --cached file            # перестать track, файл на диске оставить
```

---

## Алиасы (опционально)

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all --decorate -20"
```

```bash
git lg
```
