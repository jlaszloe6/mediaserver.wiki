The security model for this system. Honest about what is hardened and what assumes trust.

## Trust Model

This is a **homelab system for a single owner on a trusted network**, with optional guest access.

- **Owner (admin)**: full trust -- admin access to all services and the status page
- **Guests**: invited by admin, isolated to guest Jellyfin libraries (Guest Movies, Guest TV Shows), can request via Seerr (routed to guest root folders)
- **Internet**: untrusted -- the five web services below go through Caddy with GeoIP filtering and TLS; Transmission's torrent peer port (51413, TCP+UDP) is a separate internet-facing surface with neither, since GeoIP/TLS don't apply to raw BitTorrent peer traffic (see below)

## Internet Exposure

Five services are reachable from the internet, all behind Caddy reverse proxy on the `mediaserver` bridge network:

| Domain | Backend | Purpose |
|--------|---------|---------|
| `$CADDY_DOMAIN_JELLYFIN` | `jellyfin:8096` | Jellyfin streaming |
| `$CADDY_DOMAIN_SEERR` | `seerr:5055` | Media request UI |
| `$CADDY_DOMAIN_STATUS` | `statuspage:8080` | Status page dashboard |
| `$CADDY_DOMAIN_NAVIDROME` | `navidrome:4533` | Music streaming (Subsonic/OpenSubsonic) |
| `$CADDY_DOMAIN_AUDIOBOOKSHELF` | `audiobookshelf:13378` | Audiobook streaming |

**Protections applied to all five:**
- TLS via Let's Encrypt (DNS-01 challenge, auto-renewal)
- GeoIP filter: only Hungarian IPs allowed (MaxMind GeoLite2-Country database, updated weekly by `geodb-update.sh`)
- LAN IPs (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 127.0.0.0/8) pass through without GeoIP check
- Security headers: HSTS (1 year), X-Content-Type-Options, Referrer-Policy, Server header removed

**Not exposed:**
- Sonarr, Radarr, Prowlarr, Lidarr -- their admin UIs are only reachable within the Docker bridge network, or via `$SERVER_IP`-bound LAN ports for Lidarr (see below)
- Lidarr in particular has no built-in login enabled by default -- this is exactly why it stays off Caddy. Don't expose it without first enabling authentication in its own settings.

**Exposed, but not through Caddy:**
- Transmission's peer port (51413/tcp, 51413/udp) is bound to `0.0.0.0` -- deliberately internet-facing, since torrent peer connectivity needs to be reachable from arbitrary peers. Its admin UI/RPC API is not exposed this way -- only the peer port itself.

## Network Isolation

All services run on a custom Docker bridge network (`mediaserver`). There are no host-networked containers.

**No Docker socket is mounted anywhere.** The cron and ebook-pipeline containers do everything via HTTP API calls (Sonarr/Radarr/Transmission/Audiobookshelf) rather than `docker exec` or spinning up sibling containers -- this is also why ebook-pipeline bakes Calibre directly into its own image instead of spinning up a throwaway conversion container per download.

**Cron jobs run as non-root.** Both the `cron` and `ebook-pipeline` daemons still start as root (both busybox crond and Debian cron need that to switch users per job), but the actual scripts they run execute as a dedicated non-root user (`cronjob` / `ebookjob`, matching `PUID`/`PGID`) -- not root. This matters most for `ebook-pipeline`, which parses untrusted downloaded file content through Calibre.

**Published ports** are minimal:

| Port | Service | Accessible from |
|------|---------|----------------|
| 443/tcp | Caddy | WAN (HTTPS) |
| 8096/tcp | Jellyfin | LAN only |
| 8686/tcp | Lidarr | LAN only (no auth -- treat as sensitive) |
| 4533/tcp | Navidrome | LAN only (also proxied via Caddy above) |
| 13378/tcp | Audiobookshelf | LAN only (also proxied via Caddy above) |
| 5055/tcp | Seerr | LAN only (also proxied via Caddy above) |
| 51413/tcp | Transmission | WAN (torrent peers) |
| 51413/udp | Transmission | WAN (torrent peers -- uTP/DHT) |

## Firewall (UFW)

```bash
sudo ufw default deny incoming
sudo ufw allow from $LAN_SUBNET to any port 22 proto tcp comment 'SSH (LAN only)'
sudo ufw allow 443/tcp comment 'Caddy HTTPS'
sudo ufw allow 51413/tcp comment 'Transmission peer port'
sudo ufw allow 51413/udp comment 'Transmission peer port (uTP/DHT)'
sudo ufw allow from $LAN_SUBNET to any port 53 comment 'DNS (dnsmasq for LAN)'
```

All other incoming traffic is blocked (default deny). SSH and DNS are restricted to the LAN subnet.

## fail2ban

fail2ban is enabled to protect SSH against brute-force attacks (sshd jail, nftables ban action). X11Forwarding is disabled in the SSH config. Both are provisioned automatically by `server-setup.sh` on a fresh server -- this was previously done by hand and undocumented in the script, which would have silently regressed on a disaster-recovery re-provision; fixed so DR reproduces the actual hardened state.

## Authentication

