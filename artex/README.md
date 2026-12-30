# 🛡️ ARTEX

Autonomous penetration testing platform (self-hosted, LLM-driven), deployed from the upstream Helm chart in `deploy/helm/artex` at tag `v0.7.2` (images `ghcr.io/baarai/artex*:0.7.2`).

## Structure

| File | Purpose |
| --- | --- |
| `values.yaml` | Helm values: shared Postgres, CIDRs, claims, network policy, ingress peer |
| `config/namespace.yml` | `artex` namespace (Pod Security `baseline`; task pods meet `restricted`) |
| `config/storage.yml` | CephFS-backed PV/PVCs (`artex-data`, `artex-keys`, `artex-sandbox`, RWX) |
| `config/artex-secrets.yml` | SealedSecret with `POSTGRES_PASSWORD` (shared Postgres) and `ARTEX_RUNNER_TOKEN` |
| `config/ingress.yml` | Traefik Ingress for `artex.ygnv.my.id` |

Argo CD manages this with two applications:

- **`artex`** (`gitops/artex.yml`) — the Helm release from `https://github.com/BaaRai/ARTEX.git` at `v0.7.2`, values from `artex/values.yaml`.
- **`artex-config`** (`gitops/artex-config.yml`) — the `artex/config/` manifests (namespace, PVCs, sealed secret, ingress).

The chart is taken from the same tag as the images: its ValidatingAdmissionPolicies only admit the task pods that version of the runner builds.

## Database

The bundled PostgreSQL is disabled. ARTEX uses the shared PostgreSQL in the `db` namespace:

- Host: `postgres.db.svc.cluster.local:5432`
- Database: `artex` (owned by `postgres`)
- Credentials: the `artex-secrets` SealedSecret carries the `postgres` password from `pg-cred`

A `patch` to `networkPolicy.panelEgressTo` lets the panel reach `db/postgres` on 5432 (the chart's default egress otherwise blocks in-cluster addresses).

## Access

- URL: `https://artex.ygnv.my.id` (Traefik, wildcard TLS from the default store)
- First start: the one-time setup token is in the panel log:

  ```bash
  kubectl -n artex logs deploy/artex-panel | grep "Setup token"
  ```

- Configure LLM profiles in **System → LLM** (Anthropic, OpenAI, or a compatible endpoint such as FreeLLMAPI / Ollama).

## Notes

- Task pods and per-task network policies are created by the runner in the `artex` namespace and are not tracked by Helm or Argo CD. To clean them up:
  `kubectl -n artex delete pods,services,networkpolicies -l artex.managed_by=artex-runner`
- `sandbox.clusterCIDRs` and `networkPolicy.apiServerCIDRs` reflect this cluster's Calico pod CIDR (`10.41.0.0/16`), MicroK8s service CIDR (`10.152.183.0/24`), node network (`10.1.1.0/24`), the `kubernetes` Service IP and the API endpoint (`10.1.1.11:16443`).
- Re-seal the secret after rotating Postgres credentials:

  ```bash
  kubectl create secret generic artex-secrets --namespace artex \
    --from-literal=POSTGRES_PASSWORD="$(kubectl -n db get secret pg-cred -o jsonpath='{.data.password}' | base64 -d)" \
    --from-literal=ARTEX_RUNNER_TOKEN="$(openssl rand -hex 32)" \
    --dry-run=client -o yaml |
    kubeseal --format yaml > artex/config/artex-secrets.yml
  ```
