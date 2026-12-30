# NetworkPolicy Implementation Plan

Status: **planned** — no NetworkPolicies exist in this repo outside the Argo CD upstream bundle.
Scope: add default-deny ingress/egress, allow-DNS, and explicit app-to-app rules per namespace.
Priority rollout: `db` → `immich` → `monitoring` → `kube-system`, then the remaining namespaces.

## Findings (baseline)

- CNI is **Calico** (`calico-node` DaemonSet in `kube-system`, 4/4 nodes). NetworkPolicy is enforced.
- Only 7 NetworkPolicies exist in the live cluster: the upstream Argo CD manifests in `argocd/`. All are `policyTypes: [Ingress]` with `ingress: [{}]` (they allow all ingress to the selected pod and do not restrict egress).
- Every other namespace is flat:
  - anything can reach `postgres.db` (5432), `mariadb.db` (3306), `valkey.db` (6379)
  - anything can reach `immich-db` (5432) and `immich-valkey` (6379)
  - anything can reach `sealed-secrets-controller` (8080) and the Kubernetes API
- `postgres` and `mariadb` Services are `LoadBalancer` on `10.1.1.57`, so the databases are also exposed on the LAN. NetworkPolicies only protect pod traffic; removing/restricting the LoadBalancer exposure is a separate follow-up.
- Pod CIDR `10.41.0.0/16`, Service CIDR `10.152.183.0/24`, Node/LAN `10.1.1.0/24`, Kubernetes API service `10.152.183.1:443` (apiserver endpoint `10.1.1.11:16443`). CoreDNS is `kube-system/kube-dns` (pods `k8s-app=kube-dns`, port 53 TCP/UDP; upstream forwarders `10.1.1.50`, `10.1.1.1`).
- Ingress is **Traefik** (`traefik` namespace, pods `app=traefik`). Metrics scraping is **Prometheus** (`monitoring`, pod `app=prometheus`). `/etc/resolv.conf` / CoreDNS stays the only permitted DNS path.

### Problems to fix in the same change set

1. **Jobs have no stable labels.** `CronJob` pods (`db-pg-*`, `db-mariadb-*`, `immich-pg-snapshots`, `sealed-secrets-backup`, `pamawas-schema-migration`) only get `job-name`/`controller-uid` labels; those labels change on every run (`job-name` includes a timestamp). Add a stable `app: <name>-backup` label to each `jobTemplate.spec.template.metadata.labels` so policies are reusable across runs.
2. **`sealed-secrets-controller` pod label is `name: sealed-secrets-controller`** (not `app`). Use `name: sealed-secrets-controller` in selectors (or add `app: sealed-secrets-controller` to its template).
3. **kube-system system pods**: `coredns` (`k8s-app=kube-dns`), `metrics-server` (`k8s-app=metrics-server`), `calico-node` / `calico-kube-controllers` (`k8s-app=...`, hostNetwork). Do not select hostNetwork pods accidentally; select only the workloads listed below.
4. **Prometheus scrapes across namespaces** (job targets in `monitoring/prometheus/prometheus-config.yml`): `monitoring`, `pamawas`, `default` (kubernetes endpointslice), `kube-system` (kube-dns :9153), `metallb-system`, `argocd`, `services`, `db`, `immich`, `tools`, `cloudflare-operator-system`, `traefik`, `cert-manager`, `harbor`, plus host kubelet (`:10250`) and node-exporter (`:9100`). Each target namespace needs an ingress allow from `monitoring`/`app=prometheus` at the exact port. Add these allow rules **before** or **in the same PR** as default-deny in the target namespace, otherwise scraping breaks.
5. **Kubelet probes**: readiness/liveness probes come from the node, not a pod. Calico does not apply pod NetworkPolicy to host-originated traffic, so probes should continue to pass. Verify after each phase.
6. **FQDN egress is not supported by NetworkPolicy.** Use `ipBlock` with `except` for cluster ranges when an app needs internet:
   ```yaml
   egress:
     - to:
         - ipBlock:
             cidr: 0.0.0.0/0
             except: [10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 10.41.0.0/16, 10.152.183.0/24]
   ```
   Prefer pinned ports (443, and 80 only where needed). For LAN devices (Proxmox, routers, AdGuard, SNMP, syslog) allow `10.1.1.0/24` on the specific ports.

