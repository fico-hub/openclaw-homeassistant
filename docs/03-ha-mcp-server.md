# Home Assistant MCP Server Configuration

## Overview

Home Assistant (2025.2+) includes a built-in MCP (Model Context Protocol) Server that allows AI agents like OpenClaw to discover and control HA devices via standard tool calling.

## Enable MCP Server in HA

1. Go to **Settings → Devices & Services**
2. Click **Add Integration**
3. Search for **"Model Context Protocol Server"**
4. Follow the setup wizard

Once enabled, the MCP endpoint is available at:

```
http://<ha-host>:8123/api/mcp
```

## Transport Protocol

- **Streamable HTTP** (stateless, JSON-RPC 2.0 over HTTP POST)
- NOT the older SSE transport
- Clients that only support `stdio` need the `mcp-proxy` bridge

## Authentication

### Create a Long-Lived Access Token

1. Open HA web UI
2. Click your **username/avatar** (bottom-left sidebar)
3. Go to the **Security** tab
4. Scroll to **Long-Lived Access Tokens**
5. Click **Create Token**
6. Name it (e.g., "OpenClaw MCP Access")
7. **Copy the token immediately** — it's shown only once

Use as Bearer token:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

## Configure Exposed Entities

The MCP Server only exposes entities you explicitly allow:

1. Go to **Settings → Voice Assistants**
2. Select the **Expose** tab
3. Toggle on the entities you want OpenClaw to control
4. Only toggled entities are accessible via MCP

**Recommendation**: Start by exposing only your Aqara wall switches. Add more as needed.

## MCP Features

| Feature | Supported |
|---------|-----------|
| Tools | Yes |
| Prompts | Yes |
| Resources | No |
| Sampling | No |
| Notifications | No |

The official integration routes control through the **Assist API** — the same API used by HA's built-in voice assistants. The AI sends natural language intents, and HA's intent system resolves them.

## Alternative: ha-mcp (Community, 93 Tools)

For more granular control, the community [ha-mcp](https://github.com/homeassistant-ai/ha-mcp) project exposes 93 tools including:

- `ha_call_service` — execute any HA service directly
- `ha_search_entities` — fuzzy entity search
- `ha_get_state` / `ha_get_states` — entity state queries
- `ha_bulk_control` — control multiple devices at once
- Automation CRUD, history, statistics, and more

### Deploy ha-mcp via Docker

```bash
docker run -d \
  --name ha-mcp \
  --restart=unless-stopped \
  -e HOMEASSISTANT_URL=http://localhost:8123 \
  -e HOMEASSISTANT_TOKEN=<your_token> \
  -p 8080:8080 \
  ghcr.io/homeassistant-ai/ha-mcp
```

Or add to docker-compose.yml:

```yaml
  ha-mcp:
    image: ghcr.io/homeassistant-ai/ha-mcp
    container_name: ha-mcp
    restart: unless-stopped
    network_mode: host
    environment:
      HOMEASSISTANT_URL: http://localhost:8123
      HOMEASSISTANT_TOKEN: ${HA_TOKEN}
```

## Comparison: Official MCP Server vs ha-mcp vs REST API

| Aspect | Official MCP | ha-mcp | REST API |
|--------|-------------|--------|----------|
| Setup | Built-in, zero infra | Separate container | Built-in |
| Tools | Assist API (natural language) | 93 granular tools | Manual endpoint calls |
| AI-native | Yes | Yes | No |
| Device control | Via intent resolution | Via `ha_call_service` | Via `/api/services/...` |
| Automation editing | No | Yes | Yes |
| History/statistics | No | Yes | Yes |
| Maturity | Official but young | Community, active | Stable, years of use |

**Recommendation**: Start with the **official MCP Server** for simplicity. Switch to **ha-mcp** if you need more granular control.

## References

- [Home Assistant MCP Server Docs](https://www.home-assistant.io/integrations/mcp_server/)
- [ha-mcp GitHub](https://github.com/homeassistant-ai/ha-mcp)
- [HA Community - Getting Started with MCP Servers](https://community.home-assistant.io/t/getting-started-with-mcp-servers/937703)
