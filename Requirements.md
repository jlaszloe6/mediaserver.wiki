## Hardware

|  | Minimum | Recommended |
|--|---------|-------------|
| **CPU** | 2 cores | 4+ cores (i5-6500T or better) |
| **RAM** | 4 GB | 8 GB |
| **OS Disk** | 20 GB free | 40 GB free |
| **Media Storage** | Separate drive or NAS | NAS with redundancy |

### CPU Notes
- The stack idles at ~3% CPU usage across all 15 services
- Jellyfin **direct play** (no transcoding) needs very little CPU
- Jellyfin supports **native hardware transcoding** without a paid pass (unlike Plex)
- Each 1080p software transcode uses roughly one full core
- 4+ cores allows multiple simultaneous transcodes

> [!IMPORTANT]
> **4K transcoding** is CPU-intensive even with hardware acceleration. The quality profile is set to prefer 1080p and only fall back to 4K when no 1080p release is available. If a 4K file does get grabbed, ensure the Jellyfin client is set to **Maximum** quality to force direct play.

### RAM Breakdown

Typical idle memory usage (15 containers):

| Service | RAM |
|---------|-----|
| Seerr | ~220 MB |
| Bazarr | ~225 MB |
| Lidarr | ~175 MB |
| Prowlarr | ~180 MB |
| Sonarr | ~170 MB |
| Radarr | ~170 MB |
| Jellyfin | ~120 MB (idle, grows with library size) |
| Audiobookshelf | ~70 MB |
| Navidrome | ~35 MB |
| Transmission | ~25 MB |
| Status Page | ~30 MB |
| Caddy | ~15 MB |
| DuckDNS | ~13 MB |
| Cron | ~5 MB |
| Ebook Pipeline | ~5 MB (idle; spikes during Calibre conversions) |
| **Total** | **~1.4 GB idle** |

Under load (transcoding, large library, active downloads), expect 1.5-2.7 GB total. With 4 GB RAM, the OS and services will fit but leave little headroom. 8 GB gives comfortable margin.

### Disk

- **Docker images**: ~3 GB
- **Service configs/databases**: ~1-2 GB (grows over time)
- **Media storage**: depends entirely on library size -- a separate drive or NAS mount is strongly recommended

## Software

- Ubuntu 24.04 (tested; other Debian-based distros should work)
- Docker Engine 24+ and Docker Compose v2
- A mount point for media storage (local drive, NFS NAS, etc.)

## Network

### Bandwidth
- **LAN streaming**: 20+ Mbps for 1080p direct play, 40+ Mbps for 4K
- **Remote streaming**: 5 Mbps upload per 1080p stream, 20 Mbps for 4K
- Downloading speed depends on your ISP and torrent availability

### Ports

| Port | Protocol | Purpose | Exposure |
|------|----------|---------|----------|
| 443 | TCP | Caddy HTTPS (Jellyfin, Seerr, Status Page, Navidrome, Audiobookshelf) | WAN |
| 8096 | TCP | Jellyfin direct access | LAN only |
| 8686 | TCP | Lidarr admin UI (no auth by default) | LAN only |
| 4533 | TCP | Navidrome direct access | LAN only (also proxied via Caddy for WAN) |
| 13378 | TCP | Audiobookshelf direct access | LAN only (also proxied via Caddy for WAN) |
| 5055 | TCP | Seerr direct access | LAN only (also proxied via Caddy for WAN) |
| 51413 | TCP | Transmission peer port | WAN (improves torrent speeds) |
| 51413 | UDP | Transmission peer port (uTP/DHT) | WAN (improves torrent speeds) |

Only 443 and 51413 need forwarding on your router for WAN access -- the rest are LAN-only by design (bound to `$SERVER_IP`, not `0.0.0.0`).

Admin UIs (Sonarr, Radarr, Prowlarr, Transmission's own web UI) are only accessible within the Docker bridge network. Use SSH tunneling to access them from the host.

### Router
- Port forwarding for WAN-exposed ports to the server's LAN IP
- Static IP or DHCP reservation recommended for the server

## Accounts (Free)

| Service | Sign up | Required? |
|---------|---------|-----------|
| [DuckDNS](https://www.duckdns.org) | Dynamic DNS for remote access | Yes (for remote access) |
| [MaxMind](https://www.maxmind.com/en/geolite2/signup) | GeoLite2 GeoIP database for Caddy | Yes (for GeoIP filtering) |
| [Brevo](https://www.brevo.com) | SMTP relay for email notifications | Optional |
