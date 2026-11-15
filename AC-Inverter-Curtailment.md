# AC-Coupled Inverter Curtailment

[Configuration index](Configuration) · [Battery connections](Battery-System-Setup)

PowerSync can directly control a separate AC-coupled solar inverter to stop grid export during negative price periods — regardless of which battery system you have. This is useful when your solar inverter is a different brand from your battery, or when your battery system doesn't have its own export control.

## How It Works

PowerSync curtails AC-coupled solar when exporting would lose money or when negative import pricing makes grid import preferable. In practice this means curtailment can trigger when import price is below 0 c/kWh, or when the site is exporting and export earnings fall below the configured threshold (below 0 c/kWh by default). Export at exactly 0 c/kWh does not meet the default export-earnings trigger. When prices recover, the inverter is restored to full output.

Battery export curtailment and Sigenergy DC solar curtailment have separate opt-ins. Sigenergy DC curtailment requires Modbus write access. In Monitoring Mode, also enable **Allow curtailment control in Monitoring Mode** for automatic curtail and restore commands; ordinary automatic battery dispatch remains blocked. Manual/user-source calls on control-capable routes and owned-state recovery have separate rules; see [Curtailment](Curtailment).

**Load-Following Mode:** Most supported brands can track your real-time home load. Instead of shutting the inverter down to zero, the output limit is set to match your current consumption — solar keeps powering the house and charging the battery, only the grid export is blocked. A fast 30-second update timer re-applies the limit as your load changes throughout the day. If home load data is unavailable, the inverter falls back to zero export.

Some hardware paths are zero-export only: Sigenergy and AlphaESS rely on their inverter export-limit registers, and Enphase grid-profile fallback can only switch to a configured zero-export profile. Fronius GEN24 prefers an available native Export soft limit control from the Fronius Modbus companion integration. Otherwise, Fronius uses the inverter's preconfigured export limit unless Load-Following Mode is enabled in PowerSync.

**Restore SOC Threshold:** If curtailment is active but your battery level drops below this value (default 98%), the inverter is restored to full output so the battery can charge. Raise this if you want curtailment to hold longer; lower it if you want the battery to have more room before restoration kicks in.

## Setup

1. Go to **Settings > Devices & Services > PowerSync > Configure**
2. Select **Solar Curtailment** and enable AC inverter curtailment, or select **AC Inverter** if you are editing an existing inverter connection
3. Choose your inverter brand
4. Enter the brand-specific connection details (see below)
5. Set the **Restore SOC Threshold** (default 98%)

---

## Sungrow SG Series (String Inverters)

String inverters without an integrated battery. Use this for SG-series inverters paired with any battery system.

### Supported Models

SG2.5RS, SG3.0RS, SG3.6RS, SG4.0RS, SG5.0RS, SG6.0RS, SG7.0RS, SG8.0RS, SG10RS, SG12RS, SG15RS, SG17RS, SG20RS

### Prerequisites

- WiNet-S LAN/WiFi dongle installed and connected to your network
- Inverter reachable by IP on your local network

### Connection Settings

| Setting | Default |
|---------|---------|
| Host | Inverter IP address |
| Port | 502 |
| Slave ID | 1 |

> **Note:** If you also have a **Sungrow SH-series battery system**, PowerSync will warn you if the AC inverter and battery share the same IP, port, and slave ID — they must be configured separately.

---

## Fronius (Primo, Symo, Gen24/Tauro, Eco)

### Supported Models

| Model | Type |
|-------|------|
| Primo | Single-phase |
| Symo | Three-phase |
| Gen24 / Tauro | Hybrid-capable |
| Eco | Budget single-phase |

### Prerequisites

- Modbus TCP enabled on the inverter (Fronius Web UI > Communication > Modbus)
- Inverter reachable by IP

### Connection Settings

| Setting | Default |
|---------|---------|
| Host | Inverter IP address |
| Port | 502 |
| Slave ID | 1 |

### GEN24 native Export soft limit

From v2.12.1424, PowerSync prefers the Fronius Modbus companion integration’s **Export soft limit** number when it belongs to the configured solar inverter. With a Fronius Smart Meter, setting this site limit to 0 W lets the inverter follow household demand internally. This addresses setups where an AC output-limit setting is accepted but export continues.

The companion integration must already expose an available Export soft limit number in watts, using local technician Web API access. PowerSync matches the configured solar host to one companion entry and its registered control; it does not obtain credentials itself. The existing Modbus connection is still used to clear PowerSync’s AC output cap.

