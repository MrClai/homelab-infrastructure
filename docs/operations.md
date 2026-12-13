# Operations

Практические проверки, которые помогают понять, что homelab работает ожидаемо.

Этот документ описывает проверки текущего состояния. Для безопасного внесения изменений используется отдельный порядок [Infrastructure Change Validation](ops/infrastructure-change-validation.md).

## Proxmox Cluster

Что проверять:

- статус кластера и кворума на обоих узлах (`pve` и `pve2`);
- наличие голоса QDevice на Pi5;
- работоспособность `corosync-qnetd` на Pi5;
- доступность портов Corosync и QDevice между узлами.

Примеры команд:

```bash
# На pve и pve2: ожидаем Expected votes: 3, Quorate: Yes, Flags: Quorate Qdevice
pvecm status
pvecm nodes

# Сетевые проверки с узла Proxmox
nc -zv 192.168.1.21 22        # SSH между узлами
nc -zv 192.168.1.10 5403      # QDevice на Pi5

# На Pi5
systemctl status corosync-qnetd --no-pager
ss -lnt | grep 5403
```

При плановом выключении Pi5 (QDevice) вместе с одним из узлов оставшийся узел потеряет кворум. На время такого обслуживания на оставшемся узле выполняется `pvecm expected 1`; после возврата узлов и QDevice corosync пересчитывает голоса автоматически.

## Kubernetes

Что проверять:

- состояние нод;
- namespace и лишние тестовые workloads;
- Service и Ingress;
- CoreDNS и разрешение Service DNS;
- Helm releases;
- состояние ArgoCD applications.

Примеры команд:

```bash
kubectl get nodes -o wide
kubectl get ns
kubectl get ingress -A
kubectl get svc -A
helm list -A
```

## DNS

Что проверять:

- локальные DNS-записи для сервисов;
- Kubernetes Service DNS внутри кластера;
- отсутствие зависимости от ручного обращения по IP там, где можно использовать DNS.

Примеры команд:

```bash
dig service.example.local
kubectl exec dns-debug -- nslookup service.namespace.svc.cluster.local
```

## Remote Access

Что проверять:

- работает ли FRP client;
- какие сервисы опубликованы через VPS;
- нет ли лишних открытых портов;
- не лежат ли токены и пароли в публичных файлах.

Примеры команд:

```bash
systemctl status frpc --no-pager
ss -lntup
```

## Storage

Что проверять:

- NFS export;
- Kubernetes StorageClass;
- PVC/PV;
- свободное место на дисках;
- состояние MinIO и Registry.

Примеры команд:

```bash
kubectl get storageclass
kubectl get pvc -A
kubectl get pv
df -h
```

## Ansible

Healthcheck playbook запускается с VM105 (ansible-control) и проверяет все ноды.

```bash
ansible all -m ping
ansible-playbook playbooks/healthcheck.yml
```

Ожидаемый результат: все управляемые хосты отвечают, uptime / disk / memory в норме.

**Внимание с 13.12.2026:** bare-metal worker `k3-worker-2` (`192.168.1.21`) выведен из эксплуатации, а адрес `192.168.1.21` теперь принадлежит узлу Proxmox `pve2`. До обновления `inventories/homelab/hosts.ini` под новую VM `k3s-worker-02` (`192.168.1.22`) не запускать плейбуки по старой группе `k3s_workers` — Ansible попытается подключиться к гипервизору.

## Backup / Restore

Что бэкапится: OpenBao (Raft snapshot) и MinIO (self-archive, включая Terraform state). Gitea исключена из scope — репозитории дублируются на локальной машине и на GitHub, поэтому не является точкой отказа.
Restore проверен для обоих сервисов в изолированном окружении:

- OpenBao: snapshot восстановлен в отдельный Docker-инстанс — init, unseal
  и Raft committed index подтверждают целостность данных.
- MinIO: 21.09.2026 свежий production-архив восстановлен на VM103 в
  отдельный пустой MinIO на loopback-портах 19000/19001. Объект
  `terraform.tfstate` возвращён через `mc mirror`; SHA-256 до и после
  восстановления совпал, JSON валиден. Production MinIO не останавливался.

OpenBao snapshot и MinIO self-backup — отдельные артефакты в bucket `backups/`.
`backup-minio.sh` намеренно исключает весь bucket `backups`, чтобы не создавать
рекурсивный «backup внутри backup». Offsite-скрипт забирает оба вида артефактов.

```bash
# На VM104 (OpenBao)
./scripts/backup-openbao.sh

# На Pi5 (MinIO)
./scripts/backup-minio.sh

# На локальной машине, при подключении к домашней сети
./scripts/fetch-backups-to-laptop.sh
```
