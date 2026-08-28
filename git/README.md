# Git cheat sheets

| Файл | Тема |
|------|------|
| [git-commands.md](git-commands.md) | Команды, флаги, ветки, merge, rebase, stash |
| [git-workflow.md](git-workflow.md) | Типовые сценарии (PR, откат, конфликты) |
| [git-phpstorm-to-cli.md](git-phpstorm-to-cli.md) | **Что я кликал в PhpStorm → какая команда** |
| [git-inspect-recover.md](git-inspect-recover.md) | `reflog`, `bisect`, `worktree`, поиск по истории, восстановление после «всё сломал» |

## Три команды, которые спасают чаще всего

```bash
git reflog                          # найти потерянные коммиты после reset/rebase
git log -S 'someString' --oneline   # когда появилась/пропала эта строка
git bisect start                    # найти коммит, который сломал
```
