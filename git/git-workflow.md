# Git — типовые сценарии

## Новая фича

```bash
git switch main
git pull origin main
git switch -c feature/TASK-123-short-name
# ... правки ...
git add -A
git commit -m "feat: описание задачи"
git push -u origin feature/TASK-123-short-name
# → создать MR/PR в GitLab/GitHub
```

---

## Обновить feature-ветку от main

**Merge (проще, без переписывания истории):**
```bash
git switch feature/my-branch
git fetch origin
git merge origin/main
# конфликты → правка → git add → git commit
git push
```

**Rebase (линейная история):**
```bash
git switch feature/my-branch
git fetch origin
git rebase origin/main
# конфликты → правка → git add → git rebase --continue
git push --force-with-lease
```

---

## Конфликт при merge

```bash
git status                      # Unmerged paths
# правишь файлы (убираешь <<<<<<, ======, >>>>>>)
git add conflicted-file.php
git commit                      # завершить merge (если merge)
# или git rebase --continue
```

Отмена:
```bash
git merge --abort
# или git rebase --abort
```

---

## Забыл файл в последний коммит (ещё не push)

```bash
git add forgotten.php
git commit --amend --no-edit
```

---

## Откатить локальные правки в файле

```bash
git restore path/to/file.php
```

---

## Откатить последний коммит (ещё не push)

```bash
git reset --soft HEAD~1         # коммит убрать, изменения остаются staged
```

---

## Откатить коммит уже в shared ветке

```bash
git revert <commit-hash>
git push
```

Не используй `reset --hard` + `push --force` на `main`/`master` без согласования.

---

## Посмотреть, что уйдёт в PR

```bash
git fetch origin
git log --oneline origin/main..HEAD
git diff origin/main...HEAD
```

---

## Удалить локальную ветку после merge

```bash
git switch main
git pull
git branch -d feature/old-branch
```

Удалить remote-ветку:
```bash
git push origin --delete feature/old-branch
```

---

## Подтянуть чужую ветку локально

```bash
git fetch origin
git switch -c feature/remote-branch origin/feature/remote-branch
# или
git switch feature/remote-branch    # если уже есть tracking
```

---

## Submodule / несколько репо

Обычно в cheat sheet не нужно; при необходимости — отдельный файл.

---

## Commit message (стиль)

```
feat: новая возможность
fix: исправление бага
refactor: без смены поведения
chore: конфиг, зависимости
docs: документация
test: тесты
```

Тело коммита — **зачем**, не перечисление файлов.

---

## Опасные команды (чеклист)

| Команда | Риск |
|---------|------|
| `git reset --hard` | потеря незакоммиченного |
| `git push --force` на shared | сломать коллегам |
| `git clean -fd` | удалить untracked |
| `commit --amend` после push | нужен force push |

Перед force: `git fetch` + `git log origin/branch..HEAD`.
