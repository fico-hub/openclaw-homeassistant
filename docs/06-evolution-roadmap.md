# Evolution Roadmap: From Additional Layer to Central Hub

## Current State

```
HomePod / Siri → HomeKit → Aqara M3 → Switches → Lights
                           (Yeelight lights are on Aqara switches)
```

Two brands (Aqara + Yeelight), two apps, limited cross-brand automation.

## Phase 1: Additional Layer (Current Goal)

```
HomePod / Siri → HomeKit → Aqara M3 → Switches → Lights   (unchanged)
OpenClaw → HA → Matter → Aqara M3 → Switches → Lights     (new, parallel)
```

**What this achieves:**
- AI control via OpenClaw
- HA dashboard for unified device visibility
- Zero risk to existing setup
- Foundation for future migration

## Phase 2: Add Yeelight to HA

```
HomePod / Siri → HomeKit → Aqara M3 → Switches → Lights   (unchanged)
OpenClaw → HA ─┬─ Matter → Aqara M3 → Switches → Lights
               └─ LAN → Yeelight Lights (direct control)
```

**Steps:**
- Enable LAN Control in Yeelight App for each device
- Add Yeelight integration in HA (auto-discovery via mDNS)
- Now HA can control both switches AND lights directly

**Benefits:**
- HA sees everything: switches, lights, brightness, color temperature
- Can create HA automations that coordinate switches and lights
- Yeelight still works via HomeKit independently

## Phase 3: Migrate Automations to HA

**Steps:**
- Recreate HomeKit automations in HA
- HA automations are far more powerful: conditions, templates, time-based triggers, device state triggers, etc.
- Gradually disable HomeKit automations as HA equivalents are verified

**Benefits:**
- Single automation engine
- Cross-brand automations (e.g., "when Aqara motion sensor detects movement, set Yeelight brightness to 50%")
- Better logging and debugging

## Phase 4: HA as Central Hub (Full Migration)

```
HomePod / Siri → HA HomeKit Bridge → HA ─┬─ Matter → Aqara M3 → Switches
                                          └─ LAN → Yeelight Lights
OpenClaw → HA MCP Server ─────────────────┘
```

**Steps:**
- Enable HA HomeKit Bridge integration
- Expose all HA entities to Apple Home
- Remove devices from native HomeKit (Aqara app, Yeelight app)
- Siri now controls devices through HA's HomeKit Bridge

**Benefits:**
- Single source of truth for all devices
- One dashboard, one automation engine, one log
- Easy to add new brands (HA supports 2000+ integrations)
- Simplified troubleshooting
- Full device history and statistics

**Trade-off:**
- HA becomes a critical dependency (but it's on the same host as OpenClaw, so this is acceptable)

## Phase 5: Advanced Features (Future)

- **Voice control**: OpenClaw voice → HA control (via FoloToy or other voice devices)
- **Presence-based automation**: Auto-adjust lights based on room occupancy
- **Energy monitoring**: Track power consumption (if switches support it)
- **Scene management**: Create and activate complex scenes via AI
- **Multi-room coordination**: "Good night" → turn off all lights, lock doors, etc.
- **Add more devices**: Sensors, cameras, climate control, etc.

## Decision Points

| Milestone | Go/No-Go Criteria |
|-----------|-------------------|
| Phase 1 → 2 | HA has been stable for 2+ weeks |
| Phase 2 → 3 | All devices visible and controllable in HA |
| Phase 3 → 4 | All automations migrated and verified for 1+ week |
| Phase 4 → 5 | Full confidence in HA as central hub |
