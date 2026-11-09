# SAJ H2 / HS2

[Battery connections](Battery-System-Setup) · [Connection methods and sensors](Connection-Methods) · [Configuration index](Configuration)

Choose the battery during initial setup. Later, use **Settings > Devices & Services > PowerSync > Configure > Battery connection method & sensors** to choose its telemetry/control route. Edit connection details under **Configure > SAJ H2 connection**.

## Connection choices

| Connection method | What this route provides |
| --- | --- |
| SAJ H2 Modbus integration | Uses the selected companion integration. Required control entities must be present and writable; telemetry alone is insufficient. |

Select one route for PowerSync. A second integration using the same device connection can cause conflicts; the companion-integration route is appropriate when that integration should own communications. See [source discovery and switching](Connection-Methods).

Full support for SAJ H2 and HS2 hybrid inverter-battery systems. PowerSync connects via the [SAJ H2 Modbus](https://github.com/stanus74/home-assistant-saj-h2-modbus) integration as a companion — that integration handles the Modbus connection, and PowerSync bridges through it for real-time telemetry and battery control.

### Prerequisites

- The **SAJ H2 Modbus integration** installed in Home Assistant via HACS (search "SAJ H2"). This integration creates the HA entities PowerSync reads and writes.
- Your SAJ H2/HS2 inverter paired and online in the SAJ H2 Modbus integration before adding PowerSync.

> **No extra credentials needed in PowerSync.** All Modbus authentication is handled by the SAJ H2 Modbus integration. PowerSync reads and controls its entities.

### Supported Models

SAJ H2 and HS2 series hybrid inverters are supported. Both single-phase and three-phase variants work, subject to the entities the upstream SAJ H2 Modbus integration provides.

### Features

- **Smart Optimization** — PowerSync's built-in LP optimizer runs full charge/discharge scheduling based on price forecasts, solar generation, and home load.
- **Force Charge / Discharge** — Charges from grid or discharges to grid on demand. Power level is set proportionally using the inverter's own rated maximum.
- **AEMO Spike Export** — Uses the shared [spike-response settings](Provider-AEMO-VPP) when enabled and permitted on this writable route. PowerSync requests discharge and attempts owned-state recovery; configuration or a notification is not physical export proof.
- **Live Telemetry** — Solar, grid, battery, and load power; battery state of charge; battery temperature; daily energy totals.

### SAJ H2 Setup

1. Install the **SAJ H2 Modbus integration** from HACS and complete device pairing.
2. Add the **PowerSync integration** and select **SAJ H2/HS2** as your battery system.
3. PowerSync will auto-select the SAJ entry if only one exists, or show a picker if you have multiple.
4. Enter your **battery capacity (kWh)** — used by the LP optimizer for scheduling accuracy. Default is 10 kWh.
5. PowerSync validates that all required entities exist and setup completes.

### Battery Capacity

Setting the correct battery capacity helps the LP optimizer make accurate scheduling decisions. Find the rated capacity in your inverter's datasheet or the SAJ app. If you're unsure, leave the default (10 kWh) — the optimizer will still work, just with a less precise model.

### How Control Works

PowerSync controls the SAJ H2 using the number, text and switch entities exposed by the SAJ H2 Modbus integration. Force charge and discharge use **TOU mode**, with PowerSync owning slot 7:

| Action | Entities used |
|--------|---------------|
| Force charge | Charge slot 7 schedule, power at 100%, charge-enable bit 6, AppMode=1 |
| Force discharge | Discharge slot 7 schedule, requested percentage of configured rated AC power, discharge-enable bit 6, AppMode=1 |
| Hold / idle | Passive battery charge and discharge setpoints at zero, passive charge control enabled |
| Restore normal | Owned slot 7 bits cleared, cached opposing schedule restored, passive controls disabled and AppMode=0 (Self-Use) |

TOU slot power inputs use ordinary percentages (0–100). They must not be multiplied by ten. Set the inverter's rated AC power correctly in PowerSync so requested discharge watts can be converted to a percentage.

### SAJ Modbus 3.1.3 power-setting sensors

PowerSync v2.12.1667 supports the new unitless power-setting sensors (`500` = 50%) and the older percentage sensors. PowerSync's own limits require no manual scaling change. Personal automations or dashboards that read the eight changed upstream sensors directly still need their thresholds adjusted. See [power-setting formats and update steps](SAJ#power-setting-sensors-in-saj-modbus-313).

### Known Limitations

- No W-level power setpoints in absolute terms — power is set as a fraction of inverter-rated maximum.
- No backup reserve control (`set_backup_reserve` is a no-op).
- No DC solar curtailment support.
- Requires the SAJ H2 Modbus integration to be installed, running, and connected to the inverter. If the Modbus connection drops, entities become unavailable and PowerSync falls back to last-known data.

### Status

SAJ H2 support is available in the current release. Report issues on [Discord](https://discord.gg/eaWDWxEWE3).

---

## Check the result

After saving connection changes, allow the integration reload to complete. Check fresh battery SOC, grid/solar/battery power and home-load readings for the selected site. Compare signs and totals with the vendor/upstream readings. Planning sensors can update on a monitoring route; that does not establish dispatch capability. Verify any permitted control separately using readback and measured power.

## Field reference

The tables use the current form labels and help text. They list the conditional field union: a field can be hidden for a different battery, provider, route or available integration. The instructions above explain those conditions. Existing saved/discovered values take precedence over fresh fallbacks. Rate units follow the provider; check the displayed currency/energy unit.

### SAJ H2 connection — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Battery capacity | Usable battery capacity in kWh. Used by the LP optimizer. | Fallback 10.0; 1–100 kWh; step 0.1 |
| Inverter rated AC power | Inverter AC rated power in kW. Read off the model number — e.g. HS2-10K-T2-5 → 10. Used to convert the LP's requested watts into the SAJ register encoding (% × 10 of rated). | Fallback 10.0; 1–50 kW; step 0.5 |
| SAJ H2 integration | The saj_h2_modbus integration entry to read sensors and send passive charge/discharge commands through. | Saved/detected value or the form’s shown fallback |

### SAJ H2 connection — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| SAJ H2 integration | The saj_h2_modbus integration entry to read sensors and send passive charge/discharge commands through. | Saved/detected value or the form’s shown fallback |
| Battery capacity | Usable battery capacity in kWh. Used by the LP optimizer. | 1–100 kWh; step 0.1 |
| Inverter rated AC power | Inverter AC rated power in kW. Read off the model number — e.g. HS2-10K-T2-5 → 10. Used to convert the LP's requested watts into the SAJ register encoding (% × 10 of rated). | 1–50 kW; step 0.5 |
