WireGuard VPN for remote access to Plex and all media server services from Android TV and phones when outside the home network.

## Why VPN instead of reverse proxy?

Plex apps (without Plex Pass) can't use custom server URLs or the Caddy reverse proxy. A VPN tunnel puts the device "on the home LAN" so Plex discovery and all services work natively.

## Architecture

```
Client (10.13.13.x) ──► WireGuard tunnel ──► Server (10.13.13.1 / $SERVER_IP)
                                                ├── Host services (direct)
                                                │   Plex :32400, Seerr :5055,
                                                │   Tautulli :8181, Status :8080,
                                                │   Uptime Kuma :3001
                                                └── Bridge services (DNAT rules)
                                                    Sonarr :8989, Radarr :7878,
                                                    Prowlarr :9696, Transmission :9091,
                                                    FlareSolverr :8191
```

## Implementation

Uses [wg-easy](https://github.com/wg-easy/wg-easy) — WireGuard with a web UI for peer management and QR code generation. Runs on host network so VPN clients can reach all services.

### Split tunnel

Only home LAN traffic goes through the VPN. Netflix, YouTube, and other internet traffic goes direct.

- VPN subnet: `10.13.13.0/24`
- AllowedIPs: `$LAN_SUBNET, 10.13.13.0/24`
- DNS: `$SERVER_IP` (dnsmasq — resolves DuckDNS domains to LAN IP within the tunnel)

### Localhost-bound services

Sonarr, Radarr, Prowlarr, Transmission, and FlareSolverr bind to `127.0.0.1`. VPN clients at `10.13.13.x` accessing `$SERVER_IP:<port>` can't reach them directly.

**Fix**: iptables DNAT rules in WG_POST_UP redirect `$SERVER_IP:<port>` → `127.0.0.1:<port>` for traffic arriving on `wg0`, plus `route_localnet=1` sysctl to allow routing to loopback.

### Environment variables

| Variable | Description |
|----------|-------------|
| `WG_HOST` | Public hostname for client endpoint (DuckDNS domain) |
| `WG_PASSWORD_HASH` | Bcrypt hash for web UI login (`$$` escaped for Docker) |
| `WG_PASSWORD` | Plain-text password for the wg-easy API (used by the onboarding system to auto-create guest clients) |

Generate the password hash:
```bash
docker run --rm ghcr.io/wg-easy/wg-easy wgpw 'YourPassword'
```
Double all `$` signs in the hash before adding to `.env`.

## Host prerequisites

### Firewall (UFW)

```bash
sudo ufw allow 51820/udp comment "WireGuard"
sudo ufw allow in on wg0 from 10.13.13.0/24 comment "WireGuard VPN"
```

### Sysctl for DNAT to loopback

The `route_localnet=1` sysctl must be set on the host — it can't be set inside the container (host network mode makes `/proc/sys` read-only).

```bash
echo 'net.ipv4.conf.all.route_localnet=1' | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl -w net.ipv4.conf.all.route_localnet=1
```

### Router

Forward **UDP 51820** → `$SERVER_IP:51820`.

## Client setup

### Admin (manual)

1. Start wg-easy: `docker compose up -d wg-easy`
2. Open `http://localhost:51821` (from server or SSH tunnel)
3. Log in with the password
4. Create clients (e.g. `janos-tv`, `janos-phone`)
5. Show QR code → scan with WireGuard app on device
6. On Android TV: set **Always-on VPN** in system settings

### Guests (auto-created during onboarding)

When a guest is approved via the self-service onboarding flow (`/onboard`), a WireGuard client is **auto-created** and the guest receives setup instructions by email:

| Device | Setup method |
|--------|-------------|
| Phone / Tablet | Scan QR code or import `.conf` file |
| Laptop / Desktop | Import `.conf` file into WireGuard app |
| Android TV | Transfer `.conf` file via USB drive or Google Drive, import in WireGuard app |

## Verification

1. Create a test client and scan QR on phone
2. Disconnect phone from WiFi (use mobile data)
3. Enable WireGuard tunnel
4. Browse to `$SERVER_IP:32400` — Plex loads
5. Browse to `$SERVER_IP:8989` — Sonarr loads (tests DNAT)
6. Open Plex app — server discovered and playable
7. Disable WireGuard — confirm services are unreachable (proves split tunnel)
