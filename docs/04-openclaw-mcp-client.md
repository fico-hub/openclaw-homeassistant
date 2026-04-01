# OpenClaw MCP Client Configuration

## Overview

Connect OpenClaw to Home Assistant's MCP Server, enabling the AI agent to control smart home devices via tool calling.

## Prerequisites

- OpenClaw instance running
- Home Assistant with MCP Server enabled (see [03-ha-mcp-server.md](03-ha-mcp-server.md))
- HA Long-Lived Access Token created

## Configuration

### Option 1: Via CLI

```bash
openclaw mcp set homeassistant '{"url":"http://<HA_HOST>:8123/api/mcp","headers":{"Authorization":"Bearer <YOUR_TOKEN>"}}'
```

### Option 2: Manual Edit

Add to `openclaw.json`:

```json
{
  "mcp": {
    "servers": {
      "homeassistant": {
        "url": "http://<HA_HOST>:8123/api/mcp",
        "headers": {
          "Authorization": "Bearer <YOUR_TOKEN>"
        }
      }
    }
  }
}
```

Since OpenClaw and HA are on the same host, `<HA_HOST>` can be `localhost`.

### Verify Connection

```bash
openclaw mcp list
openclaw mcp show homeassistant
```

## How It Works

1. OpenClaw discovers available tools from HA's MCP Server automatically
2. When you ask OpenClaw to control a device (e.g., "turn on the living room lights"), the AI agent:
   - Recognizes the intent maps to an HA tool
   - Calls the MCP tool with the appropriate parameters
   - Returns the result to you
3. HA resolves the intent against exposed entities and executes the action

## Transport Details

- OpenClaw supports both **stdio** and **HTTP/SSE** MCP transports
- HA's MCP Server uses **Streamable HTTP** (stateless)
- The `url` field in config triggers HTTP transport mode

## If Using ha-mcp Instead of Official MCP Server

```json
{
  "mcp": {
    "servers": {
      "homeassistant": {
        "url": "http://localhost:8080/sse",
        "headers": {}
      }
    }
  }
}
```

ha-mcp uses SSE transport on port 8080 by default, and authentication is handled server-side (the HA token is configured in ha-mcp's environment, not in the MCP client).

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Connection refused | Check HA is running and MCP Server integration is enabled |
| 401 Unauthorized | Verify the Long-Lived Access Token is correct and not expired |
| 404 Not Found | MCP Server integration not installed in HA |
| No tools discovered | Check entity exposure settings in HA (Settings → Voice Assistants → Expose) |
| Timeout | Check network connectivity between OpenClaw and HA |

## References

- [Home Assistant MCP Server Docs](https://www.home-assistant.io/integrations/mcp_server/)
- [MCP Protocol Specification](https://spec.modelcontextprotocol.io/)
