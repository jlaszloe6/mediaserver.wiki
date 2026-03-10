# Media Server

A self-hosted media server stack using Docker Compose. Add movies and TV shows to your Trakt watchlist, and they'll automatically download and appear in Plex. Watched content is cleaned up after 30 days.

## Services

| Service | Port | Description |
|---------|------|-------------|
| [Plex](https://plex.tv) | 32400 | Media server and player |
| [Seerr](https://github.com/seerr-team/seerr) | 5055 | Request management UI (browse & request media) |
| [Sonarr](https://sonarr.tv) | 8989 | TV show management and automation |
| [Radarr](https://radarr.video) | 7878 | Movie management and automation |
| [Prowlarr](https://prowlarr.com) | 9696 | Indexer manager (syncs to Sonarr/Radarr) |
| [Transmission](https://transmissionbt.com) | 9091 | BitTorrent download client |
| [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) | 8191 | Cloudflare bypass proxy for indexers |
| [Tautulli](https://tautulli.com) | 8181 | Plex monitoring and watch history tracking |
| [Prunarr](https://github.com/haijeploeg/Prunarr) | - | Automated cleanup of watched media |
| [Caddy](https://caddyserver.com) | 80/443 | Reverse proxy with automatic HTTPS |
| [DuckDNS](https://www.duckdns.org) | - | Dynamic DNS updater |

## Architecture

```
Trakt Watchlist ──► Sonarr/Radarr ──► Prowlarr ──► Indexers
  │    ▲                 │                            │
  │    │                 ▼                            ▼
  │  Seerr UI       Transmission ◄──────── Torrent Search
  │ (requests)           │
  │                      ▼
  │                 Plex Libraries
  │                      │
  │                      ▼
  │                 Tautulli (watch tracking)
  │                      │
  │                      ▼
  │                 Prunarr (cleanup after 30 days)
  │
  ▼ Remove from watchlist or delete from Plex
trakt-sync.sh / plex-cleanup.sh ──► auto-delete from Sonarr/Radarr + Plex
```

## Pages

- [[User Guide]] - **Start here** — how to request and watch media
- [[Requirements]] - Hardware, software, and network requirements
- [[Setup]] - Initial setup guide
- [[Trakt Integration]] - Watchlist automation (admin)
- [[Notifications]] - Email notification setup
- [[Remote Access]] - DuckDNS + Caddy HTTPS reverse proxy
- [[Maintenance]] - Cron jobs and cleanup
