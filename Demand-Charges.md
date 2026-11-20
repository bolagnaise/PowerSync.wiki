# Demand charge tracking

Open **Configure > Advanced settings > Demand charge tracking**. Match the rate, peak hours, applicable days, billing cycle and tariff direction to your written plan.

<a id="demand-charge-management"></a>

## Setup

1. Turn on **Enable demand charge tracking**.
2. Enter **Demand charge rate**, peak times, applicable days and the **Billing cycle reset day**. Use Home Assistant’s local time and the exact boundaries on your bill.
3. Choose the tariff direction in **Apply demand charge to**. PowerSync’s **Peak Demand This Cycle** sensor tracks imported power.
4. Use **Allow grid charging during demand windows** to decide whether PowerSync can schedule and request grid battery charging during the peak.

For a Cost Neutral supply charge, use **Configure > Smart Optimization > Core goals > Daily supply charge**.

## How the LP Optimizer Avoids Peak Demand

<a id="1--import-price-penalty"></a>

### Import Price Penalty

The planner adds an internal import penalty during the demand window. For example, a $10/kW demand rate adds $1/kWh to the affected planning slots. Retail prices and billing remain based on the provider tariff.

<a id="2--idle-override"></a>

### Idle Override

During the window, the optimizer can replace **Idle** with **Self-consumption** so the battery can serve household load if it has enough energy and power available.

<a id="3--pre-peak-charge-completion"></a>

### Pre-Peak Charge Completion

Before the peak, PowerSync can shorten a charge action to finish one minute before the configured start.

<a id="4--grid-charging-block"></a>

### Grid Charging Block

With **Allow grid charging during demand windows** off, PowerSync excludes grid battery charging from plans inside the window and declines its force-charge requests. On an eligible Tesla Powerwall, it starts applying grid-charge protection one minute early. The measured peak window still follows the configured start and end exactly. Confirm the actual grid flow and device state because household demand, an external controller or a device response can still produce imports.

<a id="5--tesla-tou-uplift-optional"></a>

### Tesla TOU Uplift

When **Apply artificial price during peak** is enabled on a supported Tesla tariff-sync path, PowerSync adds $2/kWh to affected import periods in the uploaded tariff as a signal to Tesla’s scheduler.

## Sensors

| Sensor | Unit | What it tracks |
| --- | --- | --- |
| `sensor.power_sync_in_demand_charge_period` | — | Whether the local time is in the configured window |
| `sensor.power_sync_peak_demand_this_cycle` | kW | Highest sampled grid import in the configured window during the current billing cycle |
| `sensor.power_sync_demand_charge_cost` | Currency | Estimated peak demand multiplied by the configured rate |
| `sensor.power_sync_daily_supply_charge_cost` | Currency | Accumulated fixed daily supply charge for the month |
| `sensor.power_sync_monthly_supply_charge` | Currency | Configured fixed monthly supply charge |
| `sensor.power_sync_total_monthly_cost` | Currency | Estimated demand and fixed supply charges |

<a id="recommended-configuration"></a>

## Check your estimate

Compare the Demand Charge card and peak sensor with the retailer’s measurements. PowerSync uses its highest sampled import. Your retailer may calculate demand from longer meter intervals. If the peak is unavailable after restart, check the integration’s restoration warning before using the estimate.

## Field reference

### Demand charge tracking — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Enable demand charge tracking | Track your peak grid draw during demand charge periods and calculate monthly capacity fees. | Saved/detected value or the form’s shown fallback |
| Demand charge rate | Your network demand charge rate in dollars per kW of peak demand. Check your bill for this value. | 0.0–100.0; step 0.1 |
| Peak start time (HH:MM) | Start time of the demand charge measurement period (24-hour format). | Saved/detected value or the form’s shown fallback |
| Peak end time (HH:MM) | End time of the demand charge measurement period (24-hour format). | Saved/detected value or the form’s shown fallback |
| Demand charge days | Which days demand charges apply (weekdays, all days, etc.). | Saved/detected value or the form’s shown fallback |
| Billing cycle reset day | Day of month when the billing cycle resets. | Whole day, 1–31 |
| Apply demand charge to | Whether demand charges apply to grid imports, exports, or both. | Saved/detected value or the form’s shown fallback |
| Apply artificial price during peak | Add an artificial price component during demand peak periods to discourage grid draw. | Saved/detected value or the form’s shown fallback |
| Allow grid charging during demand windows | Allow battery grid charging during demand peak periods. Disable to protect against demand charge spikes. | Saved/detected value or the form’s shown fallback |