## Conventions

- One file per namespace: `<namespace>/networkpolicy.yml` (directory-based Argo apps pick it up automatically; kustomized apps add it to their `kustomization.*`).
- Naming: `<workload>-allow-<purpose>` / `<namespace>-default-deny`.
- Every policy has labels `app.kubernetes.io/managed-by: argocd` and `policy: network` for auditability.
- Every namespace gets:
  1. `default-deny-all`: `podSelector: {}`, `policyTypes: [Ingress, Egress]`, no rules. This blocks everything not explicitly allowed.
  2. `allow-dns-egress`: egress to `namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}` + `podSelector: {matchLabels: {k8s-app: kube-dns}}`, ports 53/UDP and 53/TCP.
  3. Explicit ingress/egress allows for the workloads below.
- Namespace selectors use the automatic label `kubernetes.io/metadata.name: <ns>` (present on all namespaces in this cluster).
- Intra-namespace traffic is **not** automatically allowed by `default-deny-all`; add explicit same-namespace rules (`podSelector` + `policyTypes`) for each app-to-db/app-to-app flow.
- Keep policies as additive allow rules; never use `{}` without a port/peer check.

## Phase 1 — `db` (highest value)

File: `db/networkpolicy.yml`.

### Ingress

| Target pod (`app`) | Port | Allowed source |
| --- | --- | --- |
| `postgres` | 5432 TCP | `tools`: `app in (authentik-server, authentik-worker, outline, firecrawl-api, firecrawl-worker, semaphore)`; `media`: `app=tofa`; `monitoring`: `app=grafana`; `harbor`: `app=harbor, app.kubernetes.io/component in (core, exporter, jobservice, registry)`; `pamawas`: `app` matching `pamawas-*` (correlator, ingest, investigator, reporter, scheduler, schema-migration) |
| `postgres` | 5432 TCP | intra-ns backup jobs (`app=pg-dumps, app=pg-snapshots`) and `postgres` replication (if replicas added later) |
| `postgres` | 9187 TCP | `monitoring` + `app=prometheus` |
| `mariadb` | 3306 TCP | `tools` + `app=gitea`; `monitoring` + `app=uptime-kuma`; `services` + `app in (linear-next, ecoguardian)` |
| `mariadb` | 3306 TCP | intra-ns backup jobs (`app=mariadb-dumps, app=mariadb-snapshots, app=mariadb-replica-snapshots`) |
| `mariadb` | 9104 TCP | `monitoring` + `app=prometheus` |
| `valkey` | 6379 TCP | `tools`: `app in (authentik-server, authentik-worker, outline, firecrawl-api, firecrawl-worker)`; `harbor`: `app=harbor, app.kubernetes.io/component in (core, exporter, trivy)` |
| `pgadmin`, `phpmyadmin` | 80 TCP | `traefik` + `app=traefik` (IngressRoutes `pgadmin.ygnv.my.id`, `phpmyadmin.ygnv.my.id`) |

### Egress

| Pod (`app`) | Destinations |
| --- | --- |
| all (`podSelector: {}`) | DNS to `kube-system`/`k8s-app=kube-dns` :53 TCP+UDP |
| `postgres`, `valkey`, `postgres-exporter`, `mysqld-exporter`, `pgadmin`, `phpmyadmin` | DNS only; `pgadmin`/`phpmyadmin` also need egress to `postgres`/`mariadb` :5432/:3306 inside `db` |
| `pg-dumps`, `pg-snapshots`, `mariadb-dumps`, `mariadb-snapshots`, `mariadb-replica-snapshots` | intra-ns `postgres` :5432 / `mariadb` :3306; internet :443 for Discord webhook (`discord.com`) and Debian/Alpine package repos (scripts run `apt-get`/`apk add` at runtime). Either allow `0.0.0.0/0` :80/:443 with CIDR excludes above, or (preferred) bake `curl`/`jq`/clients into the images and keep only :443 to Discord. |

