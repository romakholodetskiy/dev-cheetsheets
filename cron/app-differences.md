# Yii1 (skg) vs Symfony (antifraud) vs Kubernetes CronJob

Три принципиально разных модели расписания. Общее у них только одно —
в итоге все вызывают консольную команду приложения; всё остальное — где
живёт расписание, кто его перечитывает и как это чинить — разное.

| | Yii1 / skg | Symfony / antifraud | Kubernetes CronJob |
|---|---|---|---|
| Расписание живёт | `/etc/crontab`, личный crontab, `cron.d` на самой VM | `.ci/values-*.yaml`, секция `cron:` (Helm values) | k8s-ресурс `CronJob` (сгенерирован из тех же values) |
| Кто выполняет | системный `cron`-демон на VM | k8s `CronJob` контроллер | тот же контроллер |
| Точка входа | `console/cron.php` / `./yiic` | `bin/console` | `bin/console` (тот же, что и у Symfony) |
| Синхронизация с git | **не гарантирована** — на части стендов вручную/Ansible, см. [os-crontab.md](os-crontab.md) | через CI/Helm при каждом деплое | через CI/Helm при каждом деплое |
| Проверить, что задача есть | `crontab -l`, `cat /etc/crontab` | `kubectl get cj` | `kubectl get cj` |
| Проверить, что реально выполнялась | grep по `/var/log/syslog` | `kubectl get jobs` (история запусков) + логи пода | то же |
| Запустить вне расписания | руками: `php yiic <command> <action>` | `kubectl create job --from=cronjob/<name>` | то же |
| Временно выключить | закомментировать/удалить строку | `kubectl patch cj <name> -p '{"spec":{"suspend":true}}'` | то же |

---

## Yii1 / skg

Никакого понятия «CronJob» в приложении нет — это чистый OS cron, см.
[os-crontab.md](os-crontab.md) целиком. Из специфики приложения:

```bash
php console/cron.php <command> <action> --option=value
./yiic <command> <action>                    # то же самое интерактивно
```

- Имя команды = имя класса из `console/commands/` без суффикса `Command`,
  в нижнем регистре (`PlayerGameStatCommand` → `playergamestat`).
- `console/cron.php` и `console/yiic.php` — **идентичные** обёртки над
  `common/BootStrap.php`, отличаются только именем файла для читаемости
  в crontab. Разницы в поведении нет.
- Расписание задач проекта в репозитории — `.deploy/ubuntu/etc/crontab/crontab`.
  **Это только референс/дефолт для части окружений** — не считай, что
  оно автоматически на сервере, см. предупреждение в
  [os-crontab.md](os-crontab.md#частая-ловушка--репозиторный-crontab-не-равен-тому-что-реально-на-сервере).
- Подробности по самим командам — [../yii1/yii1-console.md](../yii1/yii1-console.md).

---

## Symfony / antifraud (Kubernetes CronJob)

В antifraud **нет** `symfony/scheduler` и нет отдельного in-app планировщика —
расписание целиком описывается декларативно в Helm-values (`.ci/values-stage.yaml`,
секция `cron:`), и деплой-пайплайн генерирует из неё настоящие k8s `CronJob` ресурсы:

```yaml
cron:
    alerts-incidents-archive:
        schedule: "* * * * *"
        command: [ 'bin/console' ]
        args: [ 'alerts:incidents:archive-overdue' ]
        resources:
            cpu: 0.1
            memory: 50Mi
        concurrencyPolicy: Forbid
```

Каждая именованная задача (`alerts-incidents-archive` и т.д.) — это отдельный
`CronJob` в кластере с тем же именем.

```bash
kubectl get cj -n <namespace>
kubectl describe cj alerts-incidents-archive
kubectl get jobs -n <namespace> --sort-by=.metadata.creationTimestamp   # история запусков этой CronJob
kubectl logs job/<job-name>                                             # вывод конкретного запуска
```

`concurrencyPolicy: Forbid` — если предыдущий запуск ещё не закончился,
следующий по расписанию **пропускается**, не встаёт в очередь. Это частая
причина «задача вроде раз в минуту, а по факту реже» при долгих запусках.

Базовые kubectl-команды для Job/CronJob (не специфичные для antifraud) —
[../kubernetes/kubectl-workloads.md](../kubernetes/kubectl-workloads.md#cronjobs).

---

## Ключевая разница в устойчивости к деплою

| | Yii1 / skg | Symfony / antifraud (k8s) |
|---|---|---|
| Источник истины | файл на диске VM, правится либо деплоем (не всегда), либо Ansible, либо руками | Helm values в git, применяется CI при каждом деплое |
| «Забыли задеплоить актуальную ветку» | crontab может остаться со старым/пустым набором задач **и не исправиться сам** | CronJob пересоздаётся из values при следующем деплое — устаревает реже |
| Кто может незаметно всё сломать | ручная правка `/etc/crontab`, не попавшая в Ansible-плейбук, слетит при его прогоне | ручной `kubectl edit cj`/`kubectl patch` перетрётся при следующем Helm-деплое |

Итог: в k8s-модели расписание почти всегда «того же возраста», что и код
(генерируется из того же values-файла, что деплоится). В классическом
VM-cron синхронизация между git и живым сервером — отдельный процесс,
который может не сработать (не тот пайплайн, стенд использует дефолт,
Ansible не в курсе новой строки) — **это надо проверять на сервере, а не
предполагать по репозиторию.**

---

## См. также

- [os-crontab.md](os-crontab.md) — синтаксис, `/etc/crontab` vs `crontab -e`, Ansible-managed crontab
- [../yii1/yii1-console.md](../yii1/yii1-console.md) — `yiic`, полный список типовых команд skg
- [../symfony/console.md](../symfony/console.md) — `bin/console` в antifraud
- [../kubernetes/kubectl-workloads.md](../kubernetes/kubectl-workloads.md#cronjobs) — базовые kubectl-команды для CronJob/Job
