# Neovolt / Bytewatt

Choose your route in [Battery connection method & sensors](Connection-Methods). Edit connection details under **Configure > Neovolt connection**.

## Connection choices

| Connection method | What this route provides |
| --- | --- |
| Neovolt integration | Uses the selected companion integration. Required control entities must be present and writable; telemetry alone is insufficient. |

The upstream Neovolt Modbus integration owns device communication. PowerSync reads its entities and sends supported dispatch through Home Assistant.

### Prerequisites

- The **Neovolt Modbus integration** installed and working in Home Assistant.
- The upstream integration must expose the required telemetry sensors and dispatch controls before PowerSync setup.
- For independent inverter/battery stacks without a parallel kit or shared BMS coordination, configure each Neovolt inverter in the upstream integration as **Host**. Follower/read-only entries can provide telemetry, but PowerSync cannot coordinate both stacks unless the dispatch controls exist for each stack.

> **Parallel kit note:** If your Neovolt batteries have a proper parallel/BMS coordination kit, let the Neovolt system coordinate the batteries natively. The guidance below is for sites with separate stacks that otherwise charge/discharge against each other.

### Required Entities

PowerSync auto-discovers common Neovolt entity names from the selected Neovolt config entry.

| Purpose | Typical Entity Suffix |
|---------|-----------------------|
| Battery power | `combined_battery_power` or `battery_power` |
| Battery SOC | `combined_battery_soc` or `battery_soc` |
| Grid power | `grid_total_active_power` or `grid_power_total` |
| Home load | `combined_house_load` or `total_house_load` |
| Solar power | `combined_pv_power`, `pv_total_active_power`, or `pv_power_total` |
| Dispatch mode | `dispatch_mode` select |
| Dispatch power | `dispatch_power` number |
| Dispatch duration | `dispatch_duration` number |
| Charge target SOC | `dispatch_charge_target_soc` or `dispatch_charge_soc` number |
| Discharge cutoff SOC | `dispatch_discharge_cutoff_soc` or `dispatch_discharge_soc` number |

Optional entities include battery capacity, battery SOH, default discharging cutoff SOC, and a stop-dispatch button.

### Features

PowerSync uses dispatch mode, power, duration and target/cutoff SOC for manual control and Smart Optimization. Restore Normal changes the dispatch mode to Normal or uses the available stop-dispatch button. The default discharging cutoff entity is required for reserve writes. Tariff sync updates PowerSync’s tariff sensor and planner. Neovolt uses live dispatch.

### Setup

1. Install and configure the Neovolt Modbus integration in Home Assistant.
2. Confirm the required Neovolt entities are present and updating.
3. Add the **PowerSync** integration and select **Neovolt / Bytewatt** as your battery system.
4. Select the Neovolt config entry if you have more than one.
5. Enter maximum charge power, maximum discharge power, and minimum SOC. These are used for dispatch defaults and optimizer modelling.
6. For independent stacks without a parallel/BMS kit, leave **Independent stack surplus balancing** on **Auto** or set it to **Enabled**. If your batteries already have hardware BMS coordination, set it to **Disabled**.
7. Set the **SOC balance tolerance**. The default is 5%, which means PowerSync prioritises the lower-SOC stack while another stack is more than 5% ahead.

### Independent Stacks Without BMS Coordination

The balancer uses measured AC export headroom to prevent one stack from discharging into another. It does not divide the inverters’ DC solar production. On systems with hardware BMS coordination, leave balancing to the Neovolt system.

During a force-charge window, PowerSync charges the lower-SOC stack up to its configured limit and parks the higher-SOC stack in **No Battery Charge** or **Idle (No Dispatch)** until the SOC gap is within tolerance. A short surplus-charge burst can use sufficient measured export when the target is below its charge target and charging it would preserve SOC priority. PowerSync ends the temporary charge and restores the target stack’s previous settings if the site begins importing, export disappears or another stack starts discharging.

