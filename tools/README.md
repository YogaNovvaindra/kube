# 🛠️ Tools & Utilities

A collection of utility tools, development environments, automation platforms, and storage solutions.

## 📂 Structure

### 🤖 AI & LLM (`ai/`)
- **[FreeLLMAPI](ai/freellmapi.yml)**: OpenAI-compatible API and dashboard aggregating free LLM providers

### 🤖 Automation (`automation/`)
- **[Home Assistant](automation/homeassistant.yml)**: Open source home automation that puts local control and privacy first
- **[ESPHome](automation/esphome.yml)**: System that lets you control your ESP boards
- **[Hermes](automation/hermes.yml)**: AI agent service
- **[Firecrawl](automation/firecrawl.yml)**: Web scraping and crawling stack (API, worker, Playwright, RabbitMQ)
- **[Hermes and Firecrawl Compose stack](../docker-compose/hermes-firecrawl/README.md)**: Docker Compose setup for running both services and Firecrawl dependencies outside Kubernetes

### 🔐 Security & Identity (`authentik/`, `security/`)
- **[Authentik](authentik/authentik.yml)**: Identity and Access Management (SSO) acting as the central identity provider
- **[Vaultwarden](security/vaultwarden.yml)**: Self-hosted Bitwarden-compatible password manager

### 🗄️ Storage & File Management (`storage/`)
- **[FileBrowser](storage/filebrowser.yml)**: Web-based file manager
- **[Samba](storage/samba.yml)**: SMB/CIFS file sharing server mapped to CephFS

### 💻 Editors & Document Tools (`editor/`)
- **[Outline](editor/outline.yml)**: Collaborative knowledge base and wiki
- **[Excaliself](editor/excaliself.yml)**: Self-hosted Excalidraw whiteboard with accounts, folders, and search
- **[BentoPDF](editor/bentopdf.yml)**: Self-hosted PDF manipulation tools
- **[Transmute](editor/transmute.yml)**: Self-hosted file converter with Authentik OIDC

### 🌐 Cluster & Networking (`cluster/`, `network/`)
- **[Semaphore](cluster/semaphore.yml)**: UI for running Ansible playbooks
- **[Netbird](cluster/netbird.yml)**: Mesh VPN and P2P networking
- **[Syncthing](cluster/syncthing.yml)**: Continuous file synchronization
- **[Speedtest](network/speedtest.yml)**: Internet connection speed testing

### 🛠️ Developer Utilities (`utilities/`, `git/`)
- **[IT-Tools](utilities/it-tools.yml)**: Collection of handy online tools for developers
- **[Gitea](git/gitea.yml)**: Self-hosted Git service with scheduled GitHub repository mirrors, including kubeseal-ui

### 📦 Archiving (`archiving/`)
- **[Warrior](archiving/warrior.yml)**: Archive Team Warrior for distributed archiving

### 🏠 Dashboard (`homepage/`)
- **[Homepage](homepage/homepage.yml)**: Central dashboard for accessing all homelab services

## FreeLLMAPI setup

FreeLLMAPI requires a persistent `ENCRYPTION_KEY` in production. Create and seal
the key before syncing the application; do not commit an unsealed Kubernetes
Secret:

```bash
kubectl create secret generic freellmapi-cred \
  --namespace tools \
  --from-literal=ENCRYPTION_KEY="$(openssl rand -hex 32)" \
  --dry-run=client -o yaml |
  kubeseal --format yaml > ai/freellmapi-cred.yml
```

Keep the same key with the persistent application data when backing up or
restoring FreeLLMAPI, since provider keys stored by the app are encrypted with
it.

## Transmute SSO

Transmute uses the Authentik OIDC application with issuer
`https://auth.ygnv.my.id/application/o/transmute/` and callback
`https://transmute.ygnv.my.id/api/oidc/callback`. Its client credentials and
stable session signing key are stored in the sealed
[`editor/transmute-cred.yml`](editor/transmute-cred.yml). With automatic user
creation enabled, the first SSO user on a fresh data volume becomes the admin.
