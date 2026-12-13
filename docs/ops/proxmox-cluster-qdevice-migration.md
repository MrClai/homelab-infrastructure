# Ops: обновление Proxmox VE до 9.3.1 и переход на кластер из двух узлов с QDevice (2026-12-13)

Журнал плановой операции. Формат: цель → подготовка → исполнение → инциденты → итог.
Команды дополнены рекомендациями для повторения операции; неподтверждённые проверки
отмечены отдельно. В конце — чек-лист для повторения и ссылки на официальную документацию.

---

## Контекст и цель

Исходное состояние:

| Узел | Роль | Состояние до операции |
|---|---|---|
| Raspberry Pi 5 (`192.168.1.10`) | k3s control-plane, NFS, MinIO, Registry | Ubuntu 24.04, UFW active |
| Digma PRO #1 (`pve`, `192.168.1.20`) | Proxmox VE, VM101–VM105 и учебные VM | Proxmox VE 9.1.6, одиночный хост |
| Digma PRO #2 (`192.168.1.21`) | bare-metal k3s worker `k3-worker-2` | Ubuntu 24.04, k3s `v1.35.4+k3s1` |

**Цель:** перевести Digma PRO #2 под Proxmox VE 9.3.1, объединить оба узла в кластер
`homelab` с QDevice на Pi5 и сохранить работоспособность сервисов на VM101–VM104.
Дополнительная цель — получить ёмкость под тестовые VM и отработать кворум и отказ узла.

