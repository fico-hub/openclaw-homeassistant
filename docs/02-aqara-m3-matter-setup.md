# Aqara M3 Hub - Matter Bridge Setup

## Overview

Connect Aqara M3 Hub to Home Assistant via Matter protocol, while keeping the existing HomeKit setup fully intact.

## Prerequisites

| Requirement | Minimum Version |
|-------------|----------------|
| M3 Hub firmware | v4.3.7+ |
| Aqara Home app | v5.1.4+ (v5.1.9+ recommended) |
| Home Assistant | 2025.2+ |
| Matter Server | Running and connected to HA |

## How It Works

The M3 Hub can simultaneously serve **two independent bridges**:

- **HomeKit bridge** → Apple Home / HomePod / Siri (your existing setup, untouched)
- **Matter bridge** → Home Assistant (new, parallel path)

These are completely independent. Adding Matter does NOT remove devices from HomeKit.

## Step 1: Expose Devices to Matter (Aqara Home App)

1. Open **Aqara Home** app
2. Navigate to the **Hub M3** device page
3. Find **"Third-Party Matter Ecosystems"** (or "Expose to Matter")
4. The app generates:
   - An **11-digit numeric pairing code**
   - A **QR code**
5. Save both — you'll need them for HA pairing

> Note: The pairing code is for the hub as a Matter bridge. All supported child devices will be exposed automatically.

## Step 2: Pair M3 in Home Assistant

**Recommended: Use the HA Companion App on iPhone/Android**

1. Open **HA Companion App**
2. Go to **Settings → Devices & Services**
3. Tap **Add Integration** → search **"Matter"**
4. Select **"Add Matter device"**
5. Choose **"No, it's new"**
6. Select **"More options..."** → **"Matter Accessory"**
7. Enter the **11-digit pairing code** (without hyphens)
8. Select **"Add to Home Assistant"**
9. Wait 1-2 minutes for commissioning

After pairing, the M3 appears as a bridge device, and all supported child devices appear as individual entities in HA.

## Supported Aqara Device Types via Matter

### Works Well
- Wall switches (on/off relay control) ✅
- No-neutral switches ✅
- Smart plugs / outlets ✅
- Door/window contact sensors ✅
- Motion sensors ✅
- Temperature/humidity sensors ✅
- Curtain controllers ✅
- Smart locks ✅

### Limitations
- Button press events (e.g., double-tap, long-press) may not be exposed
- Energy monitoring data from switches is typically lost
- Some complex multi-attribute sensors may lose data
- Pet feeders and TVOC sensors have no Matter device category

### For Wall Switch Control Specifically

Basic **on/off relay control works reliably** through Matter. This is sufficient for our use case (controlling lights via switches).

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Pairing code format error | Try entering digits without hyphens |
| Pairing hangs | Ensure phone is on same 2.4 GHz network as M3 and HA |
| Devices not showing after pairing | Check if device type is supported via Matter; try removing and re-adding Matter integration |
| Duplicate entities | Don't use both HomeKit Controller and Matter for the same M3 hub |
| Generic device names | Rename manually in HA: Settings → Devices |
| Thread network conflicts | Let M3 join existing HA Thread network |

## Important: Do NOT Use HomeKit Controller

**Do NOT add M3 to HA via the `homekit_controller` integration.** This would compete with Apple Home for the HomeKit bridge and could break your existing Siri/HomePod control.

**Only use Matter** to connect M3 to HA.

## References

- [Aqara Hub M3 FAQ](https://www.aqara.com/us/product/hub-m3-faq/)
- [Aqara Joins Works with Home Assistant](https://www.home-assistant.io/blog/2024/09/03/aqara-joins-works-with-home-assistant/)
- [HA Community - Aqara M3 Hub Thread](https://community.home-assistant.io/t/aqara-m3-hub/730085)
- [ChrisHansenTech - Aqara M3 Setup Guide](https://chrishansen.tech/posts/Aqara-M3-Hub/)
