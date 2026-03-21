Organized by symptom. For each issue: what you see, likely cause, where to look, and how to fix it.

## Nothing Downloads

**Symptom:** Content added to Trakt watchlist or Seerr but nothing appears in Transmission.

| Check | Command | What to look for |
|-------|---------|-----------------|
| Sonarr/Radarr running | `curl -f http://localhost:8989/ping` | Should return 200 |
| Prowlarr running | `curl -f http://localhost:9696/ping` | Should return 200 |
| Import lists exist | Sonarr/Radarr UI → Settings → Import Lists | Trakt lists should be present |
| Trakt sync ran | `docker logs cron --tail 50` | Look for recent trakt-sync.sh output |
| Indexer search works | Prowlarr UI → Search | Try manual search |
| FlareSolverr running | `curl -f http://localhost:8191` | Needed for 1337x (Cloudflare-blocked) |

**Common causes:**
- Trakt import list got corrupted during sync → trakt-sync.sh auto-restores from backup on next run
- API key rotated → update `.env` and `docker compose up -d --force-recreate`
- Prowlarr indexers disabled → re-enable in Prowlarr UI
- FlareSolverr down → `docker compose restart flaresolverr`

## Media Not Appearing in Plex

**Symptom:** Sonarr/Radarr shows file downloaded, but Plex library is empty or missing the item.

| Check | Command | What to look for |
|-------|---------|-----------------|
| Plex running | `curl -f http://localhost:32400/identity` | Should return XML with machineIdentifier |
| File exists on disk | `ls /path/to/media/tv/` or `/movies/` | File should be present |
| NFS mounted | `mount \| grep nfs` | Media root should be mounted |
| Scan schedule | Plex Settings → Library → Scan interval | Should be 900 seconds (15 min) |

**Common causes:**
- NFS unmounted → remount and verify Docker sees it: `docker exec plex ls /tv`
- Plex scan hasn't run yet → wait 15 minutes or trigger manual scan in Plex UI
- File permissions → check PUID/PGID match (should be 1000:1000)

## Guest Issues

### Guest can't see media

| Check | What to look for |
|-------|-----------------|
| Plex sharing status | Status Page → Guests → Plex column shows "Shared" |
| Correct libraries | Guest should see "Guest TV" and "Guest Movies" only |
| VPN connected | Guest must have VPN active for remote access |

**Fix:** If Plex column shows "Mark Shared" button, click it after manually sharing in Plex Settings → Users & Sharing. Auto-sharing uses plex.tv section IDs — if libraries were recreated, IDs may have changed.

### Guest quota not enforcing

| Check | Command | What to look for |
|-------|---------|-----------------|
| Quota script running | `docker logs cron \| grep guest-quota` | Should run every 15 min |
| Torrent categories | Transmission UI | Guest torrents should have `guest-sonarr` or `guest-radarr` in download path |
| Current usage | `docker exec cron du -sh /mnt/mediaserver/media/guest-tv /mnt/mediaserver/media/guest-movies` | Compare against `GUEST_QUOTA_GB` |

### Guest onboarding stuck

| Step | Symptom | Fix |
|------|---------|-----|
| Form submitted | No admin email received | Check SMTP config in `.env`, check `docker logs statuspage` |
| Pending approval | Guest sees "Waiting for approval" | Admin approves at Status Page → Guests |
| Trakt auth | Code entered but stuck on "Waiting" | Token may have expired (10 min) — refresh page to restart |
| VPN not created | "VPN profile could not be generated" | Check `docker logs wg-easy`, verify `WG_PASSWORD` in `.env` |
| Token expired | 404 on onboarding URL | Admin can re-approve to reset the 7-day token TTL |

## VPN Not Working

**Symptom:** Guest can't reach Plex or other services after connecting to VPN.

| Check | Command | What to look for |
|-------|---------|-----------------|
| wg-easy running | `docker logs wg-easy` | Should show WireGuard interface up |
| DNAT rules applied | `iptables -t nat -L PREROUTING` (on host) | Should show rules for ports 8989, 7878, etc. |
| route_localnet | `sysctl net.ipv4.conf.all.route_localnet` | Must be 1 |
| IP forwarding | `sysctl net.ipv4.ip_forward` | Must be 1 |
| Client config | Download .conf from onboarding page | `AllowedIPs` should include LAN subnet and 10.13.13.0/24 |

**Common causes:**
- `route_localnet` not set → add to `/etc/sysctl.d/` and reload
- wg-easy POST_UP script failed → check `docker logs wg-easy` for iptables errors
- Wrong `AllowedIPs` in client config → should be split tunnel, not `0.0.0.0/0`

## Status Page Issues

### Can't log in

| Check | What to look for |
|-------|-----------------|
| Email in allowlist | `STATUSPAGE_ALLOWED_EMAILS` in `.env` must include the email |
| SMTP working | `docker logs statuspage` — look for "Failed to send email" |
| Rate limited | 3 attempts per 10 minutes — wait and retry |
| Token expired | Magic links are valid for 15 minutes only |

### Dashboard shows errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| Services show red | Service is down or slow (3s timeout) | Check individual service with `curl` |
| Library counts wrong | Sonarr/Radarr API timeout | Refresh page — uses parallel fetch with 3s timeout |
| Trakt log empty | No sync has run yet or log file missing | Wait for next hourly cron run |
| "0 movies, 0 series" | API keys invalid | Verify `SONARR_API_KEY`, `RADARR_API_KEY` in `.env` |

## DNS / Remote Access Issues

**Symptom:** Can't reach services from LAN using DuckDNS domain.

| Check | Command | What to look for |
|-------|---------|-----------------|
| dnsmasq running | `nslookup $CADDY_DOMAIN_STATUS $SERVER_IP` | Should resolve to `$SERVER_IP` |
| Client DNS | Device network settings | Must use `$SERVER_IP` as DNS server |
| DuckDNS updating | `docker logs duckdns` | Should show successful updates |
| Caddy running | `docker logs caddy` | Should show TLS certificate obtained |

**Common causes:**
- Client not using dnsmasq as DNS → configure router to advertise `$SERVER_IP` as DNS
- Hairpin NAT → dnsmasq solves this by resolving DuckDNS domains to LAN IP
- Caddy TLS renewal failed → check `docker logs caddy` for ACME errors

## Useful Commands

```bash
# Check all services quickly
for svc in plex sonarr radarr prowlarr tautulli transmission; do
  docker inspect --format='{{.Name}} {{.State.Status}}' $svc
done

# View recent cron activity
docker logs cron --tail 100 --since 1h

# Check disk usage
docker exec cron du -sh /mnt/mediaserver/media/*

# Force Trakt sync now
docker exec cron /scripts/trakt-sync.sh

# Restart a stuck service
docker compose restart sonarr
```

## Related pages
- [Setup](Setup) — initial installation and configuration
- [Maintenance](Maintenance) — cron jobs and cleanup details
- [VPN](VPN) — WireGuard configuration
- [Remote Access](Remote-Access) — Caddy, DuckDNS, and DNS