PowerSync saves the original soft limit before changing it and restores that exact value when curtailment ends. The saved value survives a reload or restart, and failed restores retain the value for retry. Disable separate export-limit automations while PowerSync owns this control. Accepted settings do not prove physical curtailment: status remains pending until fresh site readings show export at or below 100 W.

The native path takes precedence over the option below when available. If no native number is exposed, PowerSync keeps using its existing Modbus mode. If a native control becomes unavailable during a session, PowerSync retains its restore obligation rather than switching controls.

With simple mode, PowerSync releases an active limit when fresh telemetry shows
the battery discharging below the configured Restore SOC Threshold, no grid
export, and a nonnegative import price. This lets solar charge the battery when
the Fronius and battery zero-export controllers would otherwise leave solar
suppressed. Negative import prices and actual uneconomic export still take
priority. Missing telemetry leaves the existing limit in place.

### Fronius-Specific Option: Load-Following Mode

| Setting | Default | Description |
|---------|---------|-------------|
| Load-Following Mode | Off | Enable for direct power-limit control |

**Load-Following Mode off (default):** PowerSync disables power limiting entirely. The inverter falls back to whatever export limit is pre-configured in its settings. For zero export on this fallback path, the inverter's built-in soft export limit must be set to 0 W by your installer; this fallback does not change that value.

**Load-Following Mode on:** PowerSync writes a calculated power limit directly via Modbus. Rated capacity is auto-detected from the inverter. Use this mode if you don't have a 0 W export profile configured and want PowerSync to actively track home load.

---

## Huawei SUN2000

### Supported Models

| Series | Models |
|--------|--------|
| L1 (Single Phase) | SUN2000-2KTL-L1 through SUN2000-6KTL-L1 |
| M0/M1 (Three Phase) | SUN2000-3KTL-M0 through SUN2000-10KTL-M1 |
| M2 (Three Phase, Higher Power) | SUN2000-8KTL-M2 through SUN2000-20KTL-M2 |

### Prerequisites

- Huawei Smart Dongle (WiFi or LAN) installed on the inverter
- Smart Dongle connected to your local network and reachable by IP

### Connection Settings

| Setting | Default |
|---------|---------|
| Host | Smart Dongle IP address |
| Port | 502 (some firmware uses 6607) |
| Slave ID | 1 |

---

## Enphase through Envoy Installer

