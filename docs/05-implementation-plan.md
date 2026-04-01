# Implementation Plan

## Phase 1: Deploy Home Assistant (Day 1)

### 1.1 Prepare Docker Environment

- [ ] Ensure Docker Engine 23.0.0+ is installed
- [ ] Ensure IPv6 is enabled on the host
- [ ] Create project directory

### 1.2 Deploy HA + Matter Server

- [ ] Create `docker-compose.yml` (see [01-ha-docker-deployment.md](01-ha-docker-deployment.md))
- [ ] Run `docker compose up -d`
- [ ] Access HA at `http://localhost:8123`
- [ ] Complete onboarding wizard

### 1.3 Connect Matter Server

- [ ] In HA: Settings → Devices & Services → Add Integration → Matter
- [ ] Enter WebSocket URL: `ws://localhost:5580/ws`
- [ ] Verify Matter integration is active

## Phase 2: Connect Aqara M3 via Matter (Day 1-2)

### 2.1 Prepare Aqara Side

- [ ] Update M3 Hub firmware to v4.3.7+
- [ ] Update Aqara Home app to v5.1.9+
- [ ] In Aqara Home: Hub M3 → Third-Party Matter Ecosystems
- [ ] Save the 11-digit pairing code

### 2.2 Pair in Home Assistant

- [ ] Use HA Companion App on phone
- [ ] Add Matter device with the pairing code
- [ ] Wait for commissioning (1-2 minutes)
- [ ] Verify switch entities appear in HA

### 2.3 Verify Control

- [ ] In HA dashboard, toggle a switch
- [ ] Confirm the physical light turns on/off
- [ ] Confirm Siri/HomePod control still works independently
- [ ] Test toggling from HomeKit, verify HA state updates

## Phase 3: Enable MCP Server (Day 2)

### 3.1 Setup MCP Server

- [ ] In HA: Settings → Devices & Services → Add Integration → Model Context Protocol Server
- [ ] Create Long-Lived Access Token (Profile → Security → Long-Lived Access Tokens)
- [ ] Save the token securely

### 3.2 Configure Entity Exposure

- [ ] Go to Settings → Voice Assistants → Expose tab
- [ ] Enable only the Aqara wall switch entities
- [ ] Verify exposed entities list

## Phase 4: Connect OpenClaw (Day 2-3)

### 4.1 Configure MCP Client

- [ ] Add HA MCP server to OpenClaw config:
  ```bash
  openclaw mcp set homeassistant '{"url":"http://localhost:8123/api/mcp","headers":{"Authorization":"Bearer <TOKEN>"}}'
  ```
- [ ] Verify with `openclaw mcp list`

### 4.2 Test End-to-End

- [ ] Send a message to OpenClaw: "Turn on the living room light"
- [ ] Verify the switch toggles
- [ ] Test: "Turn off all lights"
- [ ] Test: "What's the status of the bedroom light?"

## Phase 5: Validation & Hardening (Day 3)

- [ ] Test HA restart: verify OpenClaw reconnects automatically
- [ ] Test M3 restart: verify Matter reconnects
- [ ] Test network disruption: verify graceful degradation
- [ ] Confirm HomeKit chain is 100% unaffected throughout all tests
- [ ] Set up HA backup schedule for `/config` and Matter `/data` directories

## Estimated Timeline

| Phase | Duration | Dependency |
|-------|----------|------------|
| Phase 1: Deploy HA | 1-2 hours | Docker environment |
| Phase 2: Connect M3 | 1-2 hours | Phase 1 |
| Phase 3: MCP Server | 30 minutes | Phase 2 |
| Phase 4: Connect OpenClaw | 1 hour | Phase 3 |
| Phase 5: Validation | 1-2 hours | Phase 4 |

**Total: ~1-2 days**
