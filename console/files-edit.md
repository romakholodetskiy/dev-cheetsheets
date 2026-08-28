# Файлы: создание, правка, перенос

Операции с файлами **не** ищут содержимое — для поиска см. [files-search.md](files-search.md).

---

## Создать папку / файл

```bash
mkdir mydir                     # одна папка
mkdir -p a/b/c                  # -p = создать все родители, если нет
touch empty.txt                 # пустой файл или обновить mtime
```

`mkdir -p ~/.kluster` — типично при первой настройке kluster.

---

## Копировать / переместить / удалить

```bash
cp source.php dest.php          # копия, оригинал остаётся
cp -r src/ backup/src/          # папка целиком (recursive)
mv old.php new.php              # переименовать ИЛИ перенести в другую папку
mv file.php ~/Desktop/
rm file.php                     # удалить файл (без корзины!)
rm -rf folder/                  # удалить папку рекурсивно — ОСТОРОЖНО
```

| Команда | Когда |
|---------|--------|
| `cp` | бэкап, копия конфига |
| `mv` | переименование, перенос в `~/.kluster` |
| `rm` | удалить лишнее (лучше сначала `ls`) |

**Переименование в git без потери истории:** `git mv old.php new.php` (см. git cheat sheet).

---

## Права (executable)

Скрипт должен быть **исполняемым**, иначе `kluster: permission denied`.

```bash
chmod +x script.sh
chmod +x ~/.kluster/*           # все скрипты кластеров
ls -la ~/bin/kluster            # в начале строки должно быть x: -rwxr-xr-x
```

---

## nano — правка в терминале

```bash
nano ~/.zshrc
nano backend/config/main.php
```

| Действие | Клавиши |
|----------|---------|
| Сохранить | `Ctrl + O`, Enter |
| Выйти | `Ctrl + X` |
| Сохранить и выйти | `Ctrl + O` → Enter → `Ctrl + X` |
| Не сохранять | при выходе `N` |

Внизу экрана nano подсказывает `^O` = Ctrl+O.

---

## sed — замена текста без редактора

Удобно для одной строки в конфиге (kubeconfig, .zshrc).

```bash
# macOS: после -i обязательно '' (пустая строка)
sed -i '' 's/old/new/' file.php

# Замена с другим разделителем (если в пути есть /)
sed -i '' 's|ca/old.crt|/Users/admin/.kube/ca/new.crt|' ~/.kube/config

# Сначала посмотреть, что будет (без -i '')
sed 's/old/new/' file.php
```

---

## heredoc — записать файл целиком из терминала

Как создавали `~/bin/kluster`:

```bash
cat > ~/bin/kluster << 'EOF'
#!/usr/bin/env bash
echo "hello"
EOF
chmod +x ~/bin/kluster
```

- `'EOF'` — **не** раскрывать `$переменные` внутри  
- `EOF` без кавычек — переменные подставятся

---

## Дописать строку в конец файла

```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
```

| Оператор | Эффект |
|----------|--------|
| `>>` | дописать в конец |
| `>` | **перезаписать** файл (осторожно!) |

**Не путать:** `echo "source ..." >> .zshrc` внутри `.zshrc` — при каждом открытии терминала будет дописывать снова (мы это ловили).

---

## Симлинк (ярлык)

Файл-ссылка на другой файл. Lens ищет `kubectl-oidc-login` в `/usr/local/bin`:

```bash
ln -sf ~/.krew/bin/kubectl-oidc-login /usr/local/bin/kubectl-oidc-login
ls -la /usr/local/bin/kubectl-oidc-login   # стрелка → на реальный путь
```

---

## Скрытые папки

```bash
open ~/.kluster                 # открыть в Finder
ls -la ~/.kluster
```

Finder: **Cmd+Shift+G** → `~/.kluster`

---

## Бэкап перед правкой

```bash
cp ~/.kube/config ~/.kube/config.bak
cp file.php file.php.bak.$(date +%Y%m%d)
```
