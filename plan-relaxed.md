# NetworkPolicy Plan — Lightweight Rollout

A lower-effort alternative to [plan.md](plan.md). Same goal (stop flat lateral access to databases, Immich, monitoring and the sealed-secrets controller) but with fewer rules, staged over time, and less chance of breaking long-tail app traffic.

## What we accept for now

- **Ingress first, egress later.** Blocking inbound access to databases/services buys most of the security win with far fewer rules. Egress default-deny (Prometheus scraping everything, Uptime Kuma probes, model downloads, backups talking to Discord/apt, exporters talking to LAN devices) is where most breakage lives, so defer it except for the obvious untrusted case (`money`).
- **Namespace-level allows where fine.** Allow `traefik`/`monitoring`/`pamawas` by namespace instead of pinning every pod label. Slightly broader than necessary, much shorter to maintain.
- **No whole-namespace default-deny in `kube-system` yet.** `kube-system` has system pods not managed in Git (CoreDNS, metrics-server, Calico). Isolate the sensitive pods individually with pod-selected policies instead of selecting everything in the namespace.
- **Keep existing LoadBalancer exposure as a separate task.** `db` postgres/mariadb are still exposed on `10.1.1.57`; that's a Service-type change, not a NetworkPolicy one.

## Step 1 — Lock down databases (`db`)

File: `db/netpol.yml`

- One policy per data pod: `postgres`, `mariadb`, `valkey`. Each policy has `policyTypes: [Ingress]`, which denies all other ingress to that pod.
- Allow the current client namespaces on the database port:
  - `postgres:5432` from namespaces `tools`, `media`, `monitoring`, `harbor`, `pamawas` (namespace selector is enough for now; tighten to pod labels later).
  - `mariadb:3306` from namespaces `tools`, `services`, `monitoring`.
  - `valkey:6379` from namespaces `tools`, `harbor`.
  - Same-namespace backup jobs (`db`) to `postgres:5432` / `mariadb:3306` (allow namespace `db`).
  - `monitoring` namespace to exporter ports `9187`/`9104` (Prometheus scrape).
- `pgadmin` and `phpmyadmin`: allow ingress only from `traefik` namespace port 80.
- Leave **egress untouched** in `db` (backups, pgadmin/phpmyadmin, DNS, apt/Discord continue working). No DNS policy needed while egress is open.

## Step 2 — Lock down Immich (`immich`)

File: `immich/netpol.yml`

- `immich-server`: ingress from `traefik` :2283.
- `immich-machine-learning`: ingress from `immich-server` :3003.
- `db` (immich-db): ingress from `immich-server`, `immich-machine-learning`, and the `immich-pg-snapshots` job (:5432); plus `monitoring` :9187.
- `valkey` (immich-valkey): ingress from `immich-server` :6379.
- Egress left open (OAuth, ML model downloads, backup apt/Discord, DNS). Add a stable `app: immich-db-backup` label to the backup CronJob pod template so its pod can be referenced later.

## Step 3 — Lock down monitoring (`monitoring`)

File: `monitoring/netpol.yml`

Rather than a namespace-wide deny with twenty rules, isolate the front door and the cross-namespace senders/readers:

- Namespace-wide policy: `policyTypes: [Ingress]`, allowed from:
  - namespace `monitoring` (intra-namespace for Prometheus ↔ Grafana ↔ Loki ↔ Tempo ↔ renderer ↔ exporters).
  - namespace `traefik` (IngressRoutes: Grafana, Prometheus, Loki, Uptime Kuma).
  - namespace `pamawas` (queries Prometheus/Loki/Grafana, sends traces).
  - namespace `tools` (Homepage `siteMonitor` hits Grafana/Prometheus/Uptime Kuma; Authentik sends traces).
  - namespace `harbor`, `services`, `argocd` (OTLP traces to Tempo; Argo CD tracing is patched in `argocd/patches/configmap-cm.yml`).
  - namespace `kube-system` (kubeseal-ui-api → Tempo :4318).
  - `ipBlock 10.1.1.0/24` UDP 5140/5141/5143 to `alloy-syslog` (external router syslog).
