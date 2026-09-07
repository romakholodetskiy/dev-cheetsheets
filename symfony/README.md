# Symfony — шпаргалки

Ориентир: **antifraud** (Symfony 7.4, PHP 8.4+, Doctrine ORM 3, PHPUnit 11).
Код приложения в `project/`, в контейнере это `/app`.

| Файл | Тема |
|------|------|
| [console.md](console.md) | `bin/console`: кэш, Doctrine, миграции, `debug:*`, lint, свои команды |
| [messenger.md](messenger.md) | Messenger поверх Kafka/RabbitMQ, воркеры, failed-транспорт, retry |

---

## TL;DR

```bash
cd ~/PhpstormProjects/antifraud
docker compose up -d
docker compose exec php-antifraud sh          # WORKDIR /app

php bin/console list                          # все команды
php bin/console cache:clear
php bin/console doctrine:migrations:migrate --no-interaction
php bin/console debug:router
./vendor/bin/phpunit -c phpunit.dist.xml --testsuite=unit
./lint.sh                                     # ECS + PHPStan
```

---

## Четыре команды, которые отвечают почти на всё

```bash
php bin/console debug:dotenv        # откуда взялось значение переменной
php bin/console debug:container X   # как собран сервис, какие аргументы
php bin/console debug:config X      # итоговый конфиг бандла после мержа
php bin/console debug:router        # какой контроллер отвечает за URL
```

---

## См. также

- [../phpunit/](../phpunit/) — тесты в antifraud
- [../code-quality/](../code-quality/) — ECS, PHPStan
- [../kubernetes/](../kubernetes/) — запуск команд на stage
- [../cron/](../cron/) — расписание antifraud (k8s CronJob) vs классический cron у skg
- [../yii1/](../yii1/) — то же самое для монолита skg
