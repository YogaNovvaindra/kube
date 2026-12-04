# 🎬 Media Stack

The media stack provides automated media management, downloading, streaming, and content discovery across multiple media servers.

## 📂 Structure

| Component | File | Description |
|-----------|------|-------------|
| **Plex** | [`player.yml`](player.yml) | Premium media server with hardware transcoding (Intel GPU via `/dev/dri`) |
| **Jellyfin** | [`player.yml`](player.yml) | Open-source media server, GPU-accelerated transcoding |
| **Radarr** | [`radarr.yml`](radarr.yml) | Automated movie collection manager |
| **Sonarr** | [`sonarr.yml`](sonarr.yml) | Automated TV show collection manager |
| **Bazarr** | [`bazarr.yml`](bazarr.yml) | Subtitle downloader for movies & shows |
| **Prowlarr** | [`prowlarr.yml`](prowlarr.yml) | Indexer aggregator for Radarr/Sonarr |
| **Transmission** | [`download.yml`](download.yml) | Torrent client with Flood UI (Keel auto-updated) |
| **qBittorrent** | [`qbittorrent.yml`](qbittorrent.yml) | Feature-rich torrent client |
| **Seerr** | [`seerr.yml`](seerr.yml) | Media request & discovery portal |
| **Tautulli** | [`tautulli.yml`](tautulli.yml) | Plex usage monitoring and analytics |
| **Maintainerr** | [`maintainerr.yml`](maintainerr.yml) | Rule-based media library cleanup & management |
| **Crosswatch** | [`crosswatch.yml`](crosswatch.yml) | Cross-platform media watch progress synchronization |
| **Tofa** | [`tofa.yml`](tofa.yml) | Personal streaming server for movies, TV, and music |
| **FlareSolverr** | [`flaresolverr.yml`](flaresolverr.yml) | Proxy server to bypass Cloudflare protection for indexers |
| **slskd** | [`slskd.yml`](slskd.yml) | Soulseek daemon & HTTP API for music downloads |
| **DroppedNeedle** | [`droppedneedle.yml`](droppedneedle.yml) | Music request & discovery engine using slskd |

## 🔄 Automation Workflow

```mermaid
graph TD
    Seerr["Seerr (request)"] --> Arr["Radarr / Sonarr (grab)"]
    Arr --> Prowlarr["Prowlarr (find)"]
    Prowlarr --> FlareSolverr["FlareSolverr (bypass)"]
    Arr --> Download["Transmission / qBittorrent (download)"]
    Download --> Import["Radarr / Sonarr (import)"]
    DN["DroppedNeedle (request & import)"] --> SLSKD["slskd (download)"]
    SLSKD --> DN
    Import --> Serve["Plex & Jellyfin (serve)"]
    DN --> Serve
    Serve -.-> Tautulli["Tautulli (monitor)"]
    Serve -.-> Maintainerr["Maintainerr (cleanup)"]
    Serve -.-> Crosswatch["Crosswatch (sync progress)"]
```

## 🗄️ Storage

All PersistentVolumes and PersistentVolumeClaims are defined in [`storage.yml`](storage.yml). Storage is backed by **CephFS** at `/mnt/cephfs/docker/media/`.

Media files are served from:
- **Movies**: `/mnt/cephfs/data/Videos/Movies`
- **TV Shows**: `/mnt/cephfs/data/Videos/TV`
- **Music**: `/mnt/cephfs/data/Music`
- **Downloads**: `/mnt/cephfs/data/downloads`

## 🌐 Service URLs

| Service | URL |
|---------|-----|
| Plex | `https://plex.ygnv.my.id` |
| Jellyfin | `https://jellyfin.ygnv.my.id` |
| Transmission | `https://transmission.ygnv.my.id` |
| Seerr | `https://seerr.ygnv.my.id` |
| Tautulli | `https://tautulli.ygnv.my.id` |
| Maintainerr | `https://maintainerr.ygnv.my.id` |
| Tofa | `https://tofa.ygnv.my.id` |
| Crosswatch | `https://crosswatch.ygnv.my.id` |
| Radarr | `https://radarr.ygnv.my.id` |
| slskd | `https://slskd.ygnv.my.id` |
| DroppedNeedle | `https://droppedneedle.ygnv.my.id` |

> **Note**: Plex and Jellyfin are pinned to `kube-2` (GPU-equipped node) via `nodeSelector: kubernetes.io/hostname: kube-2`.

To claim Tofa for the first time, open `http://10.1.1.53:33333` from a device on the local network; the public ingress hostname is not accepted for an initial claim. Tofa's media paths are `/media/Movies`, `/media/TV`, and `/media/Music`.

Tofa uses the `postgres` user and a dedicated `tofa` database on the PostgreSQL service in the `db` namespace. Its database is included in the existing PostgreSQL backup job. This gives Tofa PostgreSQL superuser privileges.
