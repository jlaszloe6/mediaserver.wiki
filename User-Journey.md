Step-by-step walkthrough of what happens behind the scenes for every user action.

## Journey 1: Add a Movie via Trakt

**You:** Add "Inception" to your Trakt watchlist.

| Step | What happens | When | Component |
|------|-------------|------|-----------|
| 1 | You bookmark the movie on trakt.tv or the Trakt app | Immediately | Trakt |
| 2 | `trakt-sync.sh` runs (hourly, inside `cron` container) — deletes and recreates import lists to bust the 12-hour cache | Next full hour | trakt-sync.sh (Phase 1) |
| 3 | `ImportListSync` triggers in Radarr — fetches your fresh Trakt watchlist | Seconds after Phase 1 | Radarr |
| 4 | Radarr adds "Inception" as monitored and searches for releases via Prowlarr | Automatic | Radarr → Prowlarr |
| 5 | Prowlarr queries indexers (1337x, YTS, TPB, etc.) and returns results | Seconds | Prowlarr → Indexers |
| 6 | Radarr picks the best release and sends it to Transmission | Automatic | Radarr → Transmission |
| 7 | Transmission downloads the torrent | Minutes to hours | Transmission |
| 8 | Radarr detects the completed download and imports it into `/data/media/movies/` | Automatic | Radarr |
| 9 | Plex scans libraries (every 15 min) and picks up the new file | Up to 15 min | Plex |
| 10 | "Inception" appears in Plex, ready to watch | **Total: ~1–2 hours** | Plex |

## Journey 2: Request a TV Show via Seerr

**You:** Search for "Severance" in Seerr and click Request.

| Step | What happens | When | Component |
|------|-------------|------|-----------|
| 1 | You sign in to Seerr with your Plex account and click Request | Immediately | Seerr |
| 2 | Seerr sends the request to Sonarr | Seconds | Seerr → Sonarr |
| 3 | Sonarr adds "Severance" as monitored and searches for all episodes | Automatic | Sonarr → Prowlarr |
| 4 | Prowlarr queries indexers and returns results | Seconds | Prowlarr → Indexers |
| 5 | Sonarr picks releases and sends them to Transmission | Automatic | Sonarr → Transmission |
| 6 | Transmission downloads the torrents | Minutes to hours | Transmission |
| 7 | Sonarr imports completed episodes into `/data/media/tv/` | Automatic | Sonarr |
| 8 | Plex scans libraries and picks up the new files | Up to 15 min | Plex |
| 9 | "Severance" appears in Plex | **Total: ~1–2 hours** | Plex |
| 10 | `trakt-sync.sh` reverse-syncs (Phase 3) — adds "Severance" to every configured user's Trakt watchlist | Next hourly cron | trakt-sync.sh (Phase 3) |
| 11 | Seerr shows the request status as "Available" | Automatic | Seerr |
| 12 | If email notifications are configured, the requester gets an email | Automatic | Seerr → SMTP |

## Journey 3: Remove via Trakt Watchlist

**You:** Remove "Inception" from your Trakt watchlist because you've watched it and don't want it anymore.

| Step | What happens | When | Component |
|------|-------------|------|-----------|
| 1 | You remove the movie from your Trakt watchlist | Immediately | Trakt |
| 2 | `trakt-sync.sh` Phase 1 runs — syncs fresh watchlist | Next hourly cron | trakt-sync.sh |
| 3 | `ImportListSync` runs — Radarr sees the movie is no longer on the watchlist | Seconds after sync | Radarr |
| 4 | Radarr sets "Inception" to **unmonitored** (`keepAndUnmonitor` sync level) | Automatic | Radarr |
| 5 | `trakt-sync.sh` Phase 2 runs (same cron or next run) — finds unmonitored items | Same or next hour | trakt-sync.sh (Phase 2) |
| 6 | Script deletes "Inception" from Radarr including files on disk | Automatic | trakt-sync.sh → Radarr API |
| 7 | Plex scans libraries and drops the missing file | Up to 15 min | Plex |
| 8 | "Inception" is gone from Plex | **Total: ~1–2 hours** | Plex |

> **Note:** No import exclusion is added — if you re-add the movie to your Trakt watchlist later, it will download again.

## Journey 4: Delete from Plex UI

**You:** Open Plex, find a movie you don't like, click the three dots menu (⋮) → Delete.

| Step | What happens | When | Component |
|------|-------------|------|-----------|
| 1 | You delete the movie from Plex — files are removed from disk | Immediately | Plex |
| 2 | `plex-cleanup.sh` runs (every 30 min cron) — triggers `RescanMovie` in Radarr | Next 30-min cycle | plex-cleanup.sh |
| 3 | Radarr rescans disk and updates `hasFile` to `false` | ~5 seconds | Radarr |
| 4 | Script compares current state with saved snapshot — detects the movie lost its file | Automatic | plex-cleanup.sh |
| 5 | Script deletes the movie from Radarr with **import exclusion** | Automatic | plex-cleanup.sh → Radarr API |
| 6 | Import exclusion prevents Trakt from re-downloading the movie | Permanent | Radarr |
| 7 | Movie is fully cleaned up | **Total: ~30 minutes** | Done |