Also add `app:` labels to backup `jobTemplate` pod templates so the egress rules can match them.

## Phase 2 — `immich`

File: `immich/networkpolicy.yml`.

### Ingress

| Target pod (`app`) | Port | Allowed source |
| --- | --- | --- |
| `immich-server` | 2283 TCP | `traefik` + `app=traefik` |
| `immich-machine-learning` | 3003 TCP | intra-ns `app=immich-server` |
| `db` (`immich-db`) | 5432 TCP | intra-ns `app in (immich-server, immich-machine-learning)` and backup job `app=immich-db-backup` (add this label to `immich/db-backup.yml` job template) |
| `db` (`immich-db`) | 9187 TCP | `monitoring` + `app=prometheus` |
| `valkey` (`immich-valkey`) | 6379 TCP | intra-ns `app=immich-server` |

### Egress

| Pod (`app`) | Destinations |
| --- | --- |
| all | DNS to `kube-system`/`k8s-app=kube-dns` :53 |
| `immich-server` | intra-ns `db` :5432, `valkey` :6379, `immich-machine-learning` :3003; internet :443 for OAuth (`auth.ygnv.my.id`, resolves to `10.1.1.55`) and external API checks |
| `immich-machine-learning` | intra-ns `db` :5432; internet :443 (HuggingFace/model downloads, optional but needed if models are not pre-cached) |
| `db` | DNS only (add replication rule only if replicas are added; `pg_hba.conf` currently allows replication from `0.0.0.0/0`) |
| `valkey` | DNS only |
| `immich-db-backup` | intra-ns `db` :5432; internet :80/:443 for apt repos and Discord webhook (same caveat as db backups) |

## Phase 3 — `monitoring`

File: `monitoring/networkpolicy.yml`.

This is the hub: it needs broad **egress** (scraping) and IP-specific **ingress** from Traefik and clients. Prefer least privilege per pod rather than namespace-wide egress.

### Ingress

| Target pod (`app`) | Port | Allowed source |
| --- | --- | --- |
| `prometheus` | 9090 TCP | `traefik` + `app=traefik`; `monitoring` `app=grafana`; `pamawas` `app` matching `pamawas-*`; `tools` `app.kubernetes.io/name=homepage` (siteMonitor) |
| `grafana` | 3000 TCP | `traefik` + `app=traefik`; `pamawas` (`app` matching `pamawas-*`); `tools` `app.kubernetes.io/name=homepage`; `monitoring` `app=grafana-image-renderer` (callback); `monitoring` `app=prometheus` (scrape) |
| `grafana-headless` (`app=grafana`) | 9094 TCP+UDP | `monitoring` + `app=grafana` (HA peers) |
| `grafana-image-renderer` | 8081 TCP | `monitoring` + `app=grafana` |
| `loki` | 3100 TCP | `monitoring` + `app in (fluent-logs, fluent-events, alloy-syslog, grafana, prometheus)`; `pamawas` (`app` matching `pamawas-*`) |
| `tempo` | 4317, 4318 TCP | `traefik` + `app=traefik`; `harbor` + `app=harbor, app.kubernetes.io/component=core`; `pamawas` (`app` matching `pamawas-*`, includes schema-migration job); `argocd` (the controller that has `tracing.otlp.endpoint` set via `argocd/patches/configmap-cm.yml`); `tools` + `app=authentik-server`; `services` + `app=portfolio`; `kube-system` + `app=kubeseal-ui, app.kubernetes.io/component=api`; `monitoring` + `app in (grafana, grafana-image-renderer)` |
| `tempo` | 14268/9411 TCP | only if Jaeger/Zipkin senders exist (none found in repo); omit until needed |
| `uptime-kuma` | 3001 TCP | `traefik` + `app=traefik`; `tools` + `app.kubernetes.io/name=homepage` (siteMonitor) |
| `kube-state-metrics` | 8080 TCP | `monitoring` + `app=prometheus` |
| `node-exporter` | 9100 TCP | `monitoring` + `app=prometheus` (traffic arrives from node IP; hostNetwork pod policy still applies on the pod IP/host; verify scrape) |
| exporters: `pve-exporter` 9221, `snmp-exporter` 9116, `mktxp` 49090, `cp450-exporter` 9817, `x509-exporter` 9793, `adguard-exporter` 9618 | their metric ports | `monitoring` + `app=prometheus` |
| `alloy-syslog` | 12345 TCP, 5140/5141/5143 UDP | `ipBlock: 10.1.1.0/24` (LoadBalancer `10.1.1.54` receives router/AP syslog); optionally narrow to the router/AP IPs |
| `grafana` / `loki` / `prometheus` | via Traefik IngressRoutes | `traefik` `app=traefik` |

