# Home Assistant Docker Deployment Guide

## Overview

Home Assistant Container (Docker) deployment, running alongside OpenClaw on the same host. Includes Matter Server for Aqara M3 integration.

## System Requirements

- Docker Engine 23.0.0+
- Minimum: 2 GB RAM / 32 GB storage
- Recommended: 4 GB RAM / 64 GB storage
- IPv6 must be enabled on the host (required for Matter)

## Docker Compose

```yaml
services:
  homeassistant:
    container_name: homeassistant
    image: "ghcr.io/home-assistant/home-assistant:stable"
    volumes:
      - ./ha-config:/config
      - /etc/localtime:/etc/localtime:ro
      - /run/dbus:/run/dbus:ro
    restart: unless-stopped
    privileged: true
    network_mode: host
    environment:
      TZ: Asia/Shanghai

  matter-server:
    image: ghcr.io/matter-js/python-matter-server:stable
    container_name: matter-server
    restart: unless-stopped
    network_mode: host
    security_opt:
      - apparmor:unconfined
    volumes:
      - ./matter-data:/data
      - /run/dbus:/run/dbus:ro
```

## Key Configuration Notes

### Network Mode: Must Use Host

Both containers **must** use `network_mode: host` because:

- Matter requires IPv6 multicast for device discovery
- mDNS/Zeroconf needs direct network access
- Bridge mode breaks multicast, making Matter pairing impossible

### Ports Used

| Port | Service | Purpose |
|------|---------|---------|
| 8123 | Home Assistant | Web UI |
| 5580 | Matter Server | WebSocket API |

Ensure no other service on the host uses these ports.

### Volumes to Back Up

| Path | Content | Critical |
|------|---------|----------|
| `./ha-config` | All HA configuration, database, automations | Yes |
| `./matter-data` | Matter fabric credentials | Yes - cannot be regenerated |

## Deployment Steps

1. Create project directory:
   ```bash
   mkdir -p ~/homeassistant && cd ~/homeassistant
   ```

2. Create `docker-compose.yml` with the content above

3. Start the services:
   ```bash
   docker compose up -d
   ```

4. Access HA at `http://<host-ip>:8123`

5. Complete the onboarding wizard (create admin account, set location, etc.)

6. Connect Matter Server:
   - Go to **Settings → Devices & Services → Add Integration**
   - Search for **Matter**
   - Enter WebSocket URL: `ws://localhost:5580/ws`

## Notes

- **No Add-on Store**: HA Container does not include the Supervisor, so there is no Add-on Store. Services like Mosquitto, Node-RED, etc. must be run as separate Docker containers.
- **Privileged mode**: Required for USB device access (future Zigbee dongle, Bluetooth, etc.)
- **D-Bus mount** (`/run/dbus`): Needed for Bluetooth integration and Matter commissioning

## References

- [Home Assistant Installation - Linux](https://www.home-assistant.io/installation/linux/)
- [Home Assistant Matter Integration](https://www.home-assistant.io/integrations/matter/)
- [python-matter-server GitHub](https://github.com/home-assistant-libs/python-matter-server)