Use `sensor.power_sync_neovolt_surplus_balancer` to see the coordinator's current decision. Useful states include:

| State | Meaning |
|-------|---------|
| `charging` | PowerSync is using export headroom to force-charge a parked stack |
| `balancing_low_stack` | A lower-SOC stack needs priority, so PowerSync is parking or avoiding charge on the higher-SOC stack |
| `waiting_for_export` | The target is eligible, but there is not enough export headroom |
| `blocked_source_discharging` | Another stack is discharging, so surplus charging is blocked |
| `stopped_importing` | The site began importing, so the temporary charge was stopped and restored |
| `disabled` | The feature is turned off in the Neovolt connection settings |

The sensor attributes include the active stack index, target stack index, per-stack SOC, per-stack battery power, per-stack grid power, dispatch modes, SOC delta, and configured tolerance.

### Known Limitations

- PowerSync depends on the upstream Neovolt integration's entity names and service behavior.
- If required dispatch entities are missing, setup aborts with a missing-entities error.
- If one stack's Neovolt entities are `unavailable`, `unknown`, or stale, PowerSync cannot safely command that stack. Recover the upstream Neovolt/Modbus session first, then reload PowerSync if needed.
- DC solar curtailment is not a separate Neovolt path; use Smart Optimization or AC inverter curtailment if your site needs export control.

## Check the result

Check live readings and dispatch controls for each selected stack. For independent stacks, use the balancer sensor above together with per-stack measured battery power and site export. See [connection verification](Connection-Methods#verify-the-connection).

## Field reference

### Neovolt connection — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Maximum charge power | Maximum charge power in kW. Used by the LP optimizer and dispatch command limits. | Fallback 5.0; 0.5–50 kW; step 0.1 |
| Maximum discharge power | Maximum discharge power in kW. Used by the LP optimizer and dispatch command limits. | Fallback 5.0; 0.5–50 kW; step 0.1 |
| Stack battery capacities | Optional comma-separated usable battery capacities in kWh. With multiple Neovolt integrations, values follow the selected integration order. With one integration, multiple values are summed. Example: 20.1, 30.2. Leave blank to use Neovolt's capacity sensors. | Fallback blank (see retention/clear rules) |
| Independent stack surplus balancing | Controls independent NeoVolt stack balancing. Auto balances multiple selected Neovolt integrations whenever PowerSync is running; the Smart Optimization switch does not control it. Disable this if your batteries already have a parallel/BMS coordinator. | Saved/detected value or the form’s shown fallback |
| SOC balance tolerance | PowerSync will not force-charge a higher-SOC parked stack while another stack is behind by more than this percentage. | Fallback 5.0; 1–30 %; step 1 |
| Neovolt integrations | Select every Neovolt inverter entry PowerSync should read and control. | Saved/detected value or the form’s shown fallback |

### Neovolt connection — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Neovolt integrations | Select every Neovolt inverter entry PowerSync should read and control. | Saved/detected value or the form’s shown fallback |
| Maximum charge power | Maximum charge power in kW. Used by the LP optimizer and dispatch command limits. | 0.5–50 kW; step 0.1 |
| Maximum discharge power | Maximum discharge power in kW. Used by the LP optimizer and dispatch command limits. | 0.5–50 kW; step 0.1 |
| Stack battery capacities | Optional comma-separated usable battery capacities in kWh. With multiple Neovolt integrations, values follow the selected integration order. With one integration, multiple values are summed. Example: 20.1, 30.2. Leave blank to use Neovolt's capacity sensors. | Saved/detected value or the form’s shown fallback |
| Independent stack surplus balancing | Controls independent NeoVolt stack balancing. Auto balances multiple selected Neovolt integrations whenever PowerSync is running; the Smart Optimization switch does not control it. Disable this if your batteries already have a parallel/BMS coordinator. | Saved/detected value or the form’s shown fallback |
| SOC balance tolerance | PowerSync will not force-charge a higher-SOC parked stack while another stack is behind by more than this percentage. | 1–30 %; step 1 |
