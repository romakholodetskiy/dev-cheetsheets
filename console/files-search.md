# Поиск файлов и строк

> **Когда что использовать**
> - Знаешь **имя файла** → `find` или поиск в IDE
> - Знаешь **текст внутри** (класс, функция, id кнопки) → `grep` / `rg`
> - Нужен **список файлов**, где встречается слово → `grep -rl`
> - Работаешь в **огромном репо** → `rg` (быстрее, не лезет в `vendor/`)

Перед поиском почти всегда: `cd` в корень проекта, чтобы `.` означало весь репозиторий.

```bash
cd ~/PhpstormProjects/skg
```

---

## Поиск файлов по имени (`find`)

Ищет **по имени/типу**, не по содержимому. Рекурсивно обходит папки.

```bash
# Все .php в текущей папке и ниже
# Точка = начать отсюда (текущая директория)
find . -name "*.php"

# Точное имя файла (регистр важен на Linux; на Mac often case-insensitive FS)
find . -name "Player.php"

# Только каталоги с именем players
find . -type d -name "players"

# PHP, изменённые за последние 7 дней (удобно найти «что недавно трогали»)
find . -name "*.php" -mtime -7

# Искать от абсолютного пути, не заходя cd в проект
find /Users/admin/PhpstormProjects/skg -name "adminGridFilters.js"
```

| Часть команды | Зачем |
|---------------|--------|
| `.` | корень обхода = где стоишь в терминале |
| `-name "маска"` | glob: `*` любые символы, `?` один символ |
| `-type d` | только директории (`f` = file) |
| `-mtime -7` | modified time < 7 days |

**Ограничить глубину** (не уходить в `vendor` вручную — лучше `rg`):
```bash
find . -maxdepth 4 -name "*.php"
```

---

## Spotlight на Mac (`mdfind`)

Системный индекс macOS. Ищет **по всему диску**, не только в проекте. Быстро, но менее предсказуемо для кода.

```bash
# Файлы с kluster в имени где-то на Mac
mdfind -name 'kluster'

# Ограничить папкой (чуть ближе к find)
mdfind -onlyin ~/PhpstormProjects 'adminGridFilters'
```

---

## Поиск текста в файлах — `grep`

Ищет **строки**, где есть совпадение с шаблоном. Основной инструмент «где в проекте используется X».

### Базовые примеры

```bash
# Один файл — есть ли строка / показать строки
grep "MonolithPlayerFlags" path/to/file.php

# Рекурсивно: все файлы под текущей папкой
# -r = recursive (зайдёт в backend/, common/, …)
grep -r "getFraudInfo" .

# Искать только в backend/ (быстрее, меньше мусора)
grep -r "strict_types" backend/

# С номерами строк — удобно открыть в IDE по номеру
grep -rn "certificate-authority" .

# Без учёта регистра: Error = error = ERROR
grep -ri "error" backend/

# Только PHP-файлы (не лезет в .js, .md)
grep -r --include="*.php" "PlayerDto" .

# Несколько расширений (синтаксис bash; в zsh может отличаться)
grep -r --include="*.php" --include="*.js" "requestWithConfirm" backend/
```

### Только список файлов (без содержимого)

Когда нужно понять **в скольких файлах** встречается слово, а не читать каждое совпадение.

```bash
# -l = files with matches
grep -rl "mapFraudInfo" backend/

# Считать совпадения по файлам
grep -rc "Yii::t" backend/modules/players/views/
```

### Контекст вокруг совпадения

Показывает соседние строки — видно функцию/блок целиком.

```bash
# 3 строки после совпадения
grep -rn -A3 "data-target=\"#confirm_phone-modal\"" backend/

# 3 строки до
grep -rn -B3 "protect-account-btn" backend/

# 3 до и 3 после
grep -rn -C3 "adminGridFilters" backend/
```

### Регулярные выражения

По умолчанию grep ищет **подстроку**. С `-E` (extended regex):

```bash
# Строка начинается с "class " и дальше слово
grep -rEn "^class [A-Z]" backend/modules/players/

# declare(strict_types=1) — скобки экранируем
grep -rn 'declare(strict_types=1)' src/

# id кнопки в HTML/PHP
grep -rn 'id="notification-center-popup-button"' backend/
```

### Исключить папки (если нет rg)

```bash
# --exclude-dir можно повторять
grep -r "pattern" . --exclude-dir=vendor --exclude-dir=node_modules --exclude-dir=.git
```

### Тихая проверка «есть или нет»

```bash
# -q = quiet, только код выхода (0 = нашёл, 1 = нет)
grep -q "declare(strict_types=1)" file.php && echo "есть strict" || echo "нет strict"
```

### Флаги — шпаргалка

| Флаг | Значение | Когда нужен |
|------|----------|-------------|
| `-r` | рекурсивно по папкам | почти всегда в репо |
| `-n` | номер строки | открыть файл в IDE |
| `-i` | без учёта регистра | логи, неизвестный регистр |
| `-l` | только имена файлов | аудит «где используется» |
| `-c` | количество совпадений на файл | статистика |
| `-v` | инверсия — строки **без** совпадения | редко |
| `--include="*.php"` | фильтр расширения | только PHP |
| `--exclude-dir=vendor` | пропустить папку | без ripgrep |
| `-A` / `-B` / `-C` | контекст | понять окружение кода |
| `-E` | regex | сложные шаблоны |
| `-q` | без вывода, только exit code | скрипты if |

