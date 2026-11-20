# Fronius Reserva

Choose your route in [Battery connection method & sensors](Connection-Methods). Edit connection details under **Configure > Fronius GEN24 storage connection**.

## Connection choices

| Connection method | What this route provides |
| --- | --- |
| Fronius Modbus integration | Uses the selected companion integration. Required control entities must be present and writable; telemetry alone is insufficient. |

### Prerequisites

Set up your GEN24 and Reserva in the **Fronius Modbus integration** and confirm that readings and storage-control entities are available. That integration owns the Modbus connection. If a required entity is missing, PowerSync reports the first missing entity.

<a id="features"></a>

### Setup

1. Install and configure the **Fronius Modbus integration** in Home Assistant.
2. Confirm the Fronius / Reserva entities are present and updating.
3. Add the **PowerSync** integration and select **Fronius Reserva** as your battery system.
4. Select the Fronius Modbus config entry if you have more than one.
5. Enter usable battery capacity, maximum grid charge power, and maximum grid discharge/export power. These values are used by force modes, the mobile app controls, and the LP optimizer.
6. PowerSync validates the required entities and completes setup.

### Entities Used

PowerSync auto-discovers common Fronius Reserva entity names from the selected Fronius Modbus config entry.

| Purpose | Typical Entity Suffix |
|---------|-----------------------|
| Battery SOC | `reserva_state_of_charge_2` or `reserva_state_of_charge` |
| Battery charge power | `storage_charging_power` or `reserva_storage_charging_power` |
| Battery discharge power | `storage_discharging_power` or `reserva_storage_discharging_power` |
| Grid power | `meter_1_power`, `smart_meter_63a_1_meter_1_power`, or `smart_meter_power` |
| Solar power | `pv_power_2` or `pv_power` |
| Home load | `load_2` or `load` |
| Battery API mode | `reserva_battery_api_mode` select |
| Storage control mode | `reserva_storage_control_mode_2` or `reserva_storage_control_mode` select |
| Grid charge power | `reserva_grid_charge_power_2` or `reserva_grid_charge_power` number |
| Grid discharge power | `reserva_grid_discharge_power_2` or `reserva_grid_discharge_power` number |
| PV charge limit | `reserva_pv_charge_limit_2` or `reserva_pv_charge_limit` number |
| Discharge limit | `reserva_discharge_limit_2` or `reserva_discharge_limit` number |
| Minimum SOC / backup reserve | `reserva_soc_minimum` number |

### How Control Works

| PowerSync Action | Fronius mode / entity behavior |
|------------------|--------------------------------|
| Force charge | Sets Battery API mode to `Manual`, storage control mode to `Charge from Grid`, then writes grid charge power |
| Force discharge | Sets Battery API mode to `Manual`, storage control mode to `Discharge to Grid`, then writes grid discharge power |
| Idle / hold SOC | Sets Battery API mode to `Manual`, storage control mode to `PV Charge and Discharge Limit`, then sets PV charge and discharge limits to 0 W |
| Restore normal | Sets storage control mode back to `Auto` |
| Backup reserve | Writes `reserva_soc_minimum` when available |

### Reconfiguring

Use **Configure > Fronius GEN24 storage connection** to update the source entry, capacity or power limits.

### Known Limitations

- Tariffs stay in PowerSync for display and live control. Writable routes can participate in [AEMO spike response](Provider-AEMO-VPP).
- DC solar curtailment is not a separate Fronius Reserva battery path. Use [AC-Coupled Inverter Curtailment](AC-Inverter-Curtailment) if you need export control for a Fronius solar inverter.

<a id="status"></a>

## Check the result

If setup reports a missing entity, check the selected Fronius entry first. After setup, compare the reported storage mode and measured battery power with the requested action. See [connection verification](Connection-Methods#verify-the-connection).

## Field reference

### Fronius GEN24 storage connection — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Battery capacity | Usable battery capacity in kWh. Used by the LP optimizer. | Fallback 9.6; 1–100 kWh; step 0.1 |
| Maximum charge power | Maximum grid charge power in kW. Used by dispatch commands and the LP optimizer. | Fallback 5.0; 0.1–50 kW; step 0.1 |
| Maximum discharge power | Maximum grid discharge/export power in kW. Used by dispatch commands and the LP optimizer. | Fallback 5.0; 0.1–50 kW; step 0.1 |
| Fronius Modbus integration | The fronius_modbus integration entry to read sensors and send GEN24 storage-control commands through. | Saved/detected value or the form’s shown fallback |

### Fronius GEN24 storage connection — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Fronius Modbus integration | The fronius_modbus integration entry to read sensors and send GEN24 storage-control commands through. | Saved/detected value or the form’s shown fallback |
| Battery capacity | Usable battery capacity in kWh. Used by the LP optimizer. | 1–100 kWh; step 0.1 |
| Maximum charge power | Maximum grid charge power in kW. Used by dispatch commands and the LP optimizer. | 0.1–50 kW; step 0.1 |
| Maximum discharge power | Maximum grid discharge/export power in kW. Used by dispatch commands and the LP optimizer. | 0.1–50 kW; step 0.1 |
