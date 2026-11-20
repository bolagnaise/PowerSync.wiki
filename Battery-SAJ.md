# SAJ H2 / HS2

Choose your route in [Battery connection method & sensors](Connection-Methods). Edit connection details under **Configure > SAJ H2 connection**.

## Connection choices

| Connection method | What this route provides |
| --- | --- |
| SAJ H2 Modbus integration | Uses the selected companion integration. Required control entities must be present and writable; telemetry alone is insufficient. |

The [SAJ H2 Modbus integration](https://github.com/stanus74/home-assistant-saj-h2-modbus) owns the connection to the inverter. PowerSync uses the selected entry’s telemetry and control entities.

### Prerequisites

Pair the inverter in SAJ H2 Modbus and confirm that its entities are online.

### Supported Models

H2 and HS2 single-phase and three-phase models can use this route when the upstream integration exposes the required entities.

<a id="features"></a>

### SAJ H2 Setup

1. Install the **SAJ H2 Modbus integration** from HACS and complete device pairing.
2. Add the **PowerSync integration** and select **SAJ H2/HS2** as your battery system.
3. PowerSync will auto-select the SAJ entry if only one exists, or show a picker if you have multiple.
4. Enter your **battery capacity (kWh)** — used by the LP optimizer for scheduling accuracy. Default is 10 kWh.
5. PowerSync validates that all required entities exist and setup completes.

### Battery Capacity

Use the usable battery capacity from the system documentation or SAJ app. PowerSync uses it to convert SOC to energy for planning.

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

PowerSync reads both raw and percentage power-setting formats. If an automation reads the upstream sensors directly, see [SAJ Modbus power-setting formats](SAJ#power-setting-sensors-in-saj-modbus-313) before updating it.

### Known Limitations

- No backup reserve control (`set_backup_reserve` is a no-op).
- No DC solar curtailment support.
- Requires the SAJ H2 Modbus integration to be installed, running, and connected to the inverter. If the Modbus connection drops, entities become unavailable and PowerSync falls back to last-known data.

<a id="status"></a>

## Check the result

Ensure the expected SAJ entities are available, then check the inverter mode and battery power during a supervised action. See [connection verification](Connection-Methods#verify-the-connection).

## Field reference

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