### Egress

| Pod (`app`) | Destinations |
| --- | --- |
| all | DNS to `kube-dns` :53 |
| `prometheus` | Kubernetes API `10.152.183.1:443` and `10.1.1.0/24:16443` (service discovery/watch), kubelet `10.1.1.0/24:10250`; node-exporter `10.1.1.0/24:9100`; intra-ns scrape targets: `prometheus` 9090, `loki` 3100, `tempo` 3200, `grafana` 3000, `x509-exporter` 9793, `uptime-kuma` 3001, `mktxp` 49090, `cp450-exporter` 9817, `kube-state-metrics` 8080, `pve-exporter` 9221, `snmp-exporter` 9116; cross-namespace scrape targets (see Phase 5 target ingress, add together): `pamawas` pods annotated scrape :8080; `db` mariadb 9104 / postgres 9187; `immich` db 9187; `tools` authentik-server 9300 / gitea 3000; `cloudflare-operator-system` cloudflared 2000 / operator 8443; `traefik` 8899; `cert-manager` http-metrics; `harbor` exporter 8001; `metallb-system` speaker/controller metrics (HTTPS, port from annotations); `argocd` server 8083 / repo-server 8084 / application-controller 8082; `services` ghostdb 9104; `kube-system` kube-dns 9153; `default` kubernetes endpoint `10.1.1.0/24:16443`. (Expect `pve-exporter`/`snmp-exporter` on Prometheus side only as the HTTP proxy target; those exporters do the actual outbound target calls.) |
| `grafana` | `db` `postgres` :5432; intra-ns `prometheus` 9090, `loki` 3100, `tempo` 3200, `grafana-image-renderer` 8081, `grafana` 9094 TCP+UDP; internet :443 for `auth.ygnv.my.id` (resolves to `10.1.1.55`), Grafana Cloud assistant endpoint, plugin downloads (`grafana.com`), and Discord alert contact point; DNS |
| `grafana-image-renderer` | intra-ns `grafana` :3000 (callback) and `tempo` :4317; DNS |
| `loki` | `rustfs.ygnv.my.id` resolves to Traefik LB `10.1.1.55:443`; allow `10.1.1.55/32` :443 (or the rustfs backend IP); DNS |
| `tempo` | `10.1.1.55:443` (rustfs S3); intra-ns `prometheus` 9090 (remote_write); DNS |
| `fluent-logs`, `fluent-events` | Kubernetes API (`10.152.183.1:443`, `10.1.1.0/24:16443`); intra-ns `loki` :3100; DNS |
| `alloy-syslog` | intra-ns `loki` :3100; DNS |
| `uptime-kuma` | `db` `mariadb` :3306; monitors HTTP/HTTPS/TCP targets across LAN/internet — allow `0.0.0.0/0` excluding cluster CIDRs on 80/443 (plus any non-HTTP monitor ports actually configured, e.g. 22/5432 if monitored) or enumerate; DNS |
| `pve-exporter` | Proxmox endpoints (LAN `10.1.1.0/24`:8006; verify from secret env in `pve-exporter-cred`); DNS |
| `mktxp` | MikroTik API ports on LAN (`10.1.1.0/24`, ports 8728/8729 per config); DNS |
| `adguard-exporter` | AdGuard host on LAN (`10.1.1.0/24`, port from `adguard-exporter-cred`); DNS |
| `cp450-exporter` | its target endpoint (verify from `monitoring/cp450/cp450-cred.yml`; allow only that IP/CIDR and port); DNS |
| `snmp-exporter` | network devices on LAN (`10.1.1.0/24`) UDP 161; DNS |
| `x509-exporter`, `kube-state-metrics`, `node-exporter` | DNS only (x509 reads host mounts; node-exporter hostNetwork) |