If you already use [Enphase Envoy Installer](https://github.com/vincentwolsink/home_assistant_enphase_envoy_installer), PowerSync can use its DPEL controls without a separate gateway login. Install and configure that integration first with the Enphase account permissions required to expose working DPEL controls. Keep the existing **Enphase** brand selection for PowerSync's direct gateway connection.

In **PowerSync > Configure > AC Inverter**, select **Enphase (Envoy Installer integration)**. Enter the **Inverter entity prefix**: for `number.envoy_123456789012_dpel_limit`, enter `envoy_123456789012`. The gateway's DPEL switch (normally `switch.envoy_123456789012_dpel`) and mode select must be enabled and available on the same Envoy device. PowerSync resolves their registered identities, including renamed switches and selects. The limit must report watts. This connection does not need a host, port, or PowerSync-stored Enphase credentials.

Choose one of the two modes shown in the model selector:

| Mode | What PowerSync requests |
| --- | --- |
| **Native zero-export load following** (default) | DPEL **Export**, **0 W**, enabled. The Envoy follows local demand using its own metering; it can continue producing for the house and battery. PowerSync does not repeatedly rewrite a home-load target. |
| **Production limit follows site load** | DPEL **Production**, enabled, with an output cap in watts based on PowerSync's available site-load and battery-charge readings. PowerSync refreshes the cap as demand changes; missing demand prevents a new cap. |

The manual `power_sync.curtail_inverter` action with `mode: shutdown` requests **Production, 0 W**. Export at 0 W is a grid-export limit and does not stop all solar production. The separate **Stop Solar When Import Is Negative** feature still needs its own supported PV-production control; this bridge does not automatically provide that feature.

PowerSync saves the prior DPEL mode, watt limit, and enabled state before changing them, and restores those values when curtailment ends, including after a restart. An interrupted command keeps its recovery record until restoration is confirmed by entity readback. If another automation or person changes the controlled DPEL values, PowerSync refuses to overwrite them. Turn off automations that control these same entities before handing DPEL control to PowerSync.

The bridge checks entity readback after writes. Confirm the physical result using contemporaneous solar and grid power; an accepted service call or a DPEL setting alone is not physical proof. Each command targets the selected Envoy entities rather than the integration's global DPEL services.

---

## Enphase (IQ Gateway / Envoy)

Curtailment controls export at the microinverter level via the IQ Gateway's local interface.

### Supported Gateway Models

Envoy (Legacy), Envoy-S, Envoy-S Metered, IQ Gateway, IQ Gateway Metered

### Prerequisites

- IQ Gateway reachable by IP on your local network
- For firmware 7.x+: a JWT token is required (see below)

### Connection Settings

| Setting | Default | Required |
|---------|---------|----------|
| Host | IQ Gateway IP address | Yes |
| Port | 443 | Yes |
| JWT Token | — | Optional (auto-refreshed if credentials provided) |
| Enlighten Username | — | Optional — for automatic token refresh |
| Enlighten Password | — | Optional — for automatic token refresh |
| Gateway Serial Number | — | Optional — auto-detected |
| Normal Grid Profile Name | — | Optional — grid profile fallback |
| Zero Export Grid Profile Name | — | Optional — grid profile fallback |
| Installer Access | Off | Optional |

### Authentication

Firmware 7.x+ requires a JWT token. You have two options:

1. **Automatic (recommended):** Enter your Enlighten email and password. PowerSync fetches and refreshes the token automatically every ~11 hours.
2. **Manual:** Paste a pre-generated JWT token directly. You'll need to refresh it manually when it expires.

### Grid Profile Fallback (Optional)

If your gateway doesn't support the export limit feature (some older firmware or region configurations), PowerSync can switch between named grid profiles to enforce zero export. Enter the exact profile names as they appear in your Enlighten/installer app. Leave blank to use the export limit feature only.

Enable **Installer Access** if your account has installer-level permissions — this unlocks grid profile switching for accounts with elevated access.

---

## GoodWe (Hybrid Models)

### Supported Models

ET, EH, BT, BH, ES, EM series

> **Note:** DT, D-NS, and other grid-only (non-hybrid) models do not support export limiting.

### Prerequisites

- GoodWe WiFi or LAN dongle connected to your network
- Inverter reachable by IP

### Connection Settings

| Setting | Default |
|---------|---------|
| Host | Inverter IP address |
| Port | 502 |
| Slave ID | 247 |

> **Note:** GoodWe's default Slave ID is **247**, not 1. Don't change this unless you've explicitly reconfigured the inverter.

---

## Zeversolar

Curtailment via the inverter's built-in HTTP interface — no special adapter required.

### Supported Models

TLC5000, TLC6000, TLC8000, TLC10000, Zeversolair Mini 3000, Zeversolair TL3000

### Prerequisites

- Inverter connected to your network via its built-in WiFi or Ethernet
- Inverter reachable by IP on your local network (no authentication required)

### Connection Settings

| Setting | Default |
|---------|---------|
| Host | Inverter IP address |
| Port | 80 |

---

## Solax

Curtailment via direct local connection or HA entity fallback using the [homeassistant-solax-modbus](https://github.com/wills106/homeassistant-solax-modbus) integration.

### Prerequisites

- Inverter reachable by IP on your local network, **or** the homeassistant-solax-modbus integration already installed

### Connection Settings

| Setting | Default |
|---------|---------|
| Host | Inverter IP address |
| Port | 502 |
| Slave ID | 1 |

---

## SolarEdge

Curtailment via SolarEdge Modbus TCP / SunSpec active-power control, with optional HA entity fallback for installs already using a SolarEdge Modbus integration.

### Prerequisites

- Modbus TCP enabled on the SolarEdge inverter, gateway, or Modbus leader
- Inverter-side active-power control enabled in SetApp or the LCD menu
- Inverter reachable by IP, or an HA entity prefix that exposes an active power limit number such as `number.solaredge_active_power_limit`

### Connection Settings

| Setting | Default |
|---------|---------|
| Host | SolarEdge inverter or Modbus leader IP address |
| Port | 502 |
| Slave ID | 1 |
| Rated AC power | 5000 W |
| HA entity prefix fallback | Optional |

PowerSync writes SolarEdge active power as a percentage. During curtailment it sets the active power limit to 0%; when export value recovers it restores the limit to 100%. Rated AC power is used to convert load-following requests into SolarEdge's percentage-based limit.

> **Note:** Some SolarEdge firmware or grid profiles reject third-party power-control writes. If the connection test fails, verify Modbus TCP, active-power control permissions, firmware support, and installer/grid profile settings.

---

## Sigenergy (AC-Coupled Solar Port)

Curtailment via the grid export limit. Use this when a third-party AC-coupled inverter is connected to your Sigenergy system's Smart Port.

### Prerequisites

- Sigenergy system with local Modbus access enabled (configured by installer)
- System reachable by IP

### Connection Settings

| Setting | Default |
|---------|---------|
| Host | Sigenergy system IP address |
| Port | 502 |
| Slave ID | 247 |

> **Note:** In this mode, curtailment sets zero export. Load-following is not supported — solar continues powering the house and charging the battery, only grid export is blocked.

---

## AlphaESS

Curtailment uses the same local connection as the battery system setup and writes the AlphaESS export-limit register. It is zero-export control, not dynamic load following.

### Prerequisites

- AlphaESS inverter connected via Ethernet and reachable by IP
- Local control enabled on the inverter (usually default)

### Connection Settings

| Setting | Default |
|---------|---------|
| Host | Inverter IP address |
| Port | 502 |
| Slave ID | 85 |

> AlphaESS uses Slave ID **85** by factory default — not 1 or 247 like most other brands.

---

## FoxESS (AC-Coupled)

Use this when FoxESS is configured as a standalone AC-coupled inverter rather than as the primary battery system. If FoxESS is already your battery system, DC curtailment is handled automatically — you don't need to configure AC curtailment separately.

### Supported Models

H1, H3, H3-Pro, H3-Smart, KH

### Prerequisites

- FoxESS inverter connected to your network
  - H3-Smart / H3-Pro: connects directly via built-in WiFi (no adapter needed)
  - H1 / H3 / KH: requires an external WiFi adapter (look for "espressif" on your network)
- Inverter reachable by IP

### Connection Settings

| Setting | Default |
|---------|---------|
| Host | Inverter IP address |
| Port | 502 |
| Slave ID | 247 |

## Field reference

The tables use the current form labels and help text. They list the conditional field union: a field can be hidden for a different battery, provider, route or available integration. The instructions above explain those conditions. Existing saved/discovered values take precedence over fresh fallbacks. Rate units follow the provider; check the displayed currency/energy unit.

### AC-coupled inverter brand — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Inverter brand | The brand of your AC-coupled solar inverter. PowerSync uses brand-specific protocols for shutdown commands. | Saved/detected value or the form’s shown fallback |

### Selected-brand inverter configuration — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Restore SOC threshold (%) | Restore inverter when battery drops below this %. Ensures battery stays topped up before evening peak. Default: 98%. | 50–100 %; step 1 |
| Inverter model | Use the value or available choice shown in this form; existing saved/detected values take precedence. | Saved/detected value or the form’s shown fallback |
| GoodWe entity prefix | Prefix used by GoodWe Experimental entities. For sensor.goodwe_pv_power, enter goodwe. | Saved/detected value or the form’s shown fallback |
| IP address / hostname | Local IP address of your inverter or gateway. | Saved/detected value or the form’s shown fallback |
| Port | 502 for Modbus (Sungrow, Fronius, GoodWe, Huawei), 443 for Enphase. | 1–65535; step 1 |
| Modbus slave ID | Usually 1. GoodWe uses 247 by default. | 1–247; step 1 |
| JWT token (manual) | Optional if using Enlighten credentials. Manual tokens expire in 12 hours for installer accounts. | Saved/detected value or the form’s shown fallback |
| Enlighten email | Your Enlighten account email for automatic JWT token refresh (recommended). | Saved/detected value or the form’s shown fallback |
| Enlighten password | Your Enlighten account password. | Saved/detected value or the form’s shown fallback |
| Envoy serial (optional) | Leave blank to auto-detect from IQ Gateway. | Saved/detected value or the form’s shown fallback |
| Normal grid profile name | Full name of your normal grid profile. Example: 'AS/NZS 4777.2:2020 Australia A'. | Saved/detected value or the form’s shown fallback |
| Zero export grid profile name | Full name of a zero-export grid profile if available (for fallback curtailment). | Saved/detected value or the form’s shown fallback |
| Use installer account | Enable if using an installer Enlighten account. Required for grid profile switching. | Saved/detected value or the form’s shown fallback |
| Enable load following mode | Enable if you do NOT have a 0W export limit. Uses calculated power limits based on home load. Leave off if you have a 0W export profile (most users). | Saved/detected value or the form’s shown fallback |

## Negative retail import prices

The optional [negative import solar policy](Negative-Import-Solar) stops PV generation rather than only limiting grid export. It supports native production controls where available and explicitly selected PV-production entities for any brand. It is off by default and includes exact-setting recovery and separate physical confirmation.
