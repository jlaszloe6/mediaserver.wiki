Email notifications are sent via [Brevo](https://www.brevo.com) (formerly Sendinblue) SMTP relay. All emails use a consistent dark theme matching the status page and show "Freya Media Server" as the sender name.

## SMTP Setup (Brevo)

1. Create a free account at [brevo.com](https://www.brevo.com)
2. Add and verify a sender address under **Senders, Domains & Dedicated IPs**
3. Get SMTP credentials from **Settings → SMTP & API → SMTP**

**Note:** Without a custom domain, Brevo rewrites the sender address to `yourname@brevosend.com`. Emails still arrive, but the "from" won't show your actual email address.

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

Then run `./scripts/init-setup.sh` — it configures Sonarr, Radarr, and Seerr email notifications automatically.

## Notification Sources

### Status Page (all dark-themed HTML emails)

| Event | Recipient | Subject |
|-------|-----------|---------|
| Login request | User | Status Page Login |
| Send Guide button | User | Media Server - Quick Actions Guide |
| Guest requests access | Each admin (`ADMIN_EMAILS`) | New guest request: {name} |
| Admin approves guest | Guest | You're approved! Continue your setup |
| Admin rejects guest | Guest | Media Server access update |
| Guest completes onboarding | Guest | Welcome to the Media Server! |
| Guest completes onboarding | Each admin (`ADMIN_EMAILS`) | Guest onboarding complete: {name} |

### Sonarr / Radarr (built-in notifications)

Emails the owner (`SMTP_TO`) on these events:

- **Import Complete** — download imported into library and ready to watch
- **Upgrade** — better quality version found and imported
- **Health Issue** — service problem detected

> **Grab notifications are disabled** — they fire when a download starts searching, which is low-value noise. You only need to know when content is ready to watch (Import Complete).

### Seerr (per-user notifications)

Each user who requests media through Seerr gets notified about their own requests:
- Media available
- Media auto-approved
- Media declined
- Poster images embedded in emails
- Users must have an email address set in their profile

### Shell Scripts (cron)

| Script | Schedule | Recipient | Event |
|--------|----------|-----------|-------|
| `guest-notify.sh` | Every 15 min | Individual guest | New content imported into guest libraries |
| `queue-cleanup.sh` | Every 30 min | Owner (`SMTP_TO`) | Suspicious files, stuck imports, stalled downloads |

### Uptime Kuma

Service up/down alerts via Brevo SMTP. Configure through the Uptime Kuma web UI (Settings → Notifications).

## Per-User vs Global Notifications

| Source | Scope | Use case |
|--------|-------|----------|
| Sonarr/Radarr | Global (owner only) | Import complete, upgrades, health issues |
| Seerr | Per-user (requester only) | Request status updates |
| Status Page | Targeted (user/guest/admin) | Auth, onboarding, management |
| guest-notify.sh | Per-guest | New content available |
| queue-cleanup.sh | Global (owner only) | Download queue alerts |
| Uptime Kuma | Global (configured recipient) | Service health alerts |

For multi-user setups, have users request media through **Seerr** rather than Trakt watchlists — this way each user gets notified only about their own requests.

## One-Time Maintenance

To disable onGrab on an existing install (if it was enabled previously):

```bash
./scripts/disable-ongrab.sh
```

## Related pages
- [Setup](Setup) — initial configuration
- [Status Page](Status-Page) — dashboard and guest management
- [Guest System](Guest-System) — onboarding flow
- [Monitoring](Monitoring) — Uptime Kuma service health alerts