> **Note:** The movie stays on your Trakt watchlist but is excluded from re-import. To re-download it later, remove the exclusion in Radarr (Settings → Import Lists → Exclusions) and re-add to your watchlist.

## Journey 5: Automatic Cleanup of Watched Content

**Nobody does anything** — this happens automatically.

| Step | What happens | When | Component |
|------|-------------|------|-----------|
| 1 | You watch "Inception" on Plex | Anytime | Plex |
| 2 | Tautulli records the watch event in its history | Real-time | Tautulli |
| 3 | 30 days pass | — | — |
| 4 | Prunarr cron runs (`0 3 * * *`) — queries Tautulli for movies watched 30+ days ago | 3:00 AM daily | Prunarr → Tautulli |
| 5 | Prunarr finds "Inception" and deletes it from Radarr with files | Automatic | Prunarr → Radarr |
| 6 | Plex scans and drops the missing file | Up to 15 min | Plex |
| 7 | "Inception" is gone | **Total: 30 days + ~15 min** | Done |

## Journey 6: New Episode Airs

**You:** Added "Severance" to your Trakt watchlist last month. Season 2 Episode 5 airs today.

| Step | What happens | When | Component |
|------|-------------|------|-----------|
| 1 | Sonarr already monitors "Severance" — it knows the air date | Pre-scheduled | Sonarr |
| 2 | Episode airs and torrents become available | Hours after airing | Indexers |
| 3 | Sonarr's RSS sync finds the new episode via Prowlarr | Within 15-30 min of availability | Sonarr → Prowlarr |
| 4 | Sonarr sends it to Transmission | Automatic | Sonarr → Transmission |
| 5 | Download completes and Sonarr imports the episode | Minutes to hours | Sonarr |
| 6 | Plex scans and picks up the new file | Up to 15 min | Plex |
| 7 | New episode ready to watch | **Total: hours after airing** | Plex |

## Journey 7: Automated Error Handling

**Nobody does anything** — `queue-cleanup.sh` runs every 30 minutes inside the `cron` container and handles problems automatically.

### Suspicious file detected (.exe, .msi, etc.)

| Step | What happens | Component |
|------|-------------|-----------|
| 1 | A torrent with a suspicious extension (e.g. `.exe`) finishes downloading | Transmission |
| 2 | Sonarr/Radarr blocks the import with a warning | Sonarr/Radarr |
| 3 | `queue-cleanup.sh` detects the suspicious file | queue-cleanup.sh |
| 4 | Removes from queue, deletes files, and **blocklists** the release | queue-cleanup.sh |
| 5 | Sonarr/Radarr automatically searches for a clean release | Sonarr/Radarr |
| 6 | Email alert sent with details | queue-cleanup.sh |

### Import blocked (name mismatch)

| Step | What happens | Component |
|------|-------------|-----------|
| 1 | A torrent has a misspelled name (e.g. "Yamen" instead of "Yemen") | Indexer |
| 2 | Sonarr/Radarr blocks auto-import, wants manual confirmation | Sonarr/Radarr |
| 3 | `queue-cleanup.sh` finds the blocked item and checks for matching files | queue-cleanup.sh |
| 4 | If exactly one valid file candidate exists → **auto-imports** it | queue-cleanup.sh |
| 5 | If no valid candidates → sends email alert for manual intervention | queue-cleanup.sh |

### Unparseable release (BR-DISK)

| Step | What happens | Component |
|------|-------------|-----------|
| 1 | A Blu-ray disc rip downloads (raw `.m2ts` files, no single video file) | Transmission |
| 2 | Sonarr/Radarr can't parse any file in the release | Sonarr/Radarr |
| 3 | `queue-cleanup.sh` detects all files are unparseable | queue-cleanup.sh |
| 4 | Removes from queue, **blocklists** the release, triggers a new search | queue-cleanup.sh |
| 5 | Sonarr/Radarr grabs a proper encode (MKV/MP4) instead | Sonarr/Radarr |
| 6 | Email alert sent with details | queue-cleanup.sh |

## Summary of Timelines

| Action | Time to complete | Automated by |
|--------|-----------------|--------------|
| Add to Trakt → appears in Plex | ~1–2 hours | trakt-sync.sh + Sonarr/Radarr |
| Request in Seerr → appears in Plex | ~1–2 hours | Seerr + Sonarr/Radarr |
| Remove from Trakt → gone from Plex | ~1–2 hours | trakt-sync.sh Phase 1+2 |
| Delete from Plex → fully cleaned up | ~30 minutes | plex-cleanup.sh |
| Watched 30 days ago → auto-removed | 30 days | Prunarr |
| New episode airs → ready in Plex | Hours after airing | Sonarr RSS sync |
| Seerr request → appears in Trakt | ~1 hour | trakt-sync.sh Phase 3 |
| Suspicious/broken download → fixed | ~30 minutes | queue-cleanup.sh |
