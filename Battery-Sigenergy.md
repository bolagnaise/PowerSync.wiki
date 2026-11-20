# Sigenergy

Choose your route in [Battery connection method & sensors](Connection-Methods). Edit connection details under **Configure > Sigenergy connection**.

## Connection choices

| Connection method | What this route provides |
| --- | --- |
| PowerSync direct Modbus | Direct device connection. Operations depend on the supported model, firmware and enabled write permissions. |
| Sigenergy Local Modbus integration — monitoring only | Monitoring and planning only; this route does not enable battery dispatch. |

### Features

Direct Modbus provides live data and supported battery and DC curtailment controls. The controls for grid export, charge rate and discharge rate save persistent caps. PowerSync applies them to its plan and restores them after temporary modes. Returning to native/VPP control restores the inverter-rated charge and discharge limits.

### Connection Requirements

For the direct route, complete the Sigenergy cloud sign-in and station selection presented by setup. Cloud access is used for tariff sync. Local Modbus supplies real-time readings and direct controls, including DC curtailment. Have your installer confirm that local Modbus is enabled. If an AC charger is already using Modbus unit 1, confirm the inverter’s separate unit ID.

### Getting Cloud API Credentials

| Credential | Description | Where to Find |
|------------|-------------|---------------|
| **Email** | Your Sigenergy account email | Your login email |
| **Password** | Your Sigenergy account password | Your normal password |
| **Device ID** | Optional — usually not needed | Leave blank |
| **Station ID** | Your Sigenergy station identifier | SigenAI app or browser dev tools |

**Device ID (optional):**

Leave this field blank — Sigenergy no longer requires a Device ID for authentication. If authentication fails without it, you can find it by:

1. Go to https://app-aus.sigencloud.com/#/accounts/login in your browser (don't log in yet)
2. Open Developer Tools (F12) > **Network** tab > filter by **Fetch/XHR** > check "Preserve log"
3. Log in normally
4. Find the `token` POST request > **Payload** tab > look for **userDeviceId** (13 digits)

**Getting Station ID:**
- Ask SigenAI in the Sigenergy app: "Tell me my SN code"
- Or find it in the browser dev tools network requests

<a id="force-chargedischarge-v250"></a>

### Force charge and discharge

With direct control available, PowerSync can request charging or discharging and restore self-consumption. It saves and restores the backup reserve it changes for the force window.

### Sigenergy Configuration

1. In initial setup, choose your electricity provider first
2. Select **Sigenergy** as your battery system
3. Select your optimization provider
4. Enter Cloud credentials (email, password)
5. Select your station from the list
6. Enter your inverter's **IP address**
7. After setup, use **Configure > Solar Curtailment** if you want Sigenergy DC curtailment or AC inverter curtailment

When DC curtailment is active, the inverter's effective export limit temporarily becomes `0 kW`, while the Export Limit control continues to show the configured non-curtailed cap. PowerSync restores that cap when the uneconomic-export window ends.

## Check the result

Check fresh readings for the selected station and route. During DC curtailment, compare the effective export-limit readback and measured grid flow with the saved site cap. See [connection verification](Connection-Methods#verify-the-connection).

## Planned export and measured power

The optimizer's export power is the planned battery contribution. Sigenergy uses
a separate whole-site export ceiling, so total grid export can be higher when
solar is available, and actual battery power can change with solar and house
loads. With solar present, PowerSync preserves PV-first operation rather than
requiring battery output to match every planned watt. A small export that meets its requested power can continue below 500 W. Output that falls short can trigger a refresh.

## Field reference

### Sigenergy Cloud login — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Email address | Your Sigenergy Cloud account email address. | Saved/detected value or the form’s shown fallback |
| Password | Plain-text password (recommended). Encoded automatically. | Saved/detected value or the form’s shown fallback |
| Device ID (optional) | Optional 13-digit userDeviceId. Leave blank for modern accounts, including EU accounts that only show user_id, stationId, or stationCode. | Fallback blank (see retention/clear rules) |
| Cloud region | Select the Sigen Cloud data centre for your account. Europe uses the EU endpoint. | Fallback aus |
| Pre-encoded password (advanced) | Pre-encoded password from the Sigenergy API. Leave blank unless you know what this is. | Saved/detected value or the form’s shown fallback |

### Sigenergy station — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Station ID | To find your Station ID, ask SigenAI 'Tell me my SN code' in the Sigenergy app. | Saved/detected value or the form’s shown fallback |

### Sigenergy Modbus connection — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Inverter IP address | Local IP address of your Sigenergy inverter or gateway (e.g. 192.168.1.100). | Saved/detected value or the form’s shown fallback |
| Modbus port | Default Modbus TCP port is 502. Only change if customised. | Fallback 502; 1–65535; step 1 |
| Modbus slave ID | Default is 247. PowerSync auto-detects the correct registers. | Fallback 247; 0–247; step 1 |

### Sigenergy connection — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Inverter IP address | Local IP address of your Sigenergy inverter or gateway (e.g. 192.168.1.100). | Saved/detected value or the form’s shown fallback |
| Modbus port | Default Modbus TCP port is 502. Only change if customised. | 1–65535; step 1 |
| Modbus slave ID | Default is 247. PowerSync auto-detects the correct registers. | 0–247; step 1 |
| Enable DC solar curtailment | Reduce DC solar output when export earnings drop below the configured threshold (negative earnings by default). This is independent of battery export curtailment and requires Modbus write access; Monitoring Mode also requires curtailment-control permission. | Saved/detected value or the form’s shown fallback |
| Grid export limit (kW) | Your DNSP grid export limit in kW. Leave blank to auto-detect from inverter registers. Prevents PowerSync from ever exceeding your grid connection allowance. | 0–100 kW; step 0.1 |
| Email address | Your Sigenergy Cloud account email address. | Saved/detected value or the form’s shown fallback |
| Password | Plain-text password (recommended). Encoded automatically. | Saved/detected value or the form’s shown fallback |
| Pre-encoded password (advanced) | Pre-encoded password from the Sigenergy API. Leave blank unless you know what this is. | Saved/detected value or the form’s shown fallback |
| Device ID (optional) | Optional 13-digit userDeviceId. Leave blank for modern accounts, including EU accounts that only show user_id, stationId, or stationCode. | Saved/detected value or the form’s shown fallback |
| Cloud region | Select the Sigen Cloud data centre for your account. Europe uses the EU endpoint. | Saved/detected value or the form’s shown fallback |
| Station ID | To find your Station ID, ask SigenAI 'Tell me my SN code' in the Sigenergy app. | Saved/detected value or the form’s shown fallback |