### Status Page
- **Magic link**: email -> 15-minute token (SHA-256 hashed in DB, single-use) -> 30-day session
- **Access control**: `ALLOWED_EMAILS` allowlist + DB-managed guests (admin can invite/remove from dashboard). Removal deletes the guest's Jellyfin and Seerr accounts (not just status page access) and re-checks authorization on every request, so an already-open session is invalidated on its next request rather than staying valid until it expires. A failed revocation keeps the guest record (rather than dropping it) so it can be retried.
- **Admin**: first `ALLOWED_EMAILS` entry or explicit `ADMIN_EMAIL` env var -- only admin sees invite/guest management UI
- **CSRF**: per-session token on all POST forms, including logout (POST-only, was previously a bare GET link)
- **Turnstile**: Cloudflare captcha on login form. Fails closed by default if unconfigured (`REQUIRE_TURNSTILE=true`) -- an accidental deploy without Cloudflare credentials rejects logins rather than silently skipping the captcha. Set `REQUIRE_TURNSTILE=false` to explicitly opt out for local dev.
- **Rate limiting**: 3 attempts per 10 minutes per email, plus a separate per-IP cap (6 per 10 minutes) across all emails from that IP. Backed by the `login_tokens` SQLite table, not in-memory -- persists across app restarts.
- **Session cookies**: `Secure`, `HttpOnly`, `SameSite=Lax`
- **Container**: runs as a non-root user (`PUID`/`PGID`, matching Navidrome/Audiobookshelf's convention -- the official `python:3.12-slim` image has no built-in non-root support), on top of the existing `read_only` + `tmpfs` hardening

### Jellyfin
- Local account auth (configured during setup wizard)
- Guest users auto-created via API with `EnableAllFolders=false`, restricted to guest libraries
- No external auth provider needed
- **Fails closed**: if the guest library restriction can't be applied and verified (e.g. guest libraries not found, Jellyfin policy update fails), the newly created account is deleted and the invite is reported as failed -- no unrestricted guest account is ever left behind, and no welcome email goes out

### Seerr
- Jellyfin auth (sign in with Jellyfin credentials)
- Guest users auto-imported and routed to guest root folders via override rules

### Other Services
- Sonarr, Radarr, Prowlarr: API key auth (keys in `.env`, never exposed to internet)
- Transmission: RPC with session ID (bridge network only)

## Runtime Isolation

The stack runs as a dedicated `mediaserver` system user (no login shell, in docker group):

- **Runtime**: `/opt/mediaserver` (owned by `mediaserver`, group-writable with setgid)
- **Containers**: PUID/PGID set via `.env` to match the `mediaserver` user's UID/GID
- **GitHub Actions runner**: systemd service running as `mediaserver`
- **Admin access**: developer user is in the `mediaserver` group for interactive management
- **SSH deploy keys**: stored in `/opt/mediaserver/.ssh/`, included in daily backup
- **`.ssh/`** added to `.gitignore` to prevent accidental commits

## Secrets Management

All secrets live in `.env` (gitignored, never committed, permissions `640`):

| Category | Variables |
|----------|-----------|
| API keys | `SONARR_API_KEY`, `RADARR_API_KEY`, `PROWLARR_API_KEY`, `BAZARR_API_KEY`, `LIDARR_API_KEY`, `JELLYFIN_API_KEY`, `SEERR_API_KEY`, `AUDIOBOOKSHELF_API_KEY` |
| SMTP | `SMTP_SERVER`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` |
| Turnstile | `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY`, `REQUIRE_TURNSTILE` |
| DNS | `DUCKDNS_TOKEN`, `MAXMIND_ACCOUNT_ID`, `MAXMIND_LICENSE_KEY` |
| Status page | `STATUSPAGE_SECRET_KEY` |
| Backups | `BACKUP_ENCRYPTION_KEY` (required -- see below) |

The `.env` file has `640` permissions -- readable by the `mediaserver` user and group only.

Scripts load secrets via `source .env` (not grep+cut). Docker services receive them via `${VAR}` interpolation in docker-compose.yml.

### Backup encryption

Daily backups (`.env`, all service configs, SSH deploy keys, SQLite snapshots) are encrypted with AES-256-CBC via `BACKUP_ENCRYPTION_KEY` -- this is mandatory, not optional; `backup.sh` refuses to run without it, since an unencrypted backup would put every credential in this table in one plaintext tarball on the NAS. `restore.sh` transparently decrypts `.enc` backups (and still supports restoring older plaintext `backup-*.tar.gz` files created before this was enforced).

CBC alone has no integrity check, so `backup.sh` also authenticates the ciphertext (encrypt-then-MAC): a detached HMAC-SHA256 sidecar (`backup-*.tar.gz.enc.hmac`) is written next to every backup, keyed by a subkey derived from `BACKUP_ENCRYPTION_KEY` via a single HMAC step (a fixed public label plays HMAC's "key" role, the real secret plays the "message" role, read from a temp file rather than a command-line argument -- keeps the master key out of `ps`/`/proc/<pid>/cmdline`). `restore.sh` verifies this before decrypting and refuses on a mismatch (tampered or corrupted backup), and fails closed on a missing sidecar too -- `--allow-unverified` is the explicit, deliberate opt-in for restoring a backup made before this feature existed. It then also sanity-checks the decrypted archive (valid tar.gz, `manifest.txt` present) before a live restore touches anything, so a bad decrypt is caught before containers are stopped rather than mid-restore.

## Known Limitations

- **Rate limiting has no lockout escalation**: a fixed 3-per-10-min (email) / 6-per-10-min (IP) cap, no increasing backoff or permanent ban. Acceptable for a single-user homelab; an attacker could enumerate emails (but responses are constant -- "if registered, link sent").
- **GeoIP is not foolproof**: VPN users from other countries can appear as Hungarian. This is a convenience filter, not a security boundary.
- **PAM SSH agent auth**: passwordless sudo for SSH key-authenticated sessions via `pam_ssh_agent_auth`. Password-based or TTY logins still require sudo password.

## Related pages
- [Status Page](Status-Page) -- authentication and dashboard details
- [Remote Access](Remote-Access) -- Caddy and DuckDNS
- [Maintenance](Maintenance) -- cron jobs and automated scripts
