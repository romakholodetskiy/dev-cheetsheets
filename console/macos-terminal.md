# macOS + zsh + окружение

## Какая оболочка

```bash
echo $SHELL
# /bin/zsh — основная на новых Mac
```

Конфиг:
- **zsh** → `~/.zshrc`
- **bash** → `~/.bashrc` (если запускаете `bash`)

После правок:
```bash
source ~/.zshrc
```

## PATH — где система ищет команды

```bash
echo $PATH
which kubectl
which kluster
which php
```

Добавить в **начало** `~/.zshrc`:
```bash
export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH"
export PATH="$HOME/bin:$PATH"
```

Проверка:
```bash
which kubectl-oidc-login
kubectl krew list
```

## Homebrew

```bash
brew install package
brew install --cask lens          # GUI приложения
brew list
brew update && brew upgrade
```

## Открыть приложение / папку из терминала

```bash
open -a Lens
open -a "PhpStorm"
open ~/.kluster                   # Finder
open .
```

## Создать папку в PATH для своих скриптов

```bash
mkdir -p ~/bin
# скрипт в ~/bin/kluster
chmod +x ~/bin/kluster
export PATH="$HOME/bin:$PATH"   # в .zshrc
```

## Временная папка macOS

```bash
echo $TMPDIR
# /var/folders/.../T/
```

Lens иногда кладёт kubeconfig/сертификаты во **временную** папку — после перезапуска пути могут пропасть.  
Решение: абсолютные пути в `~/.kube/config` → [../kubernetes/kluster-lens-kubeconfig.md](../kubernetes/kluster-lens-kubeconfig.md)

## Симлинк для GUI (Lens без .zshrc)

```bash
sudo ln -sf ~/.krew/bin/kubectl-oidc-login /usr/local/bin/kubectl-oidc-login
```

## Показать скрытые файлы в Finder

`Cmd + Shift + .` — toggle

## Перейти к папке в Finder

**Переход → Переход к папке** (`Cmd + Shift + G`):
```
~/.kube
~/PhpstormProjects/dev-cheatsheets
```

## Права / sudo

```bash
sudo command                   # спросит пароль Mac
```

Использовать только когда нужно (например `ln` в `/usr/local/bin`).

## Параллельные команды

```bash
cmd1 & cmd2 & wait             # фон + ждать
```

## Вывод в файл

```bash
command > output.txt           # stdout в файл (перезапись)
command >> output.txt          # дописать
command 2>&1 | tee log.txt     # stdout+stderr и на экран
```

## Полезное для отладки

```bash
set -x                         # печатать каждую команду (bash/zsh debug)
bash -x script.sh
```

В zsh скриптах в начале:
```bash
set -x
```

## ⚠️ Чего не класть в .zshrc

```bash
# ПЛОХО — при каждом открытии терминала дописывает в файл:
echo "source ..." >> ~/.zshrc

# ХОРОШО — одна строка без echo:
source /path/to/plugin.zsh
```

## Перезапуск терминала «с нуля»

Закрыть вкладку → новая, или:
```bash
exec zsh
```