## Phase 4 — `kube-system` (protects the sealed-secrets private key)

File: `kube-system/networkpolicy.yml` (add to `kube-system/kustomization.yaml`).

Important: default-deny applies to pods in `kube-system`, but keep `calico-node`, `calico-kube-controllers` (hostNetwork) out of scope. Create targeted policies and **verify Calico continues running**; do not assume hostNetwork pods are selected by podSelector policies. If in doubt, exclude them by not using a namespace-wide ingress/egress rule that breaks their host traffic — they run on host network and do not have Calico endpoints, so podSelector rules don't apply to them, but validate with `kubectl logs -n kube-system -l k8s-app=calico-node`.

### Ingress

| Target pod | Port | Allowed source |
| --- | --- | --- |
| `sealed-secrets-controller` (`name: sealed-secrets-controller`) | 8080 TCP | intra-ns `app=kubeseal-ui, app.kubernetes.io/component=api` (cert endpoint `KUBESEAL_CERT_URL` + seal/decrypt) — pod is in `kube-system`, same namespace as controller |
| `sealed-secrets-controller` | 8081 TCP | `monitoring` + `app=prometheus` (metrics; currently not scraped in config, optional) |
| `kubeseal-ui-api` (`app=kubeseal-ui, component=api`) | 8080 TCP | `traefik` + `app=traefik` (`sealer.ygnv.my.id/api`) |
| `kubeseal-ui` frontend (`app=kubeseal-ui, component=ui`) | 80 TCP | `traefik` + `app=traefik` (`sealer.ygnv.my.id`) |
| `keel` (`app=keel`) | 9300 TCP | `traefik` + `app=traefik` (`keel.ygnv.my.id`) |
| `discord-keel-bridge` (`app=discord-keel-bridge`) | 5000 TCP | intra-ns `app=keel` |
| `portainer-agent` (`app=portainer-agent`) | 9001 TCP | `ipBlock` for the Portainer server/LAN that connects to the agent (LB `10.1.1.55:9001` and externalIP `10.1.1.11:9001`; start with `10.1.1.0/24`, narrow once the Portainer server address is known) |
| `kube-dns` (`k8s-app=kube-dns`) | 53 TCP+UDP | all pods in all namespaces (`namespaceSelector: {}` + pod selector or `ipBlock 10.41.0.0/16`) |
| `kube-dns` | 9153 TCP | `monitoring` + `app=prometheus` |
| `metrics-server` (`k8s-app=metrics-server`) | 4443 TCP | Kubernetes API server aggregation; allow `ipBlock 10.1.1.0/24` :4443 (apiserver endpoint on kube-1 `10.1.1.11`) and service source if observed |
| `reloader-reloader` | 9090 TCP | optional `monitoring` + `app=prometheus` (not currently scraped) |

### Egress

