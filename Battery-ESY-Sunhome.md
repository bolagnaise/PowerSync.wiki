# ESY Sunhome

Choose your route in [Battery connection method & sensors](Connection-Methods). Edit connection details under **Configure > ESY Sunhome connection**.

## Connection choices

| Connection method | What this route provides |
| --- | --- |
| ESY Sunhome integration | Uses the selected companion integration. Required control entities must be present and writable; telemetry alone is insufficient. |

Use the [ESY Sunhome integration](https://github.com/branko-lazarevic/esysunhome) to connect an HM-series system. The companion handles ESY cloud sign-in and exposes telemetry and the native operating modes PowerSync can request.

<a id="prerequisites"></a>

### Features

| PowerSync action | ESY mode |
| --- | --- |
| Force charge | Emergency Mode |
| Force discharge | Electricity Sell Mode |
| Restore normal / Idle / Self-consumption | Regular Mode |

On a writable route, these modes are available to manual controls and Smart Optimization. The battery firmware chooses the power. This route exposes no watt setpoint, backup reserve write or DC curtailment. [AEMO spike response](Provider-AEMO-VPP) and [Saving Sessions](Provider-Octopus#saving-sessions) depend on the selected pricing setup.

### ESY Sunhome Setup

1. Install the **ESY Sunhome integration** from HACS and complete device pairing.
2. Add the **PowerSync integration** and select **ESY Sunhome** as your battery system.
3. PowerSync will auto-select the ESY entry if only one exists, or show a picker if you have multiple.
4. Setup completes automatically — no IP address or API key required in PowerSync.

### Extra Sensors

In addition to the standard PowerSync energy sensors, ESY Sunhome users get:

| Sensor | Description |
|--------|-------------|
| Inverter Temperature | Inverter heat sink temperature (°C) |
| Battery Status | Operating state text from firmware (e.g. "Charging", "Discharging") |
| Battery Health (SOH) | State of health percentage reported by the BMS |

### Reconfiguring the ESY Entry

If you re-add or replace your ESY Sunhome integration entry, go to **Settings > Devices & Services > PowerSync > Configure > ESY Sunhome connection** to re-bind PowerSync to the new entry.

### Known Limitations

An ESY cloud outage can make upstream entities unavailable. Verify fresh readings in the ESY entry after the cloud connection recovers.

<a id="status"></a>

## Check the result

Check fresh readings in the ESY integration. For a supervised command, compare the native mode shown there with measured battery power. See [connection verification](Connection-Methods#verify-the-connection).

## Field reference

### ESY Sunhome connection — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| ESY Sunhome integration | The ESY Sunhome integration entry to read sensors and send mode commands through. Install it via HACS if it does not appear here. | Saved/detected value or the form’s shown fallback |

### ESY Sunhome connection — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| ESY Sunhome integration | The ESY Sunhome integration entry to read sensors and send mode commands through. Install it via HACS if it does not appear here. | Saved/detected value or the form’s shown fallback |
