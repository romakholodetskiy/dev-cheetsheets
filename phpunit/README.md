# PHPUnit — шпаргалки

Документация по PHPUnit и тестированию в проектах SKG.

| Файл | Содержимое |
|------|------------|
| [phpunit-basics.md](phpunit-basics.md) | PHPUnit 11: конфиг, CLI, suites, запуск |
| [assertions.md](assertions.md) | **Все виды проверок**: `assertSame` vs `assertEquals`, строки, массивы, исключения, атрибуты, data providers |
| [test-doubles.md](test-doubles.md) | **Моки**: dummy / stub / spy / mock / fake, `expects`, `with`, `willReturn*`, что мокать нельзя |
| [antifraud.md](antifraud.md) | Как тестировать **antifraud**: структура, Docker, БД, functional/integration |

Тесты в Yii-монолите skg — см. [../yii1/skg-workflow.md](../yii1/skg-workflow.md)
(PHPUnit 9, фикстуры через `FixtureManager`, `./phpunit.sh`).

## TL;DR — antifraud

```bash
# из корня репо, внутри php-контейнера (рабочая директория /app = project/)
cd ~/PhpstormProjects/antifraud
docker compose exec php-antifraud sh

# подготовка test-БД (один раз или после смены миграций)
bin/console doctrine:database:drop --force --env=test \
  && bin/console doctrine:database:create --env=test \
  && bin/console doctrine:migrations:migrate --no-interaction --env=test \
  && bin/console doctrine:fixtures:load --no-interaction --env=test

# все тесты
./vendor/bin/phpunit -c phpunit.dist.xml

# только unit
./vendor/bin/phpunit -c phpunit.dist.xml --testsuite=unit

# один класс / один метод
./vendor/bin/phpunit -c phpunit.dist.xml tests/Unit/Application/Alert/Query/SearchAlertIncidentsQueryTest.php
./vendor/bin/phpunit -c phpunit.dist.xml --filter testPrependStatusFilterForActive
```

См. также: [../code-quality/](../code-quality/), [../docker/](../docker/), [../postgres/](../postgres/).
