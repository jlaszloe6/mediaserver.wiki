## Hardware

|  | Minimum | Recommended |
|--|---------|-------------|
| **CPU** | 2 cores | 4+ cores |
| **RAM** | 4 GB | 8 GB |
| **OS Disk** | 20 GB free | 40 GB free |
| **Media Storage** | Separate drive or NAS | NAS with redundancy |

### CPU Notes
- The stack idles at ~3% CPU usage across all services
- Plex **direct play** (no transcoding) needs very little CPU
- Plex **transcoding** is CPU-intensive — each 1080p transcode uses roughly one full core
- With 2 cores, expect only one transcode stream at a time
- 4+ cores allows multiple simultaneous transcodes or a single 4K transcode

> [!IMPORTANT]
> **4K transcoding is not supported** without Plex Pass (hardware transcoding) and a modern CPU. The quality profile is set to prefer 1080p and only fall back to 4K when no 1080p release is available. If a 4K file does get grabbed, ensure the Plex client is set to **Original** quality to force direct play — software transcoding 4K will cause constant buffering on most hardware.

### RAM Breakdown

Typical idle memory usage by service:

| Service | RAM |
|---------|-----|
| Seerr | ~220 MB |
| Prowlarr | ~180 MB |
| Sonarr | ~170 MB |
| Sonarr-Guest | ~170 MB |
| Radarr | ~170 MB |
| Radarr-Guest | ~170 MB |
| FlareSolverr | ~110 MB |
| Plex | ~100 MB (idle, grows with library size) |
| Tautulli | ~75 MB |
| Caddy | ~15 MB |
| Transmission | ~25 MB |
| DuckDNS | ~13 MB |
| Prunarr | ~5 MB |
| Prunarr-Guest | ~5 MB |
| Cron | ~5 MB |
| Uptime Kuma | ~60 MB |
| Status Page | ~30 MB |
| wg-easy | ~30 MB |
| dnsmasq | ~5 MB |
| **Total** | **~1.5 GB** |

With 4 GB RAM, the OS and services will fit but leave little headroom for Plex transcoding or large libraries. 8 GB gives comfortable margin.

### Disk

- **Docker images**: ~4 GB
- **Service configs/databases**: ~1-2 GB (grows over time)
- **Media storage**: depends entirely on library size — a separate drive or NAS mount is strongly recommended to keep the OS disk free

## Software

- Linux (tested on Ubuntu/Debian)
- Docker Engine 24+ and Docker Compose v2
- A mount point for media storage (local drive, NAS, etc.)

## Network

### Bandwidth
- **LAN streaming**: 20+ Mbps for 1080p direct play, 40+ Mbps for 4K
- **Remote streaming**: 5 Mbps upload per 1080p stream, 20 Mbps for 4K
- Downloading speed depends on your ISP and torrent availability

### Ports

| Port | Protocol | Purpose | Exposure |
|------|----------|---------|----------|
| 32400 | TCP | Plex | LAN (WAN not needed if using [[VPN]]) |
| 80 | TCP | Caddy HTTP→HTTPS redirect | WAN (remote access only) |
| 443 | TCP | Caddy HTTPS | WAN (remote access only) |
| 51413 | TCP/UDP | Transmission peer port | WAN (improves torrent speeds) |
| 8989 | TCP | Sonarr | Localhost only (`127.0.0.1`) |
| 7878 | TCP | Radarr | Localhost only (`127.0.0.1`) |
| 9696 | TCP | Prowlarr | Localhost only (`127.0.0.1`) |
| 9091 | TCP | Transmission | Localhost only (`127.0.0.1`) |
| 8191 | TCP | FlareSolverr | Localhost only (`127.0.0.1`) |
| 8181 | TCP | Tautulli | LAN (host network) |
| 5055 | TCP | Seerr | LAN (or via Caddy for remote) |
| 8080 | TCP | Status Page | LAN (or via Caddy for remote) |
| 51820 | UDP | WireGuard VPN | WAN (remote access) |
| 51821 | TCP | wg-easy Web UI | Localhost only (`127.0.0.1`) |
| 8990 | TCP | Sonarr-Guest | Localhost only (`127.0.0.1`) |
| 7879 | TCP | Radarr-Guest | Localhost only (`127.0.0.1`) |

### Router
- Port forwarding for WAN-exposed ports to the server's LAN IP
- Static IP or DHCP reservation recommended for the server

## Accounts (Free)

- [Plex](https://plex.tv) — media server account
- [Trakt.tv](https://trakt.tv) — watchlist sync (optional)
- [DuckDNS](https://www.duckdns.org) — dynamic DNS for remote access (optional)
- [Brevo](https://www.brevo.com) — SMTP relay for email notifications (optional)
