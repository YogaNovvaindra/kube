# 📊 Monitoring & Observability

The observability stack provides full-spectrum metrics, logging, distributed tracing, and uptime monitoring for the entire cluster.

## 🏗️ Architecture Overview

```mermaid
graph TD
    subgraph Data Sources
        NodeExporter["Node Exporter"]
        KSM["KSM"]
        PVE["PVE"]
        MKTXP["MKTXP"]
        SNMP["SNMP"]
        AdGuard["AdGuard"]
    end

    Prometheus["Prometheus"]
    Grafana["Grafana (dashboards)"]
    Loki["Loki (log agg.)"]
    Tempo["Tempo (tracing)"]
    FluentBit["Fluent-bit (logs + events)"]

    NodeExporter & KSM & PVE & MKTXP & SNMP & AdGuard -- scrape --> Prometheus
    Tempo -- remote_write --> Prometheus
    
    Prometheus --> Grafana
    Loki --> Grafana
    Tempo --> Grafana
    
    FluentBit --> Loki
```

## 📂 Structure

| Component | File | Description |
|-----------|------|-------------|
| **Prometheus** | [`prometheus/prometheus-deploy.yml`](prometheus/prometheus-deploy.yml) | Metrics collection & alerting engine |
| **Grafana** | [`grafana/grafana.yml`](grafana/grafana.yml) | Dashboard visualization with image-renderer sidecar |
| **Loki** | [`loki-deploy.yml`](loki-deploy.yml) | Horizontally-scalable log aggregation (TSDB v13 schema) |
| **Tempo** | [`tempo.yml`](tempo.yml) | Distributed tracing backend (OTLP, Jaeger, Zipkin) |
| **OTel Collector** | [`otel-collector.yml`](otel-collector.yml) | OpenTelemetry gateway: OTLP in, routes traces to Tempo, metrics to Prometheus, logs to Loki |
| **Fluent-bit (logs)** | [`fluent-bit.yml`](fluent-bit.yml) | DaemonSet: forwards container and Kubernetes node journal logs to Loki |
| **Fluent-bit (events)** | [`fluent-bit.yml`](fluent-bit.yml) | Deployment: forwards Kubernetes events to Loki |
| **Uptime Kuma** | [`uptime/uptime-kuma.yml`](uptime/uptime-kuma.yml) | Self-hosted uptime & service monitoring (MariaDB backend) |

## 📡 Exporters

Metrics are collected from various sources using dedicated exporters:

| Exporter | File | Port | Description |
|----------|------|------|-------------|
| **Node Exporter** | [`node-exporter.yml`](node-exporter.yml) | `9100` | Hardware & OS metrics (DaemonSet, host network) |
| **Kube State Metrics** | [`kube-state-metrics.yml`](kube-state-metrics.yml) | `8080` | Cluster-level resource state metrics |
| **PVE Exporter** | [`pve-exporter.yml`](pve-exporter.yml) | `9221` | Proxmox VE host/guest metrics |
| **X.509 Certificate Exporter** | [`x509-exporter.yml`](x509-exporter.yml) | `9793` | MicroK8s certificate expiry metrics from `kube-1` |
| **MKTXP** | [`mktxp.yml`](mktxp.yml) | `49090` | MikroTik router metrics (E50UG, SXT5HPnD) |
| **SNMP Exporter** | [`snmp-exporter.yml`](snmp-exporter.yml) | — | Network device metrics via SNMP |
| **AdGuard Exporter** | [`adguard-exporter.yml`](adguard-exporter.yml) | `9618` | AdGuard DNS server metrics |

## ⚙️ Configuration

### OTel Collector — OpenTelemetry Gateway
- **Image**: `otel/opentelemetry-collector-contrib:0.142.0`
- **Service**: `otel-collector.monitoring.svc.cluster.local` — OTLP gRPC (`:4317`), OTLP HTTP (`:4318`), self-metrics (`:8888`), health (`:13133`)
- **Pipelines**:
  - traces → Tempo (`tempo.monitoring:4317`)
  - metrics → Prometheus remote write (`prometheus.monitoring:9090/api/v1/write`)
  - logs → Loki OTLP (`loki.monitoring:3100/otlp`)