---

## `ripgrep` (`rg`) — рекомендуется в репо

То же, что grep по смыслу, но:
- **быстрее** на больших проектах;
- по умолчанию **игнорирует** `.gitignore` (`vendor/`, `node_modules/` не ищет);
- цветной вывод.

```bash
# Простой поиск по проекту (из корня репо)
rg "MonolithPlayerFlags"

# Только PHP
rg "getFraudInfo" -g "*.php"

# Только backend skg
rg "responsible-play-history-log-button" -g "*.php" backend/

# Список файлов
rg -l "certificate-authority"

# С номерами строк
rg -n "declare\(strict_types" src/

# Регистронезависимо
rg -i "fraudinfo"

# Слово целиком (не FraudInfoType при поиске FraudInfo)
rg -w "FraudInfo"

# Тип файла через glob
rg "mapFraudInfo" -g '!*Test*'   # исключить *Test* в имени
```

Установка:
```bash
brew install ripgrep
```

**grep vs rg:** в терминале на сервере часто только `grep`. Локально в PhpstormProjects — удобнее `rg`.

---

## Типовые поисковые запросы (копируй и подставляй)

### «Где объявлен класс / интерфейс?»

```bash
rg -n "^class FraudInfo" src/
rg -n "^interface PlayerRepository" src/
grep -rn "class PlayersItemsController" backend/
```

### «Где вызывается метод / функция?»

```bash
rg -n "mapFraudInfo\(" src/
rg -n "getMonolithPlayerFlags|getFraudInfo" .
grep -rn "renderPartial.*confirmPhoneForm" backend/
```

### «Где id или data-target кнопки в админке?»

```bash
rg -n 'id="protect-account-btn"' backend/
rg -n 'data-target="#confirm_phone-modal"' backend/
rg -n "notification-center-popup-button" backend/
```

### «Где подключается JS с версией (cache bust)?»

```bash
rg -n "adminGridFilters\.js\?v=" backend/
grep -rn "requestWithConfirm" backend/config/
```

### «Где строка перевода / Yii::t?»

```bash
rg -n "Yii::t\('admin'" backend/modules/players/
rg -n "Применить фильтры" .
```

### «Какой шаблон открывает кнопка?» — цепочка

1. Найти id кнопки:
   ```bash
   rg -n "rank-league-assign-prizes-button" backend/
   ```
2. Найти JS-обработчик:
   ```bash
   rg -n "rank-league-assign-prizes-button" backend/ -A15
   ```
3. Найти URL/action:
   ```bash
   rg -n "directAssignPrizes|playersSendFormView" backend/
   ```

### «Все файлы без strict_types в src»

```bash
find src -name "*.php" | while read f; do
  grep -q 'declare(strict_types=1)' "$f" || echo "$f"
done
```

### «Что изменили в config / kube»

```bash
grep -n "certificate-authority" ~/.kube/config
grep -n "fraud_info\|monolith_player" ~/.kube/config
rg -n "adminGridFilters" backend/config/main.php
```

### «Найти файл по части пути, не зная точного имени»

```bash
find backend -path "*playersItems*" -name "*.php"
find . -path "*widgets/fields/views*" -name "*Play*.php"
```

---

## Просмотр результата поиска

После `grep -rn` открыл файл на строке N:

```bash
# Весь файл
cat backend/www/js/adminGridFilters.js

# Строки 1–40
head -40 backend/www/js/adminGridFilters.js

# Строки 400–430 (если знаешь номер из grep)
sed -n '400,430p' backend/www/js/adminGridFilters.js

# Постранично (удобно для больших файлов)
less backend/www/js/adminGridFilters.js   # q — выход, /pattern — поиск внутри less
```

### Лог в реальном времени

```bash
tail -f var/log/dev.log
tail -30 var/log/dev.log    # последние 30 строк
```

---

## Размер и количество

```bash
wc -l file.php                # сколько строк в файле
du -sh .                      # размер текущей папки
du -sh backend/*              # размер каждой подпапки backend
```

---

## Сохранить результат поиска в файл

```bash
rg -n "pattern" backend/ > ~/Desktop/search-results.txt
grep -rn "pattern" . 2>/dev/null | head -200 >> results.txt
```

---

## Cursor / IDE vs терминал

| Инструмент | Плюсы |
|------------|--------|
| **IDE** (⇧⌘F Search in Files) | клик по результату, regex, exclude, replace |
| **grep / rg** | сервер, CI, скрипты, без IDE |
| **find** | только имена файлов, пути |

Один и тот же вопрос: *«где в skg используется requestWithConfirm?»*  
→ IDE: `requestWithConfirm` в scope `backend/`  
→ Терминал: `rg -n "requestWithConfirm" backend/`