- Prometheus scrape ingress from `monitoring` already covered by the namespace-wide rule.
- **Egress left open** in monitoring for now: Prometheus scrapes across all namespaces and nodes, Uptime Kuma probes arbitrary targets, exporters reach LAN devices, Loki/Tempo reach rustfs, Grafana reaches OIDC/plugins/Discord. Revisit only after adding matching egress rules per target namespace.
- Important: because monitoring is now restricted to known sources, every later namespace you lock down must still allow ingress from `monitoring` for Prometheus scrape ports.

## Step 4 — Protect sealed-secrets (`kube-system`)

File: `kube-system/netpol.yml` (add to `kube-system/kustomization.yaml`)

Do **not** apply a namespace-wide default deny here yet. Isolate just the sensitive pods:

- `sealed-secrets-controller` (match `name: sealed-secrets-controller`): ingress only from `kubeseal-ui-api` pod in `kube-system` on :8080 (and optionally `monitoring` on :8081).
- `kubeseal-ui-api` (`app=kubeseal-ui`, `app.kubernetes.io/component=api`): ingress only from `traefik` on :8080.
- `kubeseal-ui` frontend: ingress only from `traefik` on :80.
- `keel`: ingress only from `traefik` on :9300.
- `portainer-agent`: ingress only from LAN `10.1.1.0/24` on :9001 (narrow later to the Portainer server IP).
- Leave CoreDNS, metrics-server and Calico untouched.
- **Egress left open** in kube-system for now; the controller still needs the Kubernetes API for cluster-wide Secret watching.

Note: this protects the controller over the network. The hard requirement — not giving arbitrary pods API access to read the kube-system key Secret — still needs egress restrictions in those pods' namespaces (see Step 5) and RBAC review.

## Step 5 — High-value egress: `money` (and later `tools/firecrawl`)

File: `money/netpol.yml`

- `policyTypes: [Ingress, Egress]` on all pods:
  - Ingress: none (no Services/IngressRoutes in `money`, so deny all is breaking-free).
  - Egress: DNS to `kube-system`/`k8s-app=kube-dns` :53 UDP/TCP, plus internet only:
    ```yaml
    egress:
      - to:
          - ipBlock:
              cidr: 0.0.0.0/0
              except: [10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 169.254.0.0/16]
    ```
    (Proxyware clients use arbitrary outbound ports; leave ports open but exclude all private/cluster ranges, so they cannot reach databases, pods, services, or the API at `10.1.1.11` / `10.152.183.1`.)
- Later, do the same for `tools` (at least `firecrawl-*` pods): allow DNS, `db` valkey :6379, and public internet (excluding cluster CIDRs). Full `tools` default-deny can wait.

## Step 6 — Everything else, when convenient

Repeat Step 1-style **ingress-only** isolation per app namespace (`tools`, `services`, `media`, `harbor`, `pamawas`, `traefik`, `argocd`, `cert-manager`, `cloudflare-operator-system`, `metallb-system`):

- Allow `traefik` ingress to web apps.
- Allow app→DB/Redis ports where used (known list is in `plan.md`).
- Allow `monitoring` ingress for Prometheus scrape ports.
- Leave egress open until each namespace has a dedicated pass.

## Rollout notes

- One commit per namespace; `gitops` apps have automated prune+self-heal, so reverting is a `git revert`.
- NetworkPolicies are additive: after each change check `kubectl -n <ns> get netpol`, app logins, Prometheus `/-/targets` all `up`, Grafana/Loki/Tempo, Immich upload/OAuth/ML, `kubectl -n kube-system logs -l k8s-app=calico-node --tail=20`, and all pods `Ready`.
- Negative check: from a `money` pod, `nc -zv postgres.db 5432`, `nc -zv valkey.db 6379`, `nc -zv sealed-secrets-controller.kube-system 8080`, and API access should all time out.
- Remember kubelet probes originate from the node and are not affected by pod NetworkPolicy in Calico; still confirm no readiness failures after each step.
- Remaining gaps knowingly deferred: egress default-deny in priority namespaces (so a compromised `db`/`immich`/`monitoring` pod can still reach the API and other namespaces outbound), and LAN exposure via LoadBalancer Services.