Архитектурное обоснование выбора — [ADR-014](../decisions.md#adr-014-двухнодовый-кластер-proxmox-с-qdevice-на-pi5).

## Ограничения, учтённые в плане

- **Кластер из двух узлов без QDevice не отказоустойчив по кворуму:** 2 голоса при пороге 2
  означают потерю кворума при отказе любого узла. Поэтому QDevice обязателен до включения HA.
- **Версии узлов должны совпадать:** входящий узел не может быть новее существующего кластера.
  Первоначально планировалась установка 9.1 с последующим обновлением; после обновления `pve`
  до 9.3.1 на `pve2` ставилась сразу та же 9.3.1.
- **При join `/etc/pve` перезаписывается конфигурацией кластера:** присоединяемый узел должен
  быть чистой установкой без собственных VM.
- **Локальные LVM-thin диски:** кластер даёт единое управление, кворум и offline-миграцию,
  но не перенос дисков при внезапном отказе узла.
- **Сеть и время:** Corosync (UDP 5405–5412) и QDevice (TCP 5403) должны быть доступны,
  часы синхронизированы по NTP.

## Шаг 0 — обследование перед изменениями

Все проверки read-only, до каких-либо изменений:

```bash
# На будущем pve2: виртуализация, память, диски, локальные данные k3s
lscpu | grep -E 'Model name|^CPU\(s\)'
egrep -c '(vmx|svm)' /proc/cpuinfo
free -h
lsblk
ls -la /var/lib/rancher/k3s/storage/

# Сетевые задержки и потери между узлами (Corosync чувствителен к задержкам)
ping -c 10 192.168.1.20

# На существующем Proxmox: версия и хранилища
pveversion
pvesm status

# В k3s: поды на ноде и классы/серверы PersistentVolumes
kubectl get pods -A -o wide --field-selector spec.nodeName=k3-worker-2
kubectl get pvc -A
```

Подтверждённые факты:

- На Digma PRO #2: i3-1315U (8 потоков), 24 GiB RAM, NVMe 477 GB, флаги `vmx` присутствуют
  (VT-x включён в BIOS). Каталог `/var/lib/rancher/k3s/storage/` отсутствует — локальных
  томов `local-path` на ноде нет, все PVC мониторинга используют NFS на Pi5.
- Задержка между узлами: 0% потерь, RTT в среднем ~0.39 мс.
- На `pve`: Proxmox VE 9.1.6, диски VM на `local-lvm` (LVM-thin) и `data` (dir).

## Шаг 1 — обновление существующего узла pve до 9.3.1

Выполнено до создания кластера через обновление пакетов (`apt update && apt dist-upgrade`).
В рамках этой операции обновление потребовало перезагрузки `pve`; рабочие VM после перезагрузки
поднялись штатно. На живом кластере такое обновление следует проводить по одному узлу
(rolling upgrade), заранее перенеся VM или согласовав окно простоя.

Проверка после обновления:

```bash
pveversion
# pve-manager/9.3.1/4cbab754a7da645d (running kernel: 7.0.14-33-pve)
qm list
# VM101 k3s-worker-01, VM102 Gitea, VM103 woodpecker, VM104 openbao — running
```

Основание: [Proxmox VE Roadmap — 9.3](https://pve.proxmox.com/wiki/Roadmap#Proxmox_VE_9.3)
и [Host System Administration — Updating Proxmox VE](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html).

## Шаг 2 — вывод bare-metal worker k3-worker-2 из k3s

Правильный порядок для повторения: **сначала drain на живой ноде, затем выключение и установка ОС**.

```bash
# На живой ноде (правильный порядок при повторении)
kubectl drain k3-worker-2 --ignore-daemonsets --delete-emptydir-data
```

В этой операции нода уже ушла в `NotReady` до drain. Deployment `land` перепланировался на
VM101 автоматически, а StatefulSet `prometheus-0` и `alertmanager-0` остались на мёртвой ноде:
StatefulSet не пересоздаёт под, пока не удалён объект ноды или сам застрявший под.

После подтверждения администратора выполнена очистка:

```bash
kubectl drain k3-worker-2 --ignore-daemonsets --delete-emptydir-data --force
# завис на 120s: kubelet мёртвой ноды не подтверждал завершение подов
kubectl delete node k3-worker-2
kubectl delete pod -n monitoring \
  alertmanager-kube-prometheus-stack-alertmanager-0 \
  prometheus-kube-prometheus-stack-prometheus-0 \
  --force --grace-period=0
```

**Проверка:** в k3s осталось две `Ready`-ноды (`homelab` и `k3s-worker`); `prometheus-0` (2/2)
и `alertmanager-0` (2/2) перешли в `Running` на VM101 с теми же NFS-томами.

Официальная документация: [Safely Drain a Node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/),
[StatefulSets — forced pod deletion](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#forced-pod-deletion).

## Шаг 3 — установка Proxmox VE 9.3.1 на pve2

- Графический установщик с ISO Proxmox VE 9.3.1 (ставит ту же систему, что и текстовый).
- Файловая система `ext4` по умолчанию → создаётся `local` + `local-lvm`, совпадающие по
  именам с `pve`. ZFS не выбирался: репликация между узлами всё равно требует ZFS на обоих.
- Hostname/FQDN: `pve2` / `pve2.homelab.local`, статический IP `192.168.1.21/24`.
- Bond и VLAN в установщике не включались — один NIC, мост `vmbr0`.

После установки проверка с рабочей машины:

```bash
ping -c 4 192.168.1.21
# Веб-интерфейс: https://192.168.1.21:8006 (root@pam)
```

## Шаг 4 — создание кластера и присоединение pve2

На `pve` (Shell в веб-интерфейсе):

```bash
pvecm create homelab
# Через пару секунд после инициализации Corosync:
pvecm status   # Name: homelab, Nodes: 1, Quorate: Yes
```

Присоединение `pve2` через GUI:

1. На `pve`: **Datacenter → Cluster → Join Information → Copy Information**.
2. На `pve2`: **Datacenter → Cluster → Join Cluster** → вставить Information
   (Assisted Join), ввести пароль `root` от `pve` → **Join**.
3. Обновить вкладку `pve2` и войти заново — сертификат узла заменяется кластерным,
   прежняя сессия браузера становится недействительной.

Официальная документация: [Cluster Manager (`pvecm`)](https://pve.proxmox.com/pve-docs/chapter-pvecm.html).

## Шаг 5 — репозитории no-subscription и QDevice на Pi5

На обоих узлах через **Updates → Repositories** отключён `pve-enterprise` (Disable) и добавлен
**No-Subscription** (Add → Refresh). На Pi5 правило UFW уже разрешало трафик из `192.168.1.0/24`,
что покрывает TCP 5403 от обоих узлов.

Пакеты устанавливаются на **все три** машины:

```bash
# На pve и pve2 (Shell в веб-интерфейсе)
apt update && apt install -y corosync-qdevice
which corosync-qdevice-net-certutil

# На Pi5 (ssh pi5 с рабочей машины)
sudo apt update && sudo apt install -y corosync-qnetd corosync-qdevice
systemctl is-enabled corosync-qnetd
systemctl is-active corosync-qnetd
```

Для штатной команды `pvecm qdevice setup` узел `pve` подключается к Pi5 по SSH как `root`.
На Pi5 действует `PermitRootLogin prohibit-password` (парольный вход root запрещён),
поэтому публичный ключ `/root/.ssh/id_rsa.pub` узла `pve` добавлен в
`/root/.ssh/authorized_keys` на Pi5 с ограничением `from="192.168.1.20,192.168.1.21"`.

Перед принятием host-ключа Pi5 отпечаток сверён по двум независимым путям (с рабочей машины
и с `pve`): `SHA256:2wik0acDi3nSA6AhxR8pAWgeYh9YVx12hqvGlQZ8EFw`.

```bash
# Только на pve (один раз для кластера)
pvecm qdevice setup 192.168.1.10
pvecm status
```

Официальная документация: [Package Repositories](https://pve.proxmox.com/wiki/Package_Repositories),
[`corosync-qnetd`(8)](https://manpages.debian.org/testing/corosync-qnetd/corosync-qnetd.8.en.html),
[`corosync-qdevice`(8)](https://manpages.debian.org/testing/corosync-qdevice/corosync-qdevice.8.en.html).

## Инциденты и разбор

### Инцидент 1: `REMOTE HOST IDENTIFICATION HAS CHANGED` на 192.168.1.21

**Симптом:** после переустановки ОС SSH с рабочей машины отказался подключаться к `192.168.1.21`.

**Причина:** в `~/.ssh/known_hosts` остался ключ старой Ubuntu; новая установка Proxmox
сгенерировала новый ключ хоста. Защита SSH от смены ключа сработала штатно.

**Решение:** удалить устаревшие записи адреса и принять новый ключ после проверки:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R 192.168.1.21
ssh -o StrictHostKeyChecking=accept-new root@192.168.1.21
```

### Инцидент 2: `'/etc/pve/nodes/pve2/pve-ssl.pem' does not exist! (500)` при Join Cluster

**Симптом:** веб-интерфейс `pve2` показал ошибку 500 сразу после нажатия Join.

**Диагностика:** журнал задачи на `pve2` завершился `clusterjoin ... OK`; файл
`/etc/pve/nodes/pve2/pve-ssl.pem` уже существовал на обоих узлах. Рядом в журнале `pveproxy` —
`401 permission denied - invalid PVE ticket` от старой сессии браузера.

**Причина:** ошибка возникла на переходном этапе: страница обратилась к API в момент
генерации сертификата и перезапуска `pveproxy` с новым кластерным сертификатом.

**Проверка, а не повторный join:**

```bash
ls -la /etc/pve/nodes/pve2/
systemctl is-active pve-cluster corosync pveproxy pvedaemon
pvecm status   # Nodes: 2, Quorate: Yes на обоих узлах
```

Повторять join не потребовалось — достаточно обновить страницу и войти заново.

### Инцидент 3: `corosync-qdevice-net-certutil: command not found`

**Симптом:** `pvecm qdevice setup 192.168.1.10` падал дважды:

```text
INFO: copying CA cert and initializing on all nodes
bash: line 1: corosync-qdevice-net-certutil: command not found
INFO: generating cert request
command 'corosync-qdevice-net-certutil -r -n homelab' failed: open3: exec of ... failed
```

**Диагностика:** в Ubuntu/Debian утилита `corosync-qdevice-net-certutil` входит в пакет
**`corosync-qdevice`**, а не `corosync-qnetd`. Сообщения `bash: line 1:` — это вызовы по SSH
на узлах кластера; `open3: exec ... at /usr/share/perl5/PVE/Cmd.pm` — локальный запуск на `pve`,
где пакета также не оказалось. Сообщение `Certificate database (/etc/corosync/qnetd/nssdb)
already exists` — информационное (базу создал пакет при установке), удалять её не нужно.

**Решение:** установить `corosync-qdevice` на Pi5, `pve` и `pve2` и повторить
`pvecm qdevice setup 192.168.1.10` только на `pve`. Аналогичный случай разобран на
[форуме Proxmox](https://forum.proxmox.com/threads/pvecm-qdevice-setup-fails.88681/).

### Побочная находка: `land` в ImagePullBackOff после переезда на VM101

**Симптом:** под `land` на VM101 перешёл в `ImagePullBackOff`.

**Причина:** containerd на VM101 не разрешал `registry.homelab.local` (`no such host`).
Route domain `~homelab.local` в `systemd-resolved` ранее настраивался только на `k3-worker-2`
(см. [land-delivery.md](../land-delivery.md)).

**Статус:** к кластеру Proxmox отношения не имеет, в рамках этой операции не исправлялось;
вынесено в [roadmap](../roadmap.md) и будет учтено в Ansible-плейбуке нового worker.

## Итог

Подтверждённый вывод `pvecm status` на `pve` после настройки:

```text
Votequorum information
----------------------
Expected votes:   3
Highest expected: 3
Total votes:      3
Quorum:           2
Flags:            Quorate Qdevice

Membership information
----------------------
    Nodeid      Votes    Qdevice Name
0x00000001          1    A,V,NMW 192.168.1.20 (local)
0x00000002          1    A,V,NMW 192.168.1.21
0x00000000          1            Qdevice
```

- Кластер `homelab` работает на Proxmox VE 9.3.1 на обоих узлах (`pve` и `pve2`).
- QDevice на Pi5 отдал голос (`0x00000000`), алгоритм `ffsplit` (`A,V,NMW`).
- **Тест отказа:** при `reboot` узла `pve2` на `pve` оставалось 2 голоса (`Total votes: 2`),
  `Quorate: Yes` сохранялся; после возврата `pve2` кластер вернулся к 3 голосам.
- Рабочие VM101–VM104 на `pve` оставались в `running`; мониторинг k3s работает на VM101.

## Границы проверки

- Автоматический перезапуск VM на соседнем узле при отказе узла (HA) **не настраивался и не
  проверялся**: диски VM локальные (LVM-thin), общего или реплицируемого хранилища пока нет.
- Offline-миграция VM между `pve` и `pve2` в рамках этой операции не выполнялась.
- Вторая worker-нода k3s на `pve2` ещё не создана; разрешение `registry.homelab.local` на VM101
  не восстановлено.
- Одновременный отказ Pi5 (QDevice) и одного узла Proxmox не тестировался; порядок
  `pvecm expected 1` описан по документации, практически не прогонялся.

## Инструкция для повторения

1. Обследовать узел-кандидат (шаг 0): убедиться в отсутствии локальных томов и бэкапопригодных
   данных, проверить VT-x, свободные RAM/диск и задержку сети между узлами.
2. Привести apt-репозитории на всех узлах к `pve-no-subscription` и выполнить
   `apt update && apt dist-upgrade` до одинаковой версии Proxmox VE.
3. **До выключения старой ноды:** выполнить `kubectl drain` на живой ноде, убедиться, что поды
   перешли на оставшиеся узлы, затем `kubectl delete node`.
4. Установить Proxmox VE на второй узел (`ext4`, `pve2`, статический IP); обновить устаревшие
   записи `known_hosts` на админских машинах.
5. Выполнить `pvecm create homelab` на `pve` и Assisted Join с `pve2`; после join обновить
   сессию браузера и проверить `pvecm status` (не повторять join по временной ошибке 500).
6. Установить `corosync-qdevice` на **обоих** узлах Proxmox и `corosync-qnetd` + `corosync-qdevice`
   на Pi5; настроить доступ TCP 5403 от узлов до Pi5 и ключевой SSH-доступ `pve → Pi5`.
7. Выполнить `pvecm qdevice setup 192.168.1.10` на `pve`; проверить `Expected votes: 3`,
   `Quorum: 2`, `Flags: Quorate Qdevice` на обоих узлах.
8. Проверить отказ безопасно на пустом узле: `reboot` на `pve2` при наблюдении `pvecm status`
   на `pve`. Только после этого переходить к HA-правилам и созданию рабочих VM на `pve2`.

## Официальная документация

- [Proxmox VE — Host System Administration (обновление и APT)](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html)
- [Proxmox VE — Package Repositories](https://pve.proxmox.com/wiki/Package_Repositories)
- [Proxmox VE — Roadmap, релиз 9.3](https://pve.proxmox.com/wiki/Roadmap#Proxmox_VE_9.3)
- [Proxmox VE — Cluster Manager (`pvecm`)](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Debian Manpages — `corosync-qnetd`(8)](https://manpages.debian.org/testing/corosync-qnetd/corosync-qnetd.8.en.html)
- [Debian Manpages — `corosync-qdevice`(8)](https://manpages.debian.org/testing/corosync-qdevice/corosync-qdevice.8.en.html)
- [Kubernetes — Safely Drain a Node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/)
- [Kubernetes — StatefulSets: Forced Pod Deletion](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#forced-pod-deletion)
- [Proxmox Forum — разбор `corosync-qdevice-net-certutil` при `pvecm qdevice setup`](https://forum.proxmox.com/threads/pvecm-qdevice-setup-fails.88681/)
