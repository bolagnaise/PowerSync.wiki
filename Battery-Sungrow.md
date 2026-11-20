# Sungrow SH-series

Choose your route in [Battery connection method & sensors](Connection-Methods). Edit connection details under **Configure > Sungrow Modbus connection**.

## Connection choices

| Connection method | What this route provides |
| --- | --- |
| PowerSync direct inverter Modbus | Direct device connection. Operations depend on the supported model, firmware and enabled write permissions. |
| iHomeManager forwarding — monitoring only | Monitoring and planning only; this route does not enable battery dispatch. |
| iHomeManager battery control + inverter telemetry | Native battery charge/discharge with separate SH inverter telemetry. |
| Home Assistant Sungrow entities — monitoring only | Monitoring and planning only; this route does not enable battery dispatch. |

### Features
- **Direct Local Control** — All control via your local network
- **Force Charge/Discharge** — Manual or automatic battery control
- **Rate Limiting** — Set maximum charge and discharge rates (kW)
- **Export Limit Control** — Limit grid export power
- **Backup Reserve** — Configure minimum state of charge for backup power
- **Battery Health Monitoring** — Read state of health directly from the battery
- [AEMO spike response](Provider-AEMO-VPP) on a supported writable route, subject to the selected plan and control permissions

### Supported Models

| Series | Type | Battery Control |
|--------|------|-----------------|
| **SH-series** | Hybrid Inverter | Full support |
| **SG-series** | String Inverter | AC curtailment only (no battery) |

### Connection Settings

| Setting | Default |
|---------|---------|
| Port | 502 |
| Slave ID | 1 |

### iHomeManager / WiNet-S telemetry-only connection

Choose **Sungrow iHomeManager (telemetry only)** when the Sungrow gateway forwards
read-only Modbus telemetry instead of exposing a direct inverter control
connection. Use the gateway's plaintext forwarding port, normally **503** or
**504**.

This connection type is deliberately monitoring-only:

- PowerSync reads solar, battery, grid, load, SOC, and health telemetry.
- Monitoring Mode is permanently enabled for the connection.
- Force modes, reserve changes, rate limits, export limits, and optimizer
  hardware writes are blocked.
- Switching an existing direct-control setup to iHomeManager restores normal
  inverter operation before the connection is saved.

Use the normal direct Modbus connection on port 502 when PowerSync should control
the Sungrow battery.

### Native iHomeManager battery control

Choose **iHomeManager battery control + inverter telemetry**. Enter the inverter/
WiNet-S telemetry address, port (normally 502) and unit, then the separate
**iHomeManager control IP address** and plaintext port **503 or 504**. Native unit
247 is selected automatically. The same host may use different ports; the same
TCP endpoint cannot serve both connections. Setup checks both using reads only
and requires native protocol V1.0.2, independently of the firmware string.

If setup cannot read an endpoint, it identifies either the **inverter telemetry**
connection or the **iHomeManager control** connection. Check the address, port,
and unit for that endpoint, and whether another Modbus client is using it. The
iHomeManager control port must have SSL off. These local connection errors do
not establish a problem with internet or provider-portal access.

The new connection starts in **Monitoring Mode**. Disable Sungrow AI/VPP or other
battery controllers before turning Monitoring Mode off. Select the native control profile explicitly when moving from the read-only forwarding route.

Manual and optimiser charge/discharge targets describe battery watts, bounded
by live SOC and power guards. They do not guarantee grid export. The existing
inverter power/PV readings must remain complete and fresh. Native Idle holds,
reserve/rate-limit writes, spread export and battery solar curtailment are
unsupported; **No Idle** is effective, so Idle slots use self-consumption.
Hardware reserves and export limits are retained. A heartbeat governs the
session, and loss of heartbeat returns iHomeManager to self-consumption. Native
AC22E-01 charger control is separate.

### Dual Inverter Setup (Optional)

The current setup selects one battery control route. Saving the connection removes retired dual-inverter settings. Back up the configuration before migrating an older multi-inverter setup.

For an installation already using multiple inverter controllers, establish the actual telemetry and hardware owner for each device before changing the PowerSync route. Use the supported direct or companion monitoring path for the selected system, or the [custom external-controller route](Battery-Custom-Controller) when your existing controller must retain ownership. These choices do not promise combined multi-inverter dispatch. Keep a configuration backup before migrating an older setup.

## Check the result

Check live readings for the chosen inverter. On the native iHomeManager control route, check both the control connection and the separate inverter telemetry before relying on dispatch. See [connection verification](Connection-Methods#verify-the-connection).

## Field reference

### Sungrow Modbus connection — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Connection type | Choose direct inverter control, monitoring-only forwarding, or native iHomeManager battery control with separate inverter telemetry. Native control supports charge/discharge and self-consumption; Idle holds, reserve writes and spread export are unavailable. | Saved/detected value or the form’s shown fallback |
| Inverter IP address | Local IP of your Sungrow inverter, WiNet-S dongle, or iHomeManager. | Saved/detected value or the form’s shown fallback |
| Modbus port | Direct Modbus normally uses 502. For iHomeManager, enable a non-SSL forwarding channel on port 503 or 504 and enter that port. | Fallback 502; 1–65535; step 1 |
| Modbus slave ID | Inverter telemetry unit; native iHomeManager control always uses unit 247 separately. | Fallback 1; native telemetry units 1–246 |
| iHomeManager control IP address (native control only) | Explicit native control address, separate from the inverter telemetry TCP endpoint. | Required for native control |
| iHomeManager plaintext control port | Configured non-SSL port; fixed unit 247. | Fallback 503; 503 or 504 |

### Sungrow Modbus connection — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Connection type | Choose direct inverter control, monitoring-only forwarding, or native iHomeManager battery control with separate inverter telemetry. Native control supports charge/discharge and self-consumption; Idle holds, reserve writes and spread export are unavailable. | Saved/detected value or the form’s shown fallback |
| Inverter IP address | Local IP of your Sungrow inverter, WiNet-S dongle, or iHomeManager. | Saved/detected value or the form’s shown fallback |
| Modbus port | Direct Modbus normally uses 502. For iHomeManager, enable a non-SSL forwarding channel on port 503 or 504 and enter that port. | 1–65535; step 1 |
| Modbus slave ID | Inverter telemetry unit; native iHomeManager control always uses unit 247 separately. | Native telemetry units 1–246 |
| iHomeManager control IP address (native control only) | Explicit native control address, separate from the inverter telemetry TCP endpoint. | Required for native control |
| iHomeManager plaintext control port | Configured non-SSL port; fixed unit 247. | Fallback 503; 503 or 504 |

### Provider and Sungrow connection — conditional options

When the combined provider/connection options form is used, it saves the same
native/inverter endpoints before continuing to the provider settings. Native
connection checks and Monitoring Mode defaults are the same as above.

| Field | Meaning / input |
| --- | --- |
| Electricity provider | Pricing provider for the selected site. |
| Connection type | Direct inverter control, monitoring-only forwarding, or native iHomeManager battery control with separate inverter telemetry. |
| Inverter IP address | Inverter/WiNet-S telemetry endpoint for native control. |
| Modbus port | Inverter telemetry port, normally 502. |
| Modbus slave ID | Inverter telemetry unit, normally 1; native mode accepts units 1–246. |
| iHomeManager control IP address (native control only) | Separate explicit native control address. |
| iHomeManager plaintext control port | Configured non-SSL port 503 or 504; native unit 247 is fixed. |
