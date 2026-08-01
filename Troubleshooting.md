Organized by symptom. For each issue: what you see, likely cause, where to look, and how to fix it.

## Nothing Downloads

**Symptom:** Content requested in Seerr but nothing appears in Transmission.

| Check | Command | What to look for |
|-------|---------|-----------------|
| Sonarr/Radarr running | `docker exec sonarr curl -sf http://localhost:8989/ping` | Should return 200 |
| Prowlarr running | `docker exec prowlarr curl -sf http://localhost:9696/ping` | Should return 200 |
| Seerr connected | Seerr UI -> Settings -> Services | Sonarr and Radarr should be connected |
| Indexer search works | Prowlarr UI -> Search | Try manual search |

**Common causes:**
- API key rotated -> update `.env` and `docker compose up -d --force-recreate`
- Prowlarr indexers disabled -> check *why* before just re-enabling in the Prowlarr UI (Indexers page, or `/api/v1/indexerstatus` for the failure reason) -- a transient network blip is safe to re-enable, but a persistent `CloudFlareProtectionException` means the site now needs FlareSolverr (not run in this stack) and will just auto-disable again in ~24h if re-enabled as-is. EZTV and 1337x are disabled for exactly this reason as of 2026-08-01. The `pipeline-monitor.sh` script emails you when a *new* disablement occurs (it dedupes repeats of the same issue).
- Prowlarr DNS failures -> Prowlarr has explicit DNS servers (1.1.1.1, 8.8.8.8) configured to avoid Docker's intermittent internal DNS relay issues
- Title mismatch -> non-English shows may have different names on trackers vs TVDB. Add alternate titles in Sonarr/Radarr series settings.
- Seerr lost connection to Sonarr/Radarr -> re-configure in Seerr settings

## Media Not Appearing in Jellyfin

**Symptom:** Sonarr/Radarr shows file downloaded, but Jellyfin library is empty or missing the item.

| Check | Command | What to look for |
|-------|---------|-----------------|
| Jellyfin running | `docker exec jellyfin curl -sf http://localhost:8096/health` | Should return healthy |
| File exists on disk | `docker exec sonarr ls /data/media/tv/` or `/data/media/movies/` | File should be present |
| NFS mounted | `mount \| grep nfs` | Media root should be mounted |
| Jellyfin notification | Sonarr/Radarr -> Settings -> Connect | Jellyfin connection should be configured |

**Common causes:**
- NFS unmounted -> remount and verify Docker sees it: `docker exec jellyfin ls /tv`. The `pipeline-monitor.sh` script alerts on NFS issues.
- Jellyfin scan has not run yet -> scans now run every minute via `jellyfin-scan.sh`, and Sonarr/Radarr trigger scans on import. If still missing, trigger manual scan in Jellyfin dashboard.
- File permissions -> check PUID/PGID match the mediaserver user

## Status Page Issues

### Cannot log in

| Check | What to look for |
|-------|-----------------|
| Email in allowlist | `STATUSPAGE_ALLOWED_EMAILS` in `.env` must include the email |
| SMTP working | `docker logs statuspage` -- look for "Failed to send email" |
| Rate limited | 3 attempts per 10 minutes -- wait and retry |
| Token expired | Magic links are valid for 15 minutes only |

### Dashboard shows errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| Services show red | Service is down or slow (3s timeout) | Check individual service logs |
| Library counts wrong | Sonarr/Radarr API timeout | Refresh page -- uses parallel fetch with 3s timeout |
| "0 movies, 0 series" | API keys invalid | Verify `SONARR_API_KEY`, `RADARR_API_KEY` in `.env` |

## Remote Access Issues

**Symptom:** Cannot reach services remotely (from outside LAN).

| Check | What to look for |
|-------|-----------------|
| Port 443 forwarded | Router config should forward 443/TCP to server LAN IP |
| GeoIP blocking | If outside Hungary, Caddy returns 403 by design |
| DuckDNS IP correct | `nslookup $CADDY_DOMAIN_JELLYFIN` should return your public IP |

## Jellyfin Issues

### Buffering during playback

| Cause | Fix |
|-------|-----|
| 4K transcoding on i5-6500T | Set client quality to **Maximum** for direct play |
| Slow network | Check if transcoding is happening (Jellyfin dashboard -> Active Streams) |
| NFS throughput | Verify NFS mount speed with `dd` test |

### Library not updating

| Check | Fix |
|-------|-----|
| NFS mount | Verify mount is active: `mount \| grep nfs` |
| Sonarr/Radarr notification | Check Settings -> Connect in Sonarr/Radarr for Jellyfin connection |
| Manual scan | Jellyfin Administration -> Scheduled Tasks -> Scan Media Library -> Run |

## Useful Commands

```bash
# Check all container status
docker ps --format 'table {{.Names}}\t{{.Status}}'

# View recent cron activity
docker logs cron --tail 100 --since 1h

# Check disk usage
du -sh $MEDIA_ROOT/media/*

# Restart a stuck service
docker compose restart sonarr

# Check Jellyfin health
docker exec jellyfin curl -sf http://localhost:8096/health

# SSH tunnel to access admin UIs
ssh -L 8989:localhost:8989 -L 7878:localhost:7878 user@server
# Note: admin UIs are on the bridge network, SSH tunnel alone won't work.
# Use: docker exec sonarr curl http://localhost:8989/...
# Or access via Sonarr/Radarr API directly.
```

## Related pages
- [Setup](Setup) -- initial installation and configuration
- [Maintenance](Maintenance) -- cron jobs and cleanup details
- [Remote Access](Remote-Access) -- Caddy and DuckDNS
