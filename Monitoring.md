# Monitoring

[Uptime Kuma](https://github.com/louislam/uptime-kuma) monitors all services and sends email alerts when something goes down.

## Dashboard

Access at `http://localhost:3001` (login: `admin`).

The dashboard shows real-time status, response times, and uptime history for every service.

## Monitored Services

| Monitor | Type | Endpoint | Interval |
|---------|------|----------|----------|
| Plex | HTTP | `localhost:32400/identity` | 60s |
| Sonarr | HTTP | `localhost:8989/ping` | 60s |
| Radarr | HTTP | `localhost:7878/ping` | 60s |
| Prowlarr | HTTP | `localhost:9696/ping` | 60s |
| Transmission | TCP Port | `localhost:9091` | 60s |
| Tautulli | HTTP | `localhost:8181/status` | 60s |
| Seerr | HTTP | `localhost:5055` | 60s |
| FlareSolverr | HTTP | `localhost:8191` | 120s |
| Caddy | TCP Port | `localhost:443` | 60s |

Each monitor retries 3 times (30s apart) before marking a service as **down**.

## Email Alerts

When a service goes down or comes back up, an email is sent to the configured address via Brevo SMTP.

**Subject format:** `[Uptime Kuma] DOWN: Sonarr` / `[Uptime Kuma] UP: Sonarr`

## Docker Setup

Uptime Kuma runs on the host network (needs to reach all services on localhost):

```yaml
uptime-kuma:
  image: louislam/uptime-kuma:1
  container_name: uptime-kuma
  network_mode: host
  environment:
    - UPTIME_KUMA_PORT=3001
  volumes:
    - ./config/uptime-kuma:/app/data
  restart: unless-stopped
```

## Binding

Uptime Kuma listens on `0.0.0.0:3001` — it is accessible from the LAN. If you want to restrict access, use a firewall rule:

```bash
sudo ufw deny 3001
```

Then access via SSH tunnel: `ssh -L 3001:localhost:3001 user@server`
