# Репозитории и проекты (локально)

## Папка проектов (типично на Mac)

Все репозитории обычно лежат в одном месте — не ищи по всему диску.

```bash
cd ~/PhpstormProjects
ls -la                        # список проектов
```

Примеры:
```bash
cd ~/PhpstormProjects/skg              # Yii монолит / админка
cd ~/PhpstormProjects/multiadmin_2/project   # Symfony
cd ~/PhpstormProjects/dev-cheatsheets    # шпаргалки
cd ~/PhpstormProjects/antifraud/project    # Symfony antifraud
```

---

## Быстро перейти (алиасы)

Чтобы не печатать длинный путь каждый раз — в `~/.zshrc`:

```bash
alias skg='cd ~/PhpstormProjects/skg'
alias ma2='cd ~/PhpstormProjects/multiadmin_2/project'
alias af='cd ~/PhpstormProjects/antifraud/project'
alias cheats='cd ~/PhpstormProjects/dev-cheatsheets'
```

```bash
source ~/.zshrc
skg                           # сразу в skg
```

---

## Git в репозитории

Всегда сначала `cd` в корень репо (где папка `.git`).

```bash
cd ~/PhpstormProjects/skg
git status                    # что изменено
git branch                    # текущая ветка
git diff                      # unstaged diff
git log --oneline -10         # последние коммиты
```

Подробнее → [../git/git-commands.md](../git/git-commands.md)

---

## Поиск в большом репо — типовые команды

**Сначала зайди в корень проекта**, иначе `.` будет не тем деревом.

### Найти файл по имени

```bash
cd ~/PhpstormProjects/skg

# Точное имя
find . -name "PlayersItemsController.php"

# Все form.php в players
find backend/modules/players -name "form.php"

# Виджет responsiblePlay
find . -path "*widgets/fields/views*" -name "responsiblePlay.php"
```

### Найти по содержимому (предпочтительно `rg`)

```bash
cd ~/PhpstormProjects/skg

# Класс контроллера
rg -n "class PlayersItemsController" backend/

# Кнопка / модал
rg -n "confirm_phone-modal" backend/

# Конфиг подключения JS
rg -n "adminGridFilters" backend/config/

# Переводы
rg -n "Применить фильтры" frontends/
```

### Symfony (multiadmin_2)

```bash
cd ~/PhpstormProjects/multiadmin_2/project

rg -n "FraudInfo" src/
rg -n "MonolithPlayerFlags" src/    # если ещё не переименовали
find src -name "*Player*.php"
```

Подробные примеры поиска → [../console/files-search.md](../console/files-search.md)

---

## Несколько репо подряд

Проверить статус без `cd` в каждый:

```bash
for dir in skg multiadmin_2 antifraud; do
  echo "=== $dir ==="
  git -C ~/PhpstormProjects/$dir status -sb 2>/dev/null || echo "not a git repo"
done
```

`git -C /path` — выполнить git как будто ты уже в этой папке.

---

## Composer / Symfony console

```bash
cd ~/PhpstormProjects/multiadmin_2/project
php bin/console list
php bin/console cache:clear
php bin/console doctrine:migrations:migrate
```

---

## Структура skg (куда смотреть)

| Путь | Что искать там |
|------|----------------|
| `backend/modules/players/views/` | шаблоны страниц игрока |
| `backend/modules/players/widgets/fields/views/` | поля карточки игрока |
| `backend/www/js/` | JS админки |
| `backend/config/main.php` | подключение assets, версии `?v=` |
| `frontends/default/messages/` | переводы `Yii::t` |
| `common/services/MicroServiceModules/` | Kafka → микросервисы |

```bash
rg -n "pattern" backend/modules/players/
```

---

## Структура multiadmin_2 / antifraud

| Путь | Что |
|------|-----|
| `src/Domain/` | сущности, value objects |
| `src/Application/` | handlers, DTO |
| `src/Infrastructure/` | Doctrine types, репозитории, Kafka |
| `migrations/` | SQL миграции |
| `config/packages/doctrine.yaml` | кастомные DBAL types |

---

## kube / kluster

```bash
kluster netgame-stage-ams5
kubectl get ns
kubectl config current-context
```

→ [../kubernetes/kluster-lens-kubeconfig.md](../kubernetes/kluster-lens-kubeconfig.md)