- **Processors**: `memory_limiter` (400 MiB limit), `batch`
- **Scraping**: `otel_collector` job in Prometheus scrapes `:8888`
- **Usage**: point apps at `http://otel-collector.monitoring.svc.cluster.local:4318` (HTTP) or `otel-collector.monitoring.svc.cluster.local:4317` (gRPC) instead of Tempo directly
- **External OTLP HTTP (e.g. Proxmox)**: `https://otel.ygnv.my.id` via the `otel-collector` IngressRoute on Traefik `https` (paths `/v1/traces`, `/v1/metrics`, `/v1/logs`, TLS from `ygnv-wildcard-cert`). In Proxmox: Datacenter → Options → OpenTelemetry → Endpoint `otel.ygnv.my.id`, Protocol `HTTPS`, Port `443`

### Tempo — Distributed Tracing
- **Image**: `grafana/tempo:3.0.0`
- **Ingest protocols**: OTLP gRPC (`:4317`), OTLP HTTP (`:4318`), Jaeger Thrift HTTP (`:14268`), Jaeger gRPC (`:14250`), Zipkin (`:9411`)
- **Storage**: Local filesystem at `/mnt/cephfs/docker/monitoring/tempo`
- **Metrics Generator**: Pushes `service-graphs` and `span-metrics` processors to Prometheus via remote_write

### Loki — Log Aggregation
- **Image**: `grafana/loki:3.7.2`
- **Schema**: TSDB v13 (from `2025-05-18`)
- **Retention**: 7 days (168h) with compaction enabled
- **Ingestion limits**: 20MB/s rate, 512KB max line size, 10,000 max streams

### Fluent-bit — Log Forwarding (Dual Setup)
- **`fluent-logs`** (DaemonSet): Ships container logs as `job=kube_logs` and Linux journal logs as `job=kube_node_logs`; both use `cluster=kube_cluster`, while journal logs also use the Kubernetes `node` label
- **`fluent-events`** (Deployment): Consumes Kubernetes API events via `kubernetes_events` input, ships to Loki

### Grafana — Visualization
- **Image**: `grafana/grafana:13.4.0`
- **State**: Postgres is the only persistent store; `/var/lib/grafana` is an `emptyDir`.
- **Sidecar**: `grafana-image-renderer:v5.8.8` on port `8081` for panel screenshots
- **Assistant**: `grafana-assistant-app` plugin (hybrid mode, backed by a Grafana Cloud stack); credentials in the `grafana-assistant-cred` Secret, app config provisioned from [`grafana/grafana-plugins.yml`](grafana/grafana-plugins.yml)
- **Auth**: Authentik OAuth2 SSO (`auth.ygnv.my.id`)
- **Alerts**: 68 provisioned rules in 21 evaluation groups, organized by Infrastructure, Kubernetes, Storage, Network, Applications, and Databases
- **Ingress**: `grafana.ygnv.my.id`

#### Alert organization

| Domain | Evaluation groups |
|--------|-------------------|
| Infrastructure | Linux Health, Linux Capacity, Proxmox Health, Proxmox Capacity, Monitoring Availability |
| Kubernetes | Nodes, Workloads, Capacity, Certificates, Host Certificates |
| Storage | Ceph Health, Ceph Performance, Ceph Capacity |
| Network | MikroTik Health, MikroTik Capacity, Ubiquiti Links |
| Applications | Application Services, Cloudflare Tunnel |
| Databases | Database Health, Database Capacity, Database Performance |

Every rule uses `severity`, `domain`, `component`, `owner`, and `actionable` labels. Notifications are grouped by domain, component, cluster, and severity; a non-empty `severity` matcher forwards every alert to Pamawas while Discord routing remains severity-based.

### Prometheus — Metrics
- **Config**: [`prometheus/prometheus-config.yml`](prometheus/prometheus-config.yml)
- **Remote-write target**: Receives span-metrics and service-graph metrics from Tempo

## 🔗 Service URLs

| Service | URL |
|---------|-----|
| Grafana | `https://grafana.ygnv.my.id` |
| Loki | `https://loki.ygnv.my.id` |
| Uptime Kuma | `https://uptime.ygnv.my.id` |

## 🔧 Troubleshooting

### Grafana Provisioned Alerts Stuck

See [`grafana/readme.md`](grafana/readme.md) for instructions on manually removing orphaned provisioned alerts from the SQLite database.

### Checking Logs Pipeline

```bash
# Check fluent-bit logs DaemonSet
kubectl get daemonset fluent-logs -n monitoring

# Check fluent-bit events Deployment
kubectl get deployment fluent-events -n monitoring

# View Loki ingestion stats
kubectl logs -n monitoring -l app=loki --tail=50
```

### Checking Traces

```bash
# View Tempo status
kubectl logs -n monitoring -l app=tempo --tail=50

# Check Tempo service endpoints
kubectl get svc tempo -n monitoring
```
