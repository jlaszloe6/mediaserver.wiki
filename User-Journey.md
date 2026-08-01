Step-by-step walkthrough of what happens behind the scenes for every user action.

## Journey 1: Request a Movie via Seerr

**You:** Search for "Inception" in Seerr and click Request.

| Step | What happens | When | Component |
|------|-------------|------|-----------|
| 1 | You sign in to Seerr and click Request on "Inception" | Immediately | Seerr |
| 2 | Seerr sends the request to Radarr | Seconds | Seerr -> Radarr |
| 3 | Radarr adds "Inception" as monitored and searches for releases via Prowlarr | Automatic | Radarr -> Prowlarr |
| 4 | Prowlarr queries indexers (YTS, TPB, LimeTorrents, Knaben, nCore) and returns results | Seconds | Prowlarr -> Indexers |
| 5 | Radarr picks the best release and sends it to Transmission | Automatic | Radarr -> Transmission |
| 6 | Transmission downloads the torrent | Minutes to hours | Transmission |
| 7 | Radarr detects the completed download and imports it into `/data/media/movies/` (or `/data/media/movies-guests/` for guest requests) | Automatic | Radarr |
| 8 | Radarr notifies Jellyfin to scan the library | Automatic | Radarr -> Jellyfin |
| 9 | "Inception" appears in Jellyfin, ready to watch | **Total: ~1-2 hours** | Jellyfin |
| 10 | Seerr shows the request status as "Available" | Automatic | Seerr |
| 11 | If email notifications are configured, the requester gets an email | Automatic | Seerr -> SMTP |

## Journey 2: Request a TV Show via Seerr

**You:** Search for "Severance" in Seerr and click Request.

| Step | What happens | When | Component |
|------|-------------|------|-----------|
| 1 | You sign in to Seerr and click Request | Immediately | Seerr |
| 2 | Seerr sends the request to Sonarr | Seconds | Seerr -> Sonarr |
| 3 | Sonarr adds "Severance" as monitored and searches for all episodes | Automatic | Sonarr -> Prowlarr |
| 4 | Prowlarr queries indexers and returns results | Seconds | Prowlarr -> Indexers |
| 5 | Sonarr picks releases and sends them to Transmission | Automatic | Sonarr -> Transmission |
| 6 | Transmission downloads the torrents | Minutes to hours | Transmission |
| 7 | Sonarr imports completed episodes into `/data/media/tv/` (or `/data/media/tv-guests/` for guest requests) | Automatic | Sonarr |
| 8 | Sonarr notifies Jellyfin to scan the library | Automatic | Sonarr -> Jellyfin |
| 9 | "Severance" appears in Jellyfin | **Total: ~1-2 hours** | Jellyfin |
| 10 | Seerr shows the request status as "Available" | Automatic | Seerr |
| 11 | If email notifications are configured, the requester gets an email | Automatic | Seerr -> SMTP |

## Journey 3: Delete from Jellyfin UI

**You:** Open Jellyfin, find a movie you do not like, and delete it.

| Step | What happens | When | Component |
|------|-------------|------|-----------|
| 1 | You delete the movie from Jellyfin -- files are removed from disk | Immediately | Jellyfin |
| 2 | `jellyfin-cleanup.sh` runs (every 30 min cron) -- triggers `RescanMovie` in Radarr | Next 30-min cycle | jellyfin-cleanup.sh |
| 3 | Radarr rescans disk and updates `hasFile` to `false` | ~5 seconds | Radarr |
| 4 | Script compares current state with saved snapshot -- detects the movie lost its file | Automatic | jellyfin-cleanup.sh |
| 5 | Script deletes the movie from Radarr with **import exclusion** | Automatic | jellyfin-cleanup.sh -> Radarr API |
| 6 | Import exclusion prevents the movie from being re-downloaded | Permanent | Radarr |
| 7 | Movie is fully cleaned up | **Total: ~30 minutes** | Done |

> **Note:** To re-download a deleted movie later, remove the exclusion in Radarr (Settings -> Import Lists -> Exclusions) and request it again in Seerr.

## Journey 4: Automatic Cleanup of Watched Content

**Nobody does anything** -- this happens automatically.

| Step | What happens | When | Component |
|------|-------------|------|-----------|
| 1 | You watch "Inception" on Jellyfin | Anytime | Jellyfin |
| 2 | Jellyfin records the watch event in its database | Real-time | Jellyfin |
| 3 | 30 days pass | -- | -- |
| 4 | `jellyfin-watched-cleanup.sh` runs (`0 3 * * *`) -- queries Jellyfin watched API for movies watched 30+ days ago | 3:00 AM daily | jellyfin-watched-cleanup.sh |
| 5 | Script finds "Inception" and deletes it from Radarr with files | Automatic | jellyfin-watched-cleanup.sh -> Radarr |
| 6 | Jellyfin detects the missing file on next scan | Automatic | Jellyfin |
| 7 | "Inception" is gone | **Total: 30 days + minutes** | Done |

## Journey 5: New Episode Airs

**You:** Requested "Severance" last month. Season 2 Episode 5 airs today.

| Step | What happens | When | Component |
|------|-------------|------|-----------|
| 1 | Sonarr already monitors "Severance" -- it knows the air date | Pre-scheduled | Sonarr |
| 2 | Episode airs and torrents become available | Hours after airing | Indexers |
| 3 | Sonarr's RSS sync finds the new episode via Prowlarr | Within 15-30 min of availability | Sonarr -> Prowlarr |
| 4 | Sonarr sends it to Transmission | Automatic | Sonarr -> Transmission |
| 5 | Download completes and Sonarr imports the episode | Minutes to hours | Sonarr |
| 6 | Sonarr notifies Jellyfin to scan the library | Automatic | Sonarr -> Jellyfin |
| 7 | New episode ready to watch | **Total: hours after airing** | Jellyfin |

## Journey 6: Automated Error Handling

**Nobody does anything** -- `queue-cleanup.sh` runs every 30 minutes inside the `cron` container and handles problems automatically.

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
| 4 | If exactly one valid file candidate exists -> **auto-imports** it | queue-cleanup.sh |
| 5 | If no valid candidates -> sends email alert for manual intervention | queue-cleanup.sh |

### Unparseable release (BR-DISK)

| Step | What happens | Component |
|------|-------------|-----------|
| 1 | A Blu-ray disc rip downloads (raw `.m2ts` files, no single video file) | Transmission |
| 2 | Sonarr/Radarr cannot parse any file in the release | Sonarr/Radarr |
| 3 | `queue-cleanup.sh` detects all files are unparseable | queue-cleanup.sh |
| 4 | Removes from queue, **blocklists** the release, triggers a new search | queue-cleanup.sh |
| 5 | Sonarr/Radarr grabs a proper encode (MKV/MP4) instead | Sonarr/Radarr |
| 6 | Email alert sent with details | queue-cleanup.sh |

## Summary of Timelines

| Action | Time to complete | Automated by |
|--------|-----------------|--------------|
| Request in Seerr -> appears in Jellyfin | ~1-2 hours | Seerr + Sonarr/Radarr |
| Delete from Jellyfin -> fully cleaned up | ~30 minutes | jellyfin-cleanup.sh |
| Watched 30 days ago -> auto-removed | 30 days | jellyfin-watched-cleanup.sh |
| New episode airs -> ready in Jellyfin | Hours after airing | Sonarr RSS sync |
| Suspicious/broken download -> fixed | ~30 minutes | queue-cleanup.sh |
