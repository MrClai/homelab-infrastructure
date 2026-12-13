# Architecture

Краткое описание того, как устроен homelab и как связаны основные компоненты.

![Homelab architecture](homelab_diagram_v3.png)

*Схема `homelab_diagram_v3.png` отражает состояние до 13.12.2026: Digma PRO #2 на ней ещё показана как bare-metal k3s worker. Ниже описано актуальное состояние.*

## Hardware Layer

Инфраструктура построена на нескольких физических узлах:

- Raspberry Pi 5 (`192.168.1.10`) — k3s control-plane, NFS, MinIO, Docker Registry, а также QDevice (`corosync-qnetd`, TCP 5403) для кворума кластера Proxmox;
- Digma PRO #1 — узел `pve` (`192.168.1.20`) кластера Proxmox VE 9.3.1, рабочие VM101–VM105 и учебные VM;
- Digma PRO #2 — узел `pve2` (`192.168.1.21`) кластера Proxmox VE 9.3.1; до 13.12.2026 был bare-metal k3s worker, сейчас готовится под новые VM;
- GL-MT6000 — основной роутер, DHCP, DNS, Firewall;
- VPS (Germany) — внешняя точка для удалённого доступа через FRP.

## Proxmox Cluster

Узлы `pve` и `pve2` объединены в кластер `homelab` (Corosync поверх Kronosnet, UDP 5405–5412). На обоих узлах Proxmox VE 9.3.1, репозитории переключены на `pve-no-subscription`.

- **Голоса и кворум:** 1 голос `pve` + 1 голос `pve2` + 1 голос QDevice на Pi5 = 3 голоса, порог кворума — 2. Алгоритм QDevice — `ffsplit` (`A,V,NMW` в `pvecm status`).
- **Проверка отказа (13.12.2026):** при перезагрузке `pve2` оставалось 2 голоса (`pve` + QDevice), `Quorate: Yes` сохранялся на `pve`. Без QDevice при 2 голосах на 2 узла отказ любого узла лишал бы кластер кворума.
- **Обслуживание:** если Pi5 (QDevice) и один из узлов выключены одновременно, оставшийся узел теряет кворум; на время такого планового окна применяется `pvecm expected 1`, после возврата узлов голоса пересчитываются автоматически.

## VM Layer (Proxmox)

Все VM созданы и управляются через Terraform. На 13.12.2026 все рабочие VM размещены на узле `pve`:

| VM | Назначение | RAM | IP |
|----|-----------|-----|----|
| VM101 | k3s worker | 4GB | 192.168.1.30 |
| VM102 | Gitea | 2GB | 192.168.1.40 |
| VM103 | Woodpecker CI | 2GB | 192.168.1.50 |
| VM104 | OpenBao | 2GB | 192.168.1.60 |
| VM105 | Ansible control node | 1GB | 192.168.1.80 |

Автозапуск основных сервисных VM задан через Terraform: VM101–VM104 имеют `on_boot = true`. VM105 запускается вручную по необходимости. Порядок зависимого запуска через Proxmox `startup` намеренно не используется из-за требований к расширенным системным правам.

На `pve2` рабочих VM пока нет. Запланирована VM110 (`k3s-worker-02`, `192.168.1.22`, 4 vCPU / 8 GB RAM / 60 GB) через Terraform с последующей установкой k3s-agent через Ansible. Шаблоны (`9000` Ubuntu, `9200` Windows Server 2025) хранятся локально на `pve`.

## Kubernetes Layer

k3s используется как лёгкий Kubernetes-кластер.

- master: Raspberry Pi 5 (`v1.35.6+k3s1`)
- workers: VM101 `k3s-worker` (`192.168.1.30`, `v1.35.6+k3s1`)

13.12.2026 bare-metal worker `k3-worker-2` на Digma PRO #2 выведен из кластера: локальных данных на нём не было, все PVC мониторинга размещены на NFS Pi5. После вывода ноды StatefulSet-поды `prometheus-0` и `alertmanager-0` были пересозданы на VM101 с теми же томами. Восстановление второго worker-узла запланировано в виде VM110 на `pve2`.
- CoreDNS — DNS внутри кластера
- Traefik — Ingress controller
- ArgoCD — GitOps-доставка
- Prometheus / Grafana / Loki / Alertmanager — мониторинг и логи
- Vault Agent Injector — доставка секретов из OpenBao в workloads
- NFS StorageClass — persistent volumes для stateful workloads

Ingress endpoints:

- `argocd.homelab.local`
- `grafana.homelab.local`

## Delivery Flow

```
Gitea → Woodpecker CI → Docker Registry (:5000) → ArgoCD → k3s
```

OpenBao (VM104) подключается отдельно как источник секретов — Vault Agent Injector внутри k3s забирает секреты и монтирует их в поды.

## Secrets

OpenBao — self-hosted Vault-совместимый secrets manager. Стоит вне k3s на VM104. Workloads получают секреты через Vault Agent Injector (mutating webhook).

Grafana adminPassword — через Injector. Секреты в Git не хранятся.

## Storage

- NFS на Pi5 — Kubernetes PersistentVolumes
- MinIO на Pi5 — S3-compatible storage, используется как Terraform state backend
- Docker Registry на Pi5 (:5000) — локальный registry для контейнерных образов
- Локальные диски узлов Proxmox (`local-lvm`, LVM-thin) — диски VM. Общего хранилища между `pve` и `pve2` нет: поддерживается offline-миграция VM между живыми узлами, но live-миграция и автоматический перезапуск VM на соседнем узле при внезапном отказе требуют общего или реплицируемого хранилища (см. ADR-014)

## Remote Access

Домашняя сеть за NAT. Удалённый доступ через FRP tunnel: frpc на Pi5 подключается к frps на VPS в Германии.
