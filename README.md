# 🏡 HomeLab Kubernetes Cluster

Declarative GitOps configuration for a bare metal home lab running on MicroK8s. Every workload, secret reference, and Argo CD application is stored in this repository and reconciled into the cluster by Argo CD.

## 📸 Screenshots

| Homepage | Argo CD | Grafana |
| --- | --- | --- |
| ![Homepage](images/homepage.png) | ![ArgoCD](images/argocd.png) | ![Grafana](images/grafana.png) |

## 📊 At a Glance

| Area | Detail |
| --- | --- |
| Cluster | MicroK8s on bare metal, CephFS as primary persistent storage |
| GitOps | Argo CD app of apps (`apps.yml` → `gitops/`) |
| Ingress | Traefik with TLS from cert-manager (Let's Encrypt via Cloudflare DNS01) |
| Networking | MetalLB LoadBalancer IPs, Cloudflare Operator tunnels for public services |
| Identity | Authentik as the central SSO/OIDC provider |
| Registry | Harbor (`reg.ygnv.my.id`) proxying upstream images |
| Secrets | Sealed Secrets in Git, Infisical operator for secrets synced from an external Infisical instance |
| Updates | Keel for image updates, Renovate for version bumps |
| Observability | Prometheus, Grafana, Loki, Tempo, Fluent-bit, Uptime Kuma, plus 8 exporters |

## 🏗️ Architecture

```mermaid
graph TD
    User["User / Browser"] --> CF["Cloudflare Tunnel<br/>(Cloudflare Operator)"]
    User --> LB["MetalLB VIP"]
    CF --> Traefik["Traefik Ingress"]
    LB --> Traefik
    Traefik --> Apps["Services, Tools, Media,<br/>Monitoring, Immich, ..."]
    Traefik --> Argo["Argo CD"]

    Git["Git Repository"] --> Argo
    Argo --> K8s["Kubernetes Manifests"]
    K8s --> Apps
    Renovate["Renovate"] -. "PRs" .-> Git
    Keel["Keel"] -. "image updates" .-> Apps

    Apps --> DB["PostgreSQL / MariaDB / Valkey"]
    Apps --> Storage["CephFS PVCs"]
    Apps --> Metrics["Prometheus / Loki / Tempo"]
    Metrics --> Grafana["Grafana"]
```

## 📂 Repository Structure

| Path | Purpose |
| --- | --- |
| [`apps.yml`](apps.yml) | Root Argo CD application (app of apps) pointing at `gitops/` |
| [`gitops/`](gitops/) | One Argo CD `Application` per directory at the repo root (plus `harbor` Helm chart and `harbor-config`) |
| [`argocd/`](argocd/) | Argo CD itself: upstream install manifest as a Kustomize base, patches, ingress, notifications, OIDC |
| [`cert-manager/`](cert-manager/) | ClusterIssuer (Let's Encrypt + Cloudflare DNS01) |
| [`cloudflare-operator/`](cloudflare-operator/) | ClusterTunnel definitions for exposure through Cloudflare Tunnels |
| [`metallb/`](metallb/) | LoadBalancer IP pool and L2 advertisement |
| [`traefik/`](traefik/) | Ingress controller, TLS store, dashboard route |
| [`kube-system/`](kube-system/) | Keel, Reloader, Sealed Secrets, kubeseal-ui, Portainer Agent |
| [`harbor/`](harbor/) | Harbor Helm values and registry config |
| [`db/`](db/) | PostgreSQL, MariaDB, Valkey, pgAdmin, phpMyAdmin, backup CronJobs |
| [`monitoring/`](monitoring/) | Prometheus, Grafana, Loki, Tempo, Fluent-bit, exporters, alerts |
| [`tools/`](tools/) | Tools for everyday use, grouped by category |
| [`media/`](media/) | Plex/Jellyfin and the *arr automation stack |
| [`services/`](services/) | Personal application services and shared DB backups |
| [`immich/`](immich/) | Immich photo/video server with ML worker |
| [`money/`](money/) | Personal finance app |
| [`pamawas/`](pamawas/) | Observability/AI agent pipeline (ingest, correlator, investigator, scheduler, reporter) |
| [`artex/`](artex/) | ARTEX autonomous pentest platform (Helm values + namespace, storage, secret, ingress) |
| [`docker-compose/`](docker-compose/) | Compose stacks that run outside Kubernetes (e.g. Hermes + Firecrawl) |
| [`images/`](images/) | Screenshots used in documentation |

Each directory has its own README with details on its manifests and configuration.

## 🚀 Bootstrap

### Prerequisites

- MicroK8s (or compatible Kubernetes) with a default `StorageClass`
- `kubectl` and `kustomize` (or `kubectl -k`)
- MetalLB installed (or adjust the `LoadBalancer` services)
- A `kubeseal`-compatible Sealed Secrets controller key pair (see [kube-system/README.md](kube-system/README.md))

### Steps

1. **Install Argo CD** using the Kustomize overlay in `argocd/`:

   ```bash
   kubectl apply -k argocd/
   ```

   This installs Argo CD and applies the custom patches (ingress, resource requests, notifications, OIDC). Some patches depend on sealed secrets and values specific to this cluster, so review `argocd/kustomization.yml` first.

2. **Get the initial admin password** (unless SSO is already wired up):

   ```bash
   kubectl -n argocd get secret argocd-initial-admin-secret \
     -o jsonpath="{.data.password}" | base64 -d
   ```

3. **Register the app of apps**:

   ```bash
   kubectl apply -f apps.yml
   ```

   > `apps.yml` references the `local` AppProject defined in `argocd/project.yml`, which is created by step 1. It restricts sources to this repository and the Harbor Helm chart, and destinations to the cluster namespaces used here.

4. **Watch it converge**:

   ```bash
   argocd app list
   argocd app get apps
   ```

   Argo CD syncs every `Application` under `gitops/`, each with `automated: { prune: true, selfHeal: true }`.

> **Note**: Argo CD lives at `https://argocd.ygnv.my.id`. Adjust domain names, repository URLs, and sealed secrets when adapting this repo to your own cluster.

## 🧩 Applications

### Core Infrastructure

| Component | Location | Notes |
| --- | --- | --- |
| Argo CD | [`argocd/`](argocd/) | Upstream manifest + Kustomize patches, Traefik IngressRoute, Discord notifications, OIDC |
| Traefik | [`traefik/`](traefik/) | Ingress controller that terminates TLS, dashboard at `traefik.ygnv.my.id` |
| MetalLB | [`metallb/`](metallb/) | LoadBalancer IPs on bare metal |
| cert-manager | [`cert-manager/`](cert-manager/) | Let's Encrypt certificates via Cloudflare DNS01 |
| Cloudflare Operator | [`cloudflare-operator/`](cloudflare-operator/) | ClusterTunnels (`ygnv`, `yoganova`) |
| Harbor | [`harbor/`](harbor/) | Private registry at `reg.ygnv.my.id` |
| Keel | [`kube-system/keel/`](kube-system/keel/) | Automated image updates |
| Reloader | [`kube-system/reloader/`](kube-system/reloader/) | Rolling restarts on ConfigMap/Secret changes |
| Sealed Secrets | [`kube-system/sealed-secret/`](kube-system/sealed-secret/) | Controller + daily key backup CronJob |
| kubeseal-ui | [`kube-system/kubeseal-ui/`](kube-system/kubeseal-ui/) | Web UI for sealing secrets |
| Portainer Agent | [`kube-system/portainer/`](kube-system/portainer/) | Remote cluster management |

### Databases

PostgreSQL, MariaDB, and Valkey StatefulSets, pgAdmin, phpMyAdmin, and scheduled backup CronJobs. See [`db/README.md`](db/README.md) and [`db/RESTORE.md`](db/RESTORE.md) for PostgreSQL restore procedures.

### Monitoring

Prometheus, Grafana (with image renderer, provisioned dashboards, and 68 alert rules), Loki, Tempo, Fluent-bit (logs + events), Uptime Kuma, and exporters for nodes, Kubernetes state, Proxmox, X.509 certificates, MikroTik, SNMP, AdGuard, and CP450. See [`monitoring/README.md`](monitoring/README.md).

### Tools

Grouped under [`tools/`](tools/README.md):

| Category | Tools |
| --- | --- |
| AI | FreeLLMAPI |
| Automation | Home Assistant, ESPHome, Hermes, Firecrawl |
| Identity & Security | Authentik, Vaultwarden |
| Storage | FileBrowser, Samba |
| Editors | Outline, Excaliself, BentoPDF, Transmute |
| Cluster & Network | Netbird, Semaphore, Syncthing, Speedtest |
| Dev & Git | Gitea (with scheduled GitHub mirrors), IT-Tools |
| Dashboard & Archiving | Homepage, Archive Team Warrior |

### Media

Plex and Jellyfin (Intel QuickSync transcoding via `/dev/dri`), Radarr, Sonarr, Bazarr, Prowlarr, Transmission, Seerr, Tautulli, Maintainerr, Crosswatch, Tofa, and FlareSolverr. See [`media/README.md`](media/README.md) for the automation workflow.

### Services

Ghost blog, Portfolio (HPA), Linear Next, EcoGuardian, Tolonto, shared DB backup CronJob, and Discord webhook credentials. Public services are exposed through Cloudflare `TunnelBinding` resources. See [`services/README.md`](services/README.md).

### Other Workloads

| Workload | Description |
| --- | --- |
| [Immich](immich/README.md) | Photo and video server with ML accelerated by Intel GPU |
| [Money](money/README.md) | Personal finance app |
| [Pamawas](pamawas/README.md) | Observability and AI agent pipeline |
| [ARTEX](artex/README.md) | Autonomous penetration testing platform (Helm, shared PostgreSQL) |
| [Hermes + Firecrawl Compose stack](docker-compose/hermes-firecrawl/README.md) | Runs outside Kubernetes |

## 🔐 Secrets

Secrets are never committed in plaintext. The workflow is:

```bash
kubectl create secret generic my-secret \
  --namespace tools \
  --from-literal=KEY=value \
  --dry-run=client -o yaml |
  kubeseal --format yaml > tools/path/my-secret.yml
```

Commit the resulting `SealedSecret`. The controller in `kube-system` decrypts it, and Reloader can restart dependent workloads when it changes. The controller's active keys are backed up daily by a CronJob. Keep that backup safe, since sealed secrets cannot be recovered without it.

For secrets synced from Infisical, see [`infisical-operator/README.md`](infisical-operator/README.md).

## 🗄️ Storage & Backups

| Item | Detail |
| --- | --- |
| Persistent volumes | PVCs backed by CephFS; host paths under `/mnt/cephfs/docker/<category>/<app>` |
| Database backups | Scheduled CronJobs in [`db/db-backup.yml`](db/db-backup.yml) and [`services/db-backup/db-backup.yml`](services/db-backup/db-backup.yml) |
| PostgreSQL snapshots | Daily `pg_basebackup` snapshots with restore instructions in [`db/RESTORE.md`](db/RESTORE.md) |
| Sealed Secrets keys | Daily backup CronJob in [`kube-system/sealed-secret/backup.yml`](kube-system/sealed-secret/backup.yml) |
| Grafana state | PostgreSQL is the only persistent store; `/var/lib/grafana` is ephemeral |

## 🔄 Update Workflow

1. Commit a change to this repository.
2. Argo CD detects the diff and syncs the affected application automatically (`selfHeal` corrects drift).
3. **Keel** watches registries and rolls out updated images where enabled.
4. **Renovate** (`renovate.json`) opens PRs for image, Helm chart, and Argo CD application version bumps.
5. Merge the PR; Argo CD applies it.

To force a sync manually:

```bash
argocd app sync <app-name>
```

## 🌐 Service URLs

| Service | URL |
| --- | --- |
| Homepage | `https://dash.ygnv.my.id` (see [`tools/homepage/`](tools/homepage/)) |
| Argo CD | `https://argocd.ygnv.my.id` |
| Grafana | `https://grafana.ygnv.my.id` |
| Prometheus | `https://prometheus.ygnv.my.id` |
| Loki | `https://loki.ygnv.my.id` |
| Uptime Kuma | `https://uptime.ygnv.my.id` |
| Authentik | `https://auth.ygnv.my.id` |
| Harbor | `https://reg.ygnv.my.id` |
| Traefik | `https://traefik.ygnv.my.id` |
| Gitea | `https://git.ygnv.my.id` |
| Immich | `https://immich.ygnv.my.id` |
| Plex | `https://plex.ygnv.my.id` |

The full list lives in [`tools/homepage/config.yml`](tools/homepage/config.yml).

## 🔧 Troubleshooting

### Argo CD application out of sync or stuck

```bash
argocd app list
argocd app get <app-name>
argocd app sync <app-name>
```

### Pods stuck in Pending

```bash
kubectl describe node
kubectl get storageclass
kubectl get events -A --sort-by=.lastTimestamp | tail -30
```

Check node selectors, resource requests, and whether a matching PVC can be bound.

### Storage issues

```bash
kubectl get pv
kubectl get pvc -A
kubectl get storageclass
```

### Certificate or ingress issues

```bash
kubectl get pods -n cert-manager
kubectl get certificates -A
kubectl get clusterissuers
kubectl logs -n traefik -l app.kubernetes.io/name=traefik
```

### Sealed secret not decrypting

```bash
kubectl get pods -n kube-system -l name=sealed-secrets-controller
kubectl get sealedsecrets -A
```

The secret must have been sealed with the current controller key pair (see [`kube-system/README.md`](kube-system/README.md)).

### Useful commands

```bash
kubectl top nodes
kubectl top pods -A
kubectl logs -n <namespace> <pod-name>
kubectl describe pod -n <namespace> <pod-name>
```

### Documentation index

- [GitOps applications](gitops/README.md)
- [Argo CD](argocd/README.md)
- [Traefik](traefik/README.md)
- [MetalLB](metallb/README.md)
- [cert-manager](cert-manager/README.md)
- [Cloudflare Operator](cloudflare-operator/README.md)
- [Harbor](harbor/README.md)
- [kube-system](kube-system/README.md)
- [Databases](db/README.md) · [Restore guide](db/RESTORE.md)
- [Monitoring](monitoring/README.md)
- [Tools](tools/README.md)
- [Media](media/README.md)
- [Services](services/README.md)
- [Immich](immich/README.md)
- [Money](money/README.md)
- [Pamawas](pamawas/README.md)
- [Infisical Operator](infisical-operator/README.md)

## 🤝 Contributing & Adaptation

This is personal infrastructure, shared as a reference. Feel free to fork and adapt it. Expect to replace domains, repository URLs, registry names, sealed secrets, and values specific to this cluster (node names, CephFS paths, IP pools).

## 📜 License

Licensed under the MIT License. See [`LICENSE`](LICENSE).
