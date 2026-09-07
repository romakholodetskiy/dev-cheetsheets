# Yii 1 / монолит skg — шпаргалки

| Файл | Тема |
|------|------|
| [yii1-console.md](yii1-console.md) | `yiic` / `yiit`, именование команд, миграции, консьюмеры, своя команда |
| [skg-workflow.md](skg-workflow.md) | Makefile, Docker EU/US, тесты и фикстуры, линтеры, структура кода |

---

## TL;DR

```bash
cd ~/PhpstormProjects/skg

make docker-start-eu                  # поднять стек (EU)
make php-shell                        # bash в контейнер, /app

php yiic                              # список команд
php yiic dicachewarmup                # прогреть DI — после каждого git pull
php yiic migrate --interactive=0      # миграции

./phpunit.sh tests/Features/Gifts     # тесты
make phpstan                          # статика
make ecs-fix                          # автоформат
```

---

## Главное отличие от Symfony-проектов

`php yiic dicachewarmup` — Yii 1 здесь работает поверх Symfony DI, и контейнер
компилируется в кэш. Почти любое «сервис не найден» или «изменил конфиг, ничего
не поменялось» лечится прогревом:

```bash
php yiic dicachewarmup            # prod
php yiic dicachewarmup --env=test
php yiic dicachewarmup --env=dev
make di-full                      # все три сразу
```

---

## См. также

- [../symfony/](../symfony/) — antifraud
- [../cron/](../cron/) — как задачи skg попадают в crontab и почему это иногда не так, как в репозитории
- [../code-quality/skg.md](../code-quality/skg.md)
- [../phpunit/](../phpunit/)