| Pod | Destinations |
| --- | --- |
| all | DNS to `kube-dns` :53 |
| `sealed-secrets-controller` | Kubernetes API `10.152.183.1:443` + `10.1.1.0/24:16443` (cluster-wide Secret watch), DNS only |
| `kubeseal-ui-api` | intra-ns `sealed-secrets-controller` :8080; Kubernetes API; `monitoring` `tempo` :4318; internet :443 for GitHub API/git (`github.com`, `api.github.com`) to open PRs; `10.1.1.55:443` for OIDC issuer `https://auth.ygnv.my.id`; DNS |
| `kubeseal-ui` frontend | DNS only |
| `keel` | Kubernetes API; registries `10.1.1.55:443` (`reg.ygnv.my.id`) and internet :443 (`ghcr.io`, Docker Hub); intra-ns `discord-keel-bridge` :5000; DNS |
| `discord-keel-bridge` | internet :443 (`discord.com`) and/or its configured `DISCORD_BRIDGE_URL`; DNS |
| `reloader-reloader` | Kubernetes API; DNS |
| `portainer-agent` | Kubernetes API; DNS (and Portainer server if it dials out — verify) |
| `sealed-secrets-backup` CronJob (`app=sealed-secrets-backup`, add label) | Kubernetes API; DNS only |
| `kube-dns` | upstream DNS `10.1.1.50:53`, `10.1.1.1:53` UDP+TCP; Kubernetes API for service records; DNS |
| `metrics-server` | Kubernetes API; kubelet `10.1.1.0/24:10250`; DNS |

`calico-node` / `calico-kube-controllers` are hostNetwork: leave them out of the pod policies; verify Calico health after rollout.

## Phase 5 — Remaining namespaces (follow-up)

Apply the same default-deny + DNS + explicit allow pattern. Known flows to encode before enabling default-deny:

- **`traefik`**: ingress on LoadBalancer ports 80/443/22/8080/1514/1515/8899 from LAN/Cloudflare; egress to every IngressRoute backend port (e.g. `db` pgadmin/phpmyadmin :80, `immich` :2283, `monitoring` :3000/:9090/:3100/:3001, `kube-system` :9300/:80/:8080, `tools`, `media`, `services`, `argocd`, `harbor`, `pamawas`, `traefik-valkey` :6379), Kubernetes API for CRD provider, `monitoring` tempo :4317, DNS. Also ingress to `traefik-valkey` 6379 from `app=traefik`.
- **`tools`**: ingress from Traefik to each web app; egress DB rules to `db` (postgres/valkey/mariadb), `monitoring` tempo :4318, internet (auth OIDC, Gitea mirrors, AI endpoints, updates); `send` rules per app.
- **`services`**: ingress from Traefik + Cloudflare TunnelBindings; egress to `db` mariadb (linear-next/ecoguardian), `monitoring` tempo :4318 (portfolio), Discord; `ghostdb` internal only.
- **`media`**: ingress from Traefik/LB; egress to `db` postgres :5432 (`tofa`), `monitoring` tempo? no; internet for *arr indexers/downloads; Transmission/FlareSolverr outbound.
- **`harbor`**: ingress from Traefik/LB; egress to `db` postgres :5432 and valkey :6379 (core/exporter/jobservice/registry/trivy), `monitoring` tempo :4318, `monitoring` prometheus scrape ingress 8001, internet for registry proxy/Trivy DB updates.
- **`pamawas`**: ingress from Traefik (ingest webhook) + Grafana alert contact points; egress to `db` postgres :5432, `monitoring` prometheus 9090/loki 3100/grafana 3000/tempo 4317, internet LLM endpoints (`integrate.api.nvidia.com`, `freellmapi.ygnv.my.id`).
- **`argocd`**: replace the 7 permissive `ingress: [{}]` policies with scoped rules; ingress from Traefik; egress to Git/GitHub, `monitoring` tempo :4317, Kubernetes API, ingress to repo-server etc. Prometheus scrape ingress :8082/:8083/:8084 from `monitoring`.
- **`money`**: no Services and no Ingress. Default-deny all ingress; egress DNS + internet (proxyware clients use arbitrary destination ports; allow `0.0.0.0/0` excluding cluster CIDRs, or enumerate the providers' endpoints). This immediately blocks `money/*` from reaching cluster databases and the API.
- **`cert-manager`**, **`metallb-system`**, **`cloudflare-operator-system`**: default-deny; allow Kubernetes API, DNS, ACME/Cloudflare APIs, LAN/BGP traffic (MetalLB speaker) and Prometheus scrape ingress.
- **`services`/`tools` GHCR/registry mirrors**: registry pull traffic is node-level (containerd), not pod network, so pod egress policies do not affect image pulls.

## Rollout and validation

1. Add stable pod labels (`app` on CronJob templates, `sealed-secrets-controller` selector check) and add `allow-dns-egress` + `default-deny-all` in `db` only; rename/verify no client missed using the inventory below. Do not flip `monitoring` default-deny until its scrape allow rules exist both sides.
2. Validate per namespace before moving to the next:
   - `kubectl -n db get networkpolicy`
   - from each client, confirm allowed path works: `kubectl -n tools exec deploy/authentik-server -- ...` (or `psql`/`redis-cli`/`curl` via a debug pod with matching labels: `kubectl run netpol-check -n tools --labels app=authentik-server --image=nicolaka/netshoot --rm -it -- sh` → `nc -zv postgres.db 5432`, `nc -zv postgres.db 5432` negative test from `money` must time out).
   - `kubectl -n monitoring rollout restart deploy/prometheus` or reload; check Prometheus `/-/targets` for every job `up == 1` (watch for `db`, `immich`, `kube-system`, `traefik`, `argocd`, `tools`, `harbor`, `services`, `metallb-system`, `cert-manager`, `cloudflare-operator-system`, `pamawas`).
   - `kubectl -n immich exec deploy/immich-server -- wget -qO- http://immich-machine-learning:3003/ping`; `curl -I https://immich.ygnv.my.id`; upload a photo to exercise server→db/valkey/ML.
   - `kubectl exec -n kube-system deploy/sealed-secrets-controller -- wget -qO- http://127.0.0.1:8080/v1/cert.pem` (self), and from `kubeseal-ui-api` pod to controller; verify `kubeseal` workflow / UI sealing.
   - `kubectl -n monitoring logs deploy/grafana`, `kubectl -n monitoring exec deploy/grafana -- wget -qO- http://prometheus:9090/-/ready`, alert delivery test.
   - `kubectl get pods -A` — no probes failing; `kubectl -n kube-system logs -l k8s-app=calico-node --tail=30` healthy.
3. Commit phases separately (one PR or one commit per namespace) so Argo CD can sync and revert independently. `gitops/*.yml` has `automated: {prune, selfHeal}`, so removing a policy reverts the block quickly.
4. Update README/docs (the README claims networks are flat; after implementation note the NetworkPolicy layout and the remaining `db` LoadBalancer exposure follow-up).

## Risks and non-goals

- **Risk: silent breakage of Prometheus scraping, alerting, OAuth flows, and Traefik ingress** — mitigate by adding both source egress and destination ingress in the same commit and validating `/-/targets` and app logins before closing each phase.
- **Risk: egress default-deny breaks backup CronJobs** that `apt-get`/`apk add` at runtime or post to Discord; either allow the internet egress (with cluster CIDR excludes) or switch images to preinstalled tools (recommended long-term).
- **Risk: hostNetwork pods** (`node-exporter`, `calico-node`) and kubelet probes behave differently; test after rollout.
- **Non-goal:** network-layer restriction of LAN-exposed `LoadBalancer` Services (`db/postgres` 10.1.1.57:5432, `db/mariadb`, `traefik`, `portainer-agent`, `alloy-syslog`); track separately (restrict `loadBalancerSourceRanges` or move to ClusterIP).
- **Non-goal:** FQDN-based egress and DNS-layer filtering; NetworkPolicy is IP/port/label based. Calico global policies / egress gateway can be considered later.
- **Non-goal:** application auth hardening (kubeseal-ui, `PMA_ARBITRARY`, Postgres `0.0.0.0/0` replication HBA) beyond what NetworkPolicy can bound.
