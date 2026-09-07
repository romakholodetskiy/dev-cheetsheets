# Cron — шпаргалки

Три разных мира, у которых общее только название: **классический OS cron**
(bare-metal/VM, где живёт **skg**), **тот же OS cron под Symfony** (реже — используется
для антифрода на некоторых стендах) и **Kubernetes CronJob** (основной способ у
**antifraud**). Спутать их — самый частый источник «крон настроен, но не работает».

| Файл | Тема |
|------|------|
| [os-crontab.md](os-crontab.md) | `/etc/crontab` vs `crontab -e` vs `cron.d`, синтаксис, логи, Ansible-managed crontab |
| [app-differences.md](app-differences.md) | Yii1 (skg) vs Symfony (antifraud) vs Kubernetes CronJob — точки входа, где лежит расписание, как чинить каждый |

---

## TL;DR — если крон «не тикает»

```bash
# bare-metal / VM (skg)
cat /etc/crontab | grep <keyword>          # системный crontab
crontab -l | grep <keyword>                # ЛИЧНЫЙ crontab — другой файл!
grep -i <keyword> /var/log/syslog | tail   # реально ли выполняется (не просто "есть в файле")

# Kubernetes (antifraud)
kubectl get cj -n <namespace>
kubectl get cj <name> -o jsonpath='{.status.lastScheduleTime}'
kubectl create job --from=cronjob/<name> manual-$(date +%s)   # запустить прямо сейчас
```

Первое, что нужно понять — **в каком из трёх миров крутится задача**. Дальше — в соответствующий файл.

---

## См. также

- [../yii1/](../yii1/) — `yiic`, точки входа skg
- [../symfony/console.md](../symfony/console.md) — `bin/console`, antifraud
- [../kubernetes/kubectl-workloads.md](../kubernetes/kubectl-workloads.md) — `kubectl` для Job/CronJob (базовые команды, тут — только специфика cron)
