Email notifications are sent via [Brevo](https://www.brevo.com) (formerly Sendinblue) SMTP relay. All emails use a consistent dark theme matching the status page. The sender name is configured via the `SERVER_NAME` env var (default "Media Server").

## SMTP Setup (Brevo)

1. Create a free account at [brevo.com](https://www.brevo.com)
2. Add and verify a sender address under **Senders, Domains & Dedicated IPs**
3. Get SMTP credentials from **Settings -> SMTP & API -> SMTP**

**Note:** Without a custom domain, Brevo rewrites the sender address to `yourname@brevosend.com`. Emails still arrive, but the "from" will not show your actual email address.

## Automated Setup

Add your SMTP credentials to `.env`:

```bash
SMTP_SERVER=your-smtp-server
SMTP_PORT=587
SMTP_USER=your-smtp-user
SMTP_PASSWORD=your-smtp-key
SMTP_FROM=your-verified-sender@example.com
SMTP_TO=recipient@example.com
```

Then run `docker exec cron /scripts/init-setup.sh` -- it configures Sonarr, Radarr, and Seerr email notifications automatically. (It must run inside a container on the `mediaserver` bridge network, since it calls other services by Docker service name -- `./scripts/init-setup.sh` directly on the host won't resolve those hostnames.)

## Notification Sources

### Status Page (dark-themed HTML emails)

| Event | Recipient | Subject |
|-------|-----------|---------|
| Login request | User | Status Page Login |
| Send Guide button | User | Media Server - Quick Actions Guide |

### Sonarr / Radarr (built-in notifications)

Emails the owner (`SMTP_TO`) on these events:

- **Import Complete** -- download imported into library and ready to watch
- **Upgrade** -- better quality version found and imported
- **Health Issue** -- service problem detected

> **Grab notifications are disabled** -- they fire when a download starts searching, which is low-value noise. You only need to know when content is ready to watch (Import Complete).

### Seerr (per-user notifications)

Each user who requests media through Seerr gets notified about their own requests:
- Media available
- Media auto-approved
- Media declined
- Poster images embedded in emails
- Users must have an email address set in their profile

### Sonarr / Radarr → Jellyfin (library scan)

Sonarr and Radarr have a Jellyfin notification configured that triggers a library scan on import, upgrade, rename, and file deletion. This ensures new content appears in Jellyfin immediately after download -- no waiting for a scheduled scan.

As a fallback, `jellyfin-scan.sh` runs every minute via cron to catch manually added files.

### Shell Scripts (cron)

| Script | Schedule | Recipient | Event |
|--------|----------|-----------|-------|
| `queue-cleanup.sh` | Every 30 min | Owner (`SMTP_TO`) | Suspicious files, stuck imports, stalled downloads |
| `pipeline-monitor.sh` | Every 30 min | Admin | Prowlarr indexers disabled, stuck downloads, NFS issues, Jellyfin empty |

## One-Time Maintenance

To disable onGrab on an existing install (if it was enabled previously):

```bash
./scripts/disable-ongrab.sh
```

## Related pages
- [Setup](Setup) -- initial configuration
- [Status Page](Status-Page) -- dashboard details
- [Maintenance](Maintenance) -- cron jobs and script schedules
