# Sensors

[Configuration index](Configuration) · [Battery connections](Battery-System-Setup)

PowerSync automatically creates sensor entities for energy monitoring. The sensors available depend on your battery system and whether Smart Optimization is enabled.

---

## Core Sensors

Use these readings to check the site power balance. Compare measurements for the same timestamp and confirm the signs and units.

The configured connection provides these core sensors where it has a usable reading.

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Solar Power | `sensor.power_sync_solar_power` | kW | Total solar generation from the configured primary source and any supported [additional solar](Additional-Solar-Accounting) |
| Grid Power | `sensor.power_sync_grid_power` | kW | Grid import (+) / export (-) |
| Grid Status | `sensor.power_sync_grid_status` | — | Grid import/export/off-grid state where available; unknown or unavailable when the battery backend does not report a terminal grid state |
| Battery Power | `sensor.power_sync_battery_power` | kW | Charge (+) / discharge (-) |
| Home Load | `sensor.power_sync_home_load` | kW | Home consumption |
| Battery Level | `sensor.power_sync_battery_level` | % | State of charge |
| Battery Max Charge Power | `sensor.power_sync_battery_max_charge_power` | kW | BMS or configured maximum charge power used by force modes and app sliders; the FoxESS entity bridge uses a usable live pack-voltage entity when converting current limits to power |
| Battery Max Discharge Power | `sensor.power_sync_battery_max_discharge_power` | kW | BMS or configured maximum discharge power used by force modes and app sliders; the FoxESS entity bridge uses a usable live pack-voltage entity when converting current limits to power |
| Battery Mode | `sensor.power_sync_battery_mode` | — | Current PowerSync mode: normal, force charge, force discharge, hold SOC, or self-consumption |

Battery Mode's `control_source` attribute identifies the recorded source of the active command, such as `optimizer`, `user`, `manual`, `automation`, or `aemo_spike`. Missing sources report `unknown`; an inactive command does not supply the source for the current mode. This identifies who requested a command, not measured battery output.

Live energy sensors become unavailable when their source telemetry is not ready or the flow snapshot is stale. A control-health update does not refresh the age of the underlying power readings. For SolarEdge, PowerSync checks when the HA source sensors last reported; cached values older than two minutes cannot be used for telemetry-dependent control or energy accounting. Fresh reports restore availability automatically. See [SolarEdge troubleshooting](Troubleshooting#solaredge) if the inverter app and PowerSync disagree.

For Tesla sites with a paired local Powerwall gateway, fresh local energy readings can keep live-flow sensors available during cloud network failures or temporary Fleet-token refresh failures. The gateway must be reachable, its snapshot must be no older than 30 seconds, and all four power meters must be valid. Missing readings remain unavailable; this does not add offline scheduling or restore internet-dependent prices, forecasts, or controls. Revoked cloud credentials still require reauthentication.

SolarEdge grid power uses the native meter when it has a numeric reading. Separate import/export helper sensors are a fallback when that meter is missing or unavailable, so an unchanged zero helper cannot hide otherwise fresh native flows. The selected sources still need to report within two minutes.

---

Home Load excludes observed EV power. A Sigenergy EVAC or EVDC charger is counted once when both its charger display and native telemetry report it; EVDC discharge retains its signed power. The Home Load attributes show the raw site load, observed EV power, and normalization quality. If current power for an active EV is unavailable, Home Load is withheld until complete observations return.

From v2.12.1888, Home Load no longer briefly includes the car when a Tesla Wall Connector charge starts. Tesla's cloud status can report the Wall Connector's pre-start reading for about a minute, and PowerSync now dates it by Tesla's own timestamp, so the car's newer reading wins. An idle Wall Connector's few-watt standby reading is also no longer shown as about 2 kW of EV charging.

For a paired Powerwall, when Home Load uses a fresh local reading, `raw_home_load_kw` shows the signed gateway reading before subtracting EV power. The displayed Home Load has a minimum of 0 kW. Fixed-power dispatch reads the gateway separately for each renewal. If a negative Home Load reading stops a renewal, the error includes the reading in watts.

## Price and Tariff Sensors

The TOU Schedule sensor's `schedule` display rows use Home Assistant's local
timezone, including daylight saving and date rollover. Raw `buy_prices` and
`sell_prices` keys retain the tariff's source timezone. On dynamic tariffs,
the dashboard's Peak, Off-peak and Shoulder labels compare forecast prices;
they are not the network operator's named time-of-use periods.

For a seasonal static tariff, the displayed chart, period windows and buy/sell
rate attributes select the season for the current local date automatically,
including the 1 November change. No tariff sync or integration reload is needed
at the season boundary. Tariff season dates and daylight-saving changes are
separate: the configured tariff hours remain local wall-clock hours.

The automatic AGL/Ausgrid import preset uses peak 15:00–21:00 every day in
November–March and June–August. April–May and September–October are all off-peak.
Updating and restarting repairs an unchanged older automatic preset while
preserving its prices. Manual and edited tariffs keep their saved definitions;
check those against the account's offer. The evening Battery Rewards export
window remains separate at 17:00–21:00.

PowerSync creates price sensors based on your electricity provider.

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Current Import Price | `sensor.power_sync_current_import_price` | $/kWh | Current grid import price after provider-specific adjustments |
| Current Export Price | `sensor.power_sync_current_export_price` | $/kWh | Current feed-in/export value |
| TOU Schedule | `sensor.power_sync_tariff_schedule` | — | Current tariff schedule used for display, static TOU providers, EV planning, and Smart Optimization. Tesla sites can upload this schedule to the Powerwall; Modbus systems such as NeoVolta use it inside PowerSync only |
| AEMO Price | `sensor.power_sync_aemo_price` | $/MWh | Current AEMO dispatch price when AEMO spike detection is configured |
| AEMO Spike Status | `sensor.power_sync_aemo_spike_status` | — | Spike detector state and current threshold status |
| Amber Forecast Accuracy | `sensor.power_sync_amber_forecast_accuracy` | % | Amber only. Share of forecast export spikes (forecast about 1 hour ahead) that settled over the last 7 days; unknown until a spike has been forecast. Attributes include happened/missed counts, `advice`, the spike level `baseline_per_kwh`, per-lead figures for 1 and 4 hours, and 48 hours of chart points. Information only; the optimizer does not read it. See [Amber Forecast Confidence](Amber-Forecast-Confidence#check-whether-forecast-spikes-happen) |

### Flow Power Sensors

Created for Flow Power users.

The dashboard's **Import Price** gauge shows the effective live price source,
such as **KWatch**, **AEMO**, or **AEMO fallback**. The label follows the current
import-price sensor attributes, so it changes when KWatch falls back and recovers.

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Flow Power Import Price | `sensor.power_sync_flow_power_price` | $/kWh | Import rate after PEA adjustment |
| Flow Power Export Price | `sensor.power_sync_flow_power_export_price` | $/kWh | Current marginal export rate from the selected plan, including measured remaining premium allowance |
| Flow Power TWAP 30-Day Average | `sensor.power_sync_flow_power_twap` | c/kWh | Rolling 30-day wholesale average |
| Flow Power Network Tariff | `sensor.power_sync_flow_power_network_tariff` | c/kWh | Current network tariff rate when configured |
| Flow Power Amber Comparison | `sensor.power_sync_flow_power_amber_comparison` | $/kWh | Equivalent Amber-style rate for comparison |

When the optional Flow Power portal connection is configured, extra account sensors are also created for actual PEA, BPEA, CPEA, LWAP, TWAP, DLF, and demand values.

For official quota plans and custom account-specific export tiers, export-price attributes include `flow_power_plan_id`, `flow_power_plan_region`, `quota_status`, and `quota_telemetry`. Each quota reports its cap, measured settled energy, remaining allowance, planned energy, confidence, and reason. `unknown` confidence means the remaining allowance is unverified, even if its numeric remainder is positive; the optimizer withholds the premium in that state. Forecast reads never settle quota.

### Octopus Saving Session Sensors

Created when Octopus Saving Sessions are enabled.

| Sensor | Entity ID | Description |
|--------|-----------|-------------|
| Saving Session Active | `sensor.power_sync_saving_session_active` | Whether a saving session is currently active |
| Next Saving Session | `sensor.power_sync_next_saving_session` | Next known saving session window |
| Saving Session Rate | `sensor.power_sync_saving_session_rate` | Reward rate converted from Octopoints when available |

---

## Daily Energy Sensors

Accumulated energy totals that reset at local midnight. Available for **all battery systems**:

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Daily Solar Energy | `sensor.power_sync_daily_solar_energy` | kWh | Solar generation today, including a separately configured Sungrow AC inverter and positive FoxESS CT2 AC-coupled generation when exposed by the selected `foxess_modbus` entry |
| Daily Grid Import | `sensor.power_sync_daily_grid_import` | kWh | Energy imported from grid today |
| Daily Grid Export | `sensor.power_sync_daily_grid_export` | kWh | Energy exported to grid today |
| Daily Battery Charge | `sensor.power_sync_daily_battery_charge` | kWh | Battery charge energy today |
| Daily Battery Discharge | `sensor.power_sync_daily_battery_discharge` | kWh | Battery discharge energy today |
| Daily Home Consumption | `sensor.power_sync_daily_load` | kWh | Home energy consumption today |

All daily energy sensors are compatible with the Home Assistant Energy Dashboard.

---

## Cost Sensors

For configured GloBird Super Export, Daily Export Earnings exposes an
`export_bonus` attribute containing the local day, configured window and total
rate, observed remaining allowance, and observation time. The allowance includes
all measured grid export, including solar. Missing coverage leaves the remaining
allowance unknown. The dashboard uses this alongside the sensor's coverage and
source currency to show the current eligible export value.

PowerSync calculates daily and month-to-date costs from the live price feed and measured energy.

Live energy and cost totals are checkpointed about every five minutes during
continuous telemetry and saved when the integration unloads normally. An abrupt
restart can lose the latest unsaved interval; updating cannot recover earlier
lost measurements. These live estimates are separate from Amber's metered
billing totals and may differ from later billing corrections.

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Daily Import Cost | `sensor.power_sync_daily_import_cost` | currency | Cost of grid imports today |
| Daily Export Earnings | `sensor.power_sync_daily_export_earnings` | currency | Export earnings today |
| Estimated Net Cost Today | `sensor.power_sync_daily_net_cost` | currency | Import cost minus export earnings, plus configured daily supply charge, minus eligible ZeroHero credit |
| Estimated Net Cost Today | `sensor.power_sync_daily_net_cost` | currency | Import cost minus export earnings plus the configured daily supply charge; negative means a net credit |
| Daily Average Cost per kWh | `sensor.power_sync_daily_avg_cost_per_kwh` | currency/kWh | Net daily average energy cost |
| Month-to-Date Average Cost per kWh | `sensor.power_sync_mtd_avg_cost_per_kwh` | currency/kWh | Month-to-date net average energy cost |

### GloBird ZeroHero credit estimates

Daily Cost Tracking includes the configured ZeroHero daily credit after a fully observed qualifying window ends. The standard $1 credit would reduce an estimated net cost of $0.39 to −$0.61. The configured plan's import allowance applies. Export earnings remain separate from this daily credit; daily and monthly average costs include the credit.

The dashboard's **ZeroHero Credit** row remains **unverified** when eligibility is inferred from local telemetry. Only GloBird's complete next-day API cost data can confirm the credit. The net-cost sensor exposes `zerohero_credit_today`, `zerohero_credit_status`, `mtd_zerohero_credit`, and `zerohero_credit_days` (amount and status for each date). API reconciliation replaces the estimate, including removing it if the complete day has no ZeroHero credit; it does not deduct the credit twice. This confirms the credit component, not the entire estimated bill.

Incomplete windows, missing readings, or downtime leave eligibility **unknown** and no local credit is deducted. Updating after the window has started cannot reconstruct that day's eligibility. **pending** means the window has not finished, **missed** means observed imports exceeded the allowance, and API results use **confirmed** or **not_awarded**. Without connected GloBird portal credentials, or when the account returns multiple services, local credits remain unverified. Connect the portal account for the same electricity site; automatic reconciliation currently requires a single service.

Demand charges, other conditional credits, and bill adjustments remain excluded from this estimate.

Daily Cost Tracking shows estimates from observed energy and configured rates. For a configured GloBird ZeroHero plan, export earnings include the total Super Export rate for the first configured quota inside its local-time window, then the base feed-in rate. For example, a configured total rate of 15c/kWh on 15 kWh earns $2.25; the bonus is not added on top of another 15c. The 24-hour plan uses the same capped rule for estimated export-window earnings, with all forecast site exports sharing the quota.

The daily and month-to-date average-cost sensors include the configured supply charge once per local calendar day. A monthly supply setting is divided by the days in that month when no positive daily setting is configured. For past month days without a recorded supply rate, the current configured rate is used as an estimate. Import Cost remains the energy-only import amount. Net Cost Today excludes conditional plan credits, demand charges and other bill adjustments; it is not a bill total.

Missing prices, a gap during the bonus window, or an update/restart without enough quota history can leave earnings and net cost unknown. Previously observed bonuses survive a restart, but unobserved exports are not backfilled. Daily coverage recovers after a complete new local-day window; missing month-to-date bonus history remains partial until the next month. Repeated reads do not add another bonus or supply charge.

### Demand and Supply Charge Sensors

Created when demand-charge tracking or fixed supply-charge tracking is configured.

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| In Demand Charge Period | `sensor.power_sync_in_demand_charge_period` | — | Whether the current time is inside the configured demand window |
| Peak Demand This Cycle | `sensor.power_sync_peak_demand_this_cycle` | kW | Highest measured grid import for the current billing cycle |
| Estimated Demand Charge Cost | `sensor.power_sync_demand_charge_cost` | currency | Estimated demand charge for the current cycle |
| Daily Supply Charge Cost This Month | `sensor.power_sync_daily_supply_charge_cost` | currency | Month-to-date daily supply charge component |
| Monthly Supply Charge | `sensor.power_sync_monthly_supply_charge` | currency | Fixed monthly supply charge component |
| Total Estimated Monthly Cost | `sensor.power_sync_total_monthly_cost` | currency | Combined energy, demand, and supply-charge estimate |

### Amber Usage Sensors

For Amber users with usage tracking enabled, PowerSync also creates metered bill sensors from Amber usage data:

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Today Metered Cost | `sensor.power_sync_amber_usage_today_cost` | currency | Partial metered cost for today's Amber billing date, when data is available |
| Yesterday Billed Cost | `sensor.power_sync_amber_usage_yesterday_cost` | currency | Actual metered cost for yesterday |
| Yesterday Battery Savings | `sensor.power_sync_amber_usage_yesterday_savings` | currency | Estimated savings attributable to battery behavior yesterday |
| Month To Date Billed Cost | `sensor.power_sync_amber_usage_month_cost` | currency | Actual metered month-to-date cost |
| Month To Date Battery Savings | `sensor.power_sync_amber_usage_month_savings` | currency | Estimated month-to-date battery savings |

Amber metered totals, including **Amber Metered Today** in the mobile app, use the saved **Daily supply charge** from **Configure > Smart Optimization**, even when Cost Neutral is off. Enter major currency units per day, for example `1.08` for AUD 1.08/day; an explicit `0` means no daily supply charge.

Saving a new daily rate updates subsequent summaries without a Home Assistant restart or another Amber usage fetch. The current rate applies to all days included in a summary or date range; historical tariff changes are not tracked. If no valid daily rate is saved, PowerSync retains the monthly allowance divided by the number of days in each month, defaulting to $25/month when no monthly value is configured. Import costs, export earnings and battery savings calculations are unchanged. Partial-day and missing-data rules still apply.

Usage is grouped by Amber's billing date in NEM time, including the final interval whose end timestamp falls on the following day. Yesterday's final zero interval therefore cannot create a false billable zero for today. Today Metered Cost has no value until today's metered rows are available; a genuinely measured zero remains valid. `last_fetch` and `fresh` describe the API fetch, not real-time meter coverage.

Metered sensors can be unavailable while the Amber usage backfill is pending. Saved savings baselines are retained. Amber usage data can arrive later than live power readings; these sensors do not estimate missing usage from battery or grid telemetry.

---

<a id="ev-sensors-v265"></a>

## EV Sensors

Deleting a vehicle charging profile clears its saved Smart Schedule and cached SOC, including the settings used after a restart. A schedule left by an earlier deletion can be removed by retrying deletion for that vehicle.

The vehicle list also discovers active providers and configured chargers. A BYD vehicle and the generic `EV` charger entry can both appear for one car; deleting a charging profile does not remove the BYD integration or disable the generic charger. Use **Enable generic charger** in PowerSync's EV options to control whether that configured charger is exposed.

Created automatically when EV charging is configured. These sensors feed into the power flow card and power flow visualizations.

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| EV Power | `sensor.power_sync_ev_power` | kW | Current EV charging power |
| EV Battery Level | `sensor.power_sync_ev_battery_level` | % | EV battery state of charge |
| EV Charged Today | `sensor.power_sync_ev_energy_today` | kWh | EV charging energy since local midnight from PowerSync charging sessions, including externally started Tesla sessions PowerSync observes. A session that crosses midnight only counts the part charged today. Attributes split solar and grid energy where the source is known. |

Vehicle status, measured charging power, and battery percentage can arrive at different times. The EV status uses the newest vehicle-state report for its last-update time. A newer state report does not refresh an older power measurement: expired power remains unavailable, including a cached idle zero.

Fresh BLE charging-state and battery-level reports also update the EV telemetry status when their values have not changed. When available, matching raw receipt timestamps take precedence over HA report times. A connected bridge alone does not refresh telemetry. Without raw receipt entities, legacy bridges still rely on HA timestamps, so a reconnect replay cannot be distinguished from a new native sample.

When Tesla Fleet and an explicitly paired BLE bridge both report the same car, PowerSync selects its battery percentage using the battery reading's own timestamp. It does not prefer a battery percentage merely because that source supplies power data. A displayed last-known percentage can still be old; fresh reports are needed to establish the current value. Offline, sleeping, and quarantined vehicle safeguards continue to apply.

---

<a id="pv-array-sensors-v265"></a>

## PV Array Sensors

Created automatically for systems that report individual solar string data.

### Tesla Powerwall

With [Powerwall Local Control pairing](Battery-System-Setup#powerwall-local-control-pairing),
PowerSync adds **Solar String Voltage** and **Solar String Current** sensors for
the DC strings the gateway reports. Current is in amps and can show 0 A when the
gateway reports zero. A current sensor appears once a scan includes that
string's current. A scan that reports only standby strings may leave the
readings unavailable.

On a paired local connection, PowerSync refreshes the string readings on the
two-second Powerwall polling cycle when the gateway responds promptly. The
string sensor's `last_scan` reports when those readings were fetched. If the
fast local scan is unavailable, PowerSync can refresh strings through the
30-second fallback.

The **Powerwalls → Powerwall Telemetry** dashboard card groups the string
readings with the local gateway diagnostics. Open **Component readings** from
the card or **V1R Components** on the Powerwall device to see the component
signals, their gateway timestamps when available, and firmware update status.
Gateway identity, network, and internet diagnostics keep their own refresh
schedule.

Use the `power_w` attribute on a string sensor to get DC input power from
voltage × current measured in the same scan. The `voltage_v` and `current_a`
attributes expose the individual readings. Adding the string watts gives the
Powerwall's reported DC solar input. The site solar meter also includes any
separate AC-coupled solar.

### Sigenergy

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| PV DC Power | `sensor.power_sync_pv_dc_power` | kW | DC-coupled solar array power |
| PV AC Power | `sensor.power_sync_pv_ac_power` | kW | AC-coupled solar inverter power |
| Grid Status | `sensor.power_sync_grid_status` | — | `Active` when on-grid; `Inactive` when off-grid, either automatically or manually |
| Sigenergy Off-Grid | `binary_sensor.power_sync_sigenergy_islanded` | — | On when the plant reports off-grid; off when it reports on-grid |

Grid status is read through PowerSync's existing Modbus TCP connection at plant address 247. The Grid Status attributes include `on_off_grid_status` (0: on-grid, 1: automatic off-grid, 2: manual off-grid) and `grid_sensor_connected`, which reports gateway/meter connectivity separately. A disconnected meter or zero grid power does not by itself mean the plant is off-grid. Failed reads and unsupported status values show unknown rather than retaining the previous grid state.

### FoxESS

See [FoxESS Sensors](#foxess-sensors) below for PV string sensors.

---

## FoxESS Sensors

FoxESS users get additional sensors from data PowerSync already reads from the inverter. These replace the need for a separate integration:

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| PV1 Power | `sensor.power_sync_pv1_power` | kW | DC string 1 power |
| PV2 Power | `sensor.power_sync_pv2_power` | kW | DC string 2 power |
| PV3 Power | `sensor.power_sync_pv3_power` | kW | DC string 3 power on FoxESS H3-Pro / H3 Smart models that expose it |
| CT2 Power | `sensor.power_sync_ct2_power` | kW | AC-coupled inverter power (for example Enphase or Solis behind FoxESS), read from the selected `foxess_modbus` entry when using the entity bridge |
| Inverter Work Mode | `sensor.power_sync_work_mode` | — | Self Use / Feed-in / Backup |
| Minimum SOC | `sensor.power_sync_min_soc` | % | Backup reserve setting |
| Daily Battery Charge | `sensor.power_sync_daily_battery_charge_foxess` | kWh | Today's charge energy |
| Daily Battery Discharge | `sensor.power_sync_daily_battery_discharge_foxess` | kWh | Today's discharge energy |

---

## ESY Sunhome Sensors

ESY Sunhome users get three additional sensors sourced from the BMS and inverter:

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Inverter Temperature | `sensor.power_sync_esy_inverter_temperature` | °C | Inverter heat sink temperature |
| Battery Status | `sensor.power_sync_esy_battery_status` | — | Operating state text from firmware (e.g. "Charging") |
| Battery Health (SOH) | `sensor.power_sync_esy_battery_soh` | % | State of health reported by the BMS |

---

## Battery Health

Available for **all battery systems**:

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Battery Health | `sensor.power_sync_battery_health` | % | Battery state of health |

**How it works by system:**

| System | Source | Setup Required |
|--------|--------|----------------|
| Sungrow | Read automatically from inverter | None — works out of the box |
| Sigenergy | Read automatically from inverter | None — works out of the box |
| GoodWe | Read automatically from inverter | None — works out of the box |
| AlphaESS | Read automatically from inverter | None — works out of the box |
| ESY Sunhome | Read from BMS via ESY Sunhome integration | None — works out of the box |
| FoxESS H3 Smart | Read automatically from inverter | None — works out of the box |
| FoxESS PQ1 (Modbus) | Read automatically from inverter | None — works out of the box |
| Tesla | Powerwall Local Control pairing / TEDAPI BMS scan, or capacity sensor blueprint fallback | See [Battery System Setup](Battery-System-Setup#powerwall-local-control-pairing) and [Dashboard Setup](Dashboard-Setup#battery-health-from-capacity-sensor-tesla) |
| FoxESS (H1/H3/H3-Pro/KH) | Not available | Shows "Unknown" |
| Solax Hybrid | Not available | Shows "Unknown" |
| SAJ H2 / HS2 | Not available | Shows "Unknown" |
| Neovolt / Bytewatt | Read from Neovolt integration when exposed | None if the upstream entity exists |
| Anker Solix | SOC, rated capacity, and charge/discharge limits from direct Modbus or Anker HA entities when exposed | Enable X1 Modbus or install the official/unofficial Anker HA integration |

---

## Tesla Extended and Local Sensors

Tesla Powerwall users may receive additional cloud energy-history sensors and local TEDAPI sensors.

### Tesla Cloud Extended Sensors

The **Grid Charging** switch reports Tesla's permission to charge the battery
from the grid. It is separate from Smart Optimization's **Allow grid charging**
setting and does not show whether charging is happening now. Fresh paired local
readback takes precedence over cloud data. A failed cloud refresh
shows Unknown when no fresh local permission is available, and cloud reads retry
after a five-minute cooldown instead of requiring a restart. Use Grid Power and
Battery Power to check actual import and charging.

| Sensor | Entity ID | Description |
|--------|-----------|-------------|
| Firmware | `sensor.power_sync_firmware` | Gateway or system firmware version |
| Lifetime Solar Energy | `sensor.power_sync_lifetime_solar_energy` | Lifetime solar generation |
| Lifetime Grid Import | `sensor.power_sync_lifetime_grid_import` | Lifetime grid imports |
| Lifetime Grid Export | `sensor.power_sync_lifetime_grid_export` | Lifetime grid exports |
| Lifetime Battery Charged | `sensor.power_sync_lifetime_battery_charged` | Lifetime battery charge energy |
| Lifetime Battery Discharged | `sensor.power_sync_lifetime_battery_discharged` | Lifetime battery discharge energy |
| Lifetime Home Consumption | `sensor.power_sync_lifetime_home_consumption` | Lifetime site load |
| Backup Time Remaining | `sensor.power_sync_backup_time_remaining` | Estimated backup runtime |
| Total Pack Energy | `sensor.power_sync_total_pack_energy` | Total energy stored across packs |
| Energy Left | `sensor.power_sync_energy_left` | Estimated stored energy remaining |
| Grid Services Power | `sensor.power_sync_grid_services_power` | Current grid-services dispatch power when applicable |

### Tesla Local TEDAPI Sensors

Created after Powerwall local pairing is completed. See [Battery System Setup](Battery-System-Setup#powerwall-local-control-pairing) for the pairing process.

Powerwall grid status, System Island State, the Off-Grid binary sensor, and the On-Grid/Off-Grid switches use the gateway’s grid contactor and grid-health readings. A closed contactor with healthy grid readings reports connected; an open contactor with a healthy home microgrid reports islanded, even when utility power is available. Missing, invalid, or unhealthy readings remain unknown. The gateway’s `BACKUP` policy, successful pairing, and site shutdown do not establish whether it is disconnected from the grid.

| Sensor | Entity ID Pattern | Description |
|--------|-------------------|-------------|
| System Island State | `sensor.power_sync_pw_system_island_state` | Local grid/island status |
| v1r Device | `sensor.power_sync_pw_v1r_device` | Gateway device class from local Common API identity data |
| v1r Firmware | `sensor.power_sync_pw_v1r_firmware` | Gateway firmware version from local Common API identity data |
| v1r Network | `sensor.power_sync_pw_v1r_network` | Active gateway network route |
| v1r Internet | `sensor.power_sync_pw_v1r_internet` | Gateway internet reachability |

The v1r diagnostic sensors retain `last_attempt_ts`, any
`last_success_ts`, and endpoint or refresh `error` details in **Developer Tools →
States** when the gateway does not answer. From v2.12.2203 the state is then
`unknown` (earlier versions showed `unavailable`). These read-only diagnostics
retry every five minutes while live gateway telemetry is failing. A successful
diagnostic response does not make live power/SOC readings fresh or enable battery
control; the normal telemetry safety checks still apply.
| Powerwall Count | `sensor.power_sync_pw_count` | Number of detected Powerwall blocks |
| Active Alerts | `sensor.power_sync_pw_active_alerts` | Count of actionable local gateway alerts; informational records remain in attributes |
| Per-pack SOC | `sensor.powerwall_1_soc`, `sensor.powerwall_2_soc`, ... | State of charge by Powerwall pack |
| Per-pack Capacity | `sensor.powerwall_1_capacity`, ... | Energy capacity by pack |
| Per-pack Voltage | `sensor.powerwall_1_voltage`, ... | Created only when the scan supplies pack voltage |
| Per-pack Temperature | `sensor.powerwall_1_temperature`, ... | Created only when the scan supplies pack temperature |
| Per-pack SOH | `sensor.powerwall_1_soh`, ... | State of health by pack |

The automatic Powerwall BMS scan supplies per-pack energy, SOC, capacity, and nameplate-relative health. It currently does not supply per-pack voltage or temperature; those optional entities require a scan payload containing the corresponding readings. No voltage or temperature is inferred from pack order or other measurements.

The local Device and Firmware diagnostics support both older and newer gateway identity formats. An unsupported, invalid, or unmatched response remains unavailable and is reported in the diagnostic errors.

### Tesla Status Binary Sensors

Tesla sites may also expose binary sensors for site capabilities and local-control state:

| Binary Sensor | Description |
|---------------|-------------|
| Storm Watch Active | Whether Tesla Storm Watch is active |
| Manual Export Override | Whether a manual export override is active |
| Powerwall Alert Active | Whether actionable local Powerwall alerts are present |
| Powerwall Local Paired | Whether local gateway pairing is complete |
| Grid Services Active | Whether Tesla grid-services dispatch is active |
| Calibration Active | Whether PowerSync has detected a calibration cycle. After a local `BatteryCalibration` alert, missing alert data retains the pause on automatic battery charge/export control. Three consecutive valid readings without the alert are required to clear it; a missing alert payload resets that count. |
| Permission to Operate | Whether the site reports PTO where available |
| Powerwall Gateway IP Missing | Whether local control needs a gateway IP |
| Powerwall Off-Grid | Whether local data reports the site is islanded |

### Storm Watch notifications

When Tesla reports Storm Watch active through current Fleet/Teslemetry status,
PowerSync creates a Home Assistant notification and sends a push to registered
PowerSync mobile devices. The message explains that storm protection may charge
the battery from the grid or pause normal discharge. Enabling the Storm Watch
setting alone does not trigger it.

Repeated readings and integration reloads do not repeat the alert. An already
active first reading after Home Assistant starts does alert. Missing or invalid
status does not clear it; an explicit inactive reading dismisses the Home
Assistant notification and rearms the next activation. PowerSync does not change
Storm Watch or battery settings. Check Battery Power and Grid Power for physical
behaviour.

The local gateway also reports normal status records. `SystemConnectedToGrid`,
`FWUpdateSucceeded`, `GridCodesWrite`, `PodCommissionTime`, `BatteryCalibration`
and `EVSENotChargingWhenAllowed` do not by themselves raise **Powerwall Alert
Active** or increase **Active Alerts**. A vehicle can be allowed to charge while
waiting on its own schedule or deliberately stopped; that status alone does not
establish a Powerwall fault. Calibration has its own status sensor.

These records remain available in `informational_alerts` and
`informational_alert_details`; `all_alerts` and `all_alert_details` retain the
complete feed. Explicit warning, fault or unknown severity takes precedence over
the normal-status names. Other unknown alerts and EVSE faults remain actionable.

---

## Solar Curtailment and Inverter Status

| Sensor | Entity ID | Description |
|--------|-----------|-------------|
| DC Solar Curtailment | `sensor.power_sync_solar_curtailment` | Current DC curtailment state and reason |
| Inverter Status | `sensor.power_sync_inverter_status` | AC-coupled inverter curtailment state and last action |

DC Solar `Active` can mean that a curtailment command was acknowledged. The
dashboard shows **Command acknowledged; export unverified** unless the sensor
also reports `effect_confirmed: true`. A confirmed label means fresh export is
below the supported confirmation threshold (250 W), not necessarily exactly zero.
Generic command-only routes, including Sungrow, explicitly report
`effect_confirmed: false`; the label does not prove that the inverter stopped exporting.

---

## Optimizer Sensors

Check the current action for command state and the forecasts for expected load or generation. Compare measured [core sensors](#core-sensors) to verify what happened.

When [Smart Optimization](Smart-Optimization) is enabled, these sensors are created for **all battery systems**:

| Sensor | Entity ID | Description |
|--------|-----------|-------------|
| Optimizer Current Action | `sensor.power_sync_optimization_status` | Current action: idle, charge, discharge, export, self_consumption. Attributes include planned/effective action, `power_w`, `status`, `battery_export_price_policy` (minimum/evaluated price in c/kWh, price permission and reason), and separate `profit_max_solar_export` eligibility/hold details. `amber_forecast_confidence_enabled` is the saved preference; `amber_forecast_confidence` describes the accepted plan's application/fallback, ordinary band, half-life and adjusted interval count. Price permission and planning diagnostics are not command or physical-effect confirmation. |
| Optimizer Next Action | `sensor.power_sync_optimization_next_action` | Next scheduled action. Attributes: `time` (ISO timestamp), `power_w` |
| Optimizer Force Charge Windows | `sensor.power_sync_optimization_force_charge_windows` | Upcoming LP-planned grid charge windows as compact time ranges (e.g. `02:30-04:15`). Attributes: `count`, `total_minutes`, `windows` (list with `start_time`, `end_time`, `power_w`, `soc` per window) |
| Optimizer Force Discharge Windows | `sensor.power_sync_optimization_force_discharge_windows` | Upcoming LP-planned discharge/export windows with the same compact window attributes |
| Neovolt Surplus Balancer | `sensor.power_sync_neovolt_surplus_balancer` | Neovolt independent-stack balancing state and diagnostics when configured |

For Custom / external controller systems, these optimizer sensors are the main output from PowerSync. They expose the planner's decisions while the user's existing controller or automations remain responsible for hardware control.

For Anker Solix cloud-bridge systems without writable control entities, the optimizer sensors still show the plan, but PowerSync does not dispatch hardware.

### Forecast Sensors

The **Solar and load forecast** chart shows available solar and load inputs when Smart Optimization uses its fallback planner. These remain forecasts, not measured generation or confirmed curtailment; missing or mismatched forecast inputs are not displayed.

When the LP optimizer is running, PowerSync also creates forecast sensors:

The dashboard forecast summary labels each solar, load, and average-price value with its forecast window, such as **Next 48 hours**. These values cover the forecast from the optimizer run, rather than a calendar-day total. Each label uses that sensor's actual forecast duration (`forecast_hours`), so shorter price forecasts can show a different window. If the duration is unavailable, the label reads **Optimizer forecast window**.

| Sensor | Entity ID | Unit | Key Attributes |
|--------|-----------|------|----------------|
| Solar Forecast | `sensor.power_sync_lp_solar_forecast` | kWh | `peak_kw`, `forecast_values_kw`, `forecast_status` (preferred provider, active provider, fallback reason and Solcast quota status) |
| Load Forecast | `sensor.power_sync_lp_load_forecast` | kWh | `peak_kw`, `forecast_values_kw`, `planned_ev_load_peak_kw`, `planned_ev_load_kwh`, `planned_ev_load_forecast_w` when configured |
| Battery Power Forecast | `sensor.power_sync_lp_battery_power_forecast` | kW | Planned battery power values over the optimizer horizon; `efficiency_learning` reports the battery learner state, evidence, confidence, applied values, and rejection reasons |
| Import Price Forecast | `sensor.power_sync_lp_import_price_forecast` | $/kWh | `min_price`, `max_price`, `price_values` |
| Export Price Forecast | `sensor.power_sync_lp_export_price_forecast` | $/kWh | `min_price`, `max_price`, `price_values` |
| Load Forecast Today Remaining | `sensor.power_sync_load_forecast_today_remaining` | kWh | Away Mode recovery attributes when active |
| Load Forecast Tomorrow | `sensor.power_sync_load_forecast_tomorrow` | kWh | `hourly_forecast` |

> **Note:** Price forecast sensors are most useful for dynamic pricing providers (Amber, Octopus Agile/Flux, AEMO, Flow Power, Localvolts, EPEX). Fixed-price providers still use known tariff periods for optimization.

`sensor.power_sync_lp_load_forecast` shows the final load forecast seen by the optimizer. When **Planned EV load forecast sensor** is configured, that forecast includes the EV overlay from the selected Home Assistant sensor. The planned EV debug attributes are also exposed through the optimization API as `planned_ev_load_forecast_w`, `planned_ev_load_peak_kw`, and `planned_ev_load_kwh`.

## Solar Forecast Sensors

Created when PowerSync's built-in Solcast client is enabled. When the Solcast, Open-Meteo Solar Forecast, or Volcast HA integration is installed, PowerSync can read that provider's forecast directly for Smart Optimization without creating these built-in Solcast entities.

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Solar Forecast Today | `sensor.power_sync_solcast_today_forecast` | kWh | Forecast production for today |
| Solar Forecast Tomorrow | `sensor.power_sync_solcast_tomorrow_forecast` | kWh | Forecast production for tomorrow |
| Solar Forecast Current | `sensor.power_sync_solcast_current_estimate` | kW | Current forecast production estimate |

## Optimiser subscription status

Subscription access is shown in integration options → **Optimiser access**, the optimisation API's `licensing` object, and compatible mobile versions. The licence status API is `/api/power_sync/licensing?entry_id=<entry>`; no new subscription sensor entity is introduced by this change. Paid eligibility, optimiser enablement, pending hardware restoration and physical command confirmation are separate states. Monitoring and manual controls remain free.

### Solar Production Control

The Solar Production Control sensor separates stop requests, command acknowledgement, device-limit readback, physical solar reduction and pending restoration. `Stopped` requires fresh controlled-PV power falling from over 100 W before the command to at most 100 W afterward. Zero grid export or a zero solar reading at night does not establish that transition. See [Negative Import Solar](Negative-Import-Solar) for configuration and inverter coverage.

## Native Amber battery status

Amber battery entities report SOC, power, capacity, connectivity, activity, control owner, override expiry and command status. A reported override is provider readback, not physical charge/export proof. Interval earnings are in cents and are not settled bill totals. See [Amber status and limitations](Amber-Smart-Shift#status-and-limitations).

## Local Powerwall dispatch status

For optimiser-planned export at or below 20% usable SOC, Battery Mode reports
`control_path: powerwall_native_tariff` and
`control_route_reason: low_usable_soc_export`. This tariff route can be active
while the saved preference remains Local V1R. Its `accepted` status records a
command acknowledgement; Battery Power and Grid Power establish actual output.

During local Force Charge/Discharge, Battery Mode attributes include `control_path: powerwall_local_dispatch`, `command_status`, `hardware_expires_at` and `physical_effect: unverified`. The hardware expiry describes the last acknowledged short lease, while the normal force timer describes the requested window. `pending` has no acknowledgement yet; `accepted` is a command acknowledgement; `restore_pending` means release has not been confirmed. Compare measured Battery Power and Grid Power to establish actual output. An accepted command alone is not physical confirmation.

For paired Powerwall dispatch, Battery Mode also reports `requested_power_w`, acknowledged `battery_power_w` and observed `gateway_charge_limit_w` / `gateway_discharge_limit_w` when available. These describe the request and command acknowledgement. Measured Battery Power and Grid Power remain the physical evidence.

During optimiser grid-import targeting, Battery Mode additionally reports `power_target_basis: grid_import`, `grid_import_target_w`, `planned_battery_power_w`, `estimated_grid_import_w` and `grid_import_target_limited`. The estimate uses the pre-command load and acknowledged battery request. It is not a measured grid reading. Optimisation status keeps the planned grid target, planned battery power and acknowledged command separate.

### Paired Powerwall Force Power limits

The Force Power number refreshes its maximum from local site limits. Its shared range covers both charge input and grid export; the `charge_input_max_kw` and `grid_export_max_kw` attributes expose each direction separately. Charge capacity includes current import headroom and any learned native charge ceiling. Configured export limits take priority, with learned battery limits used when no export cap is set. Home load and solar affect the export available from a given battery output. A previous higher selection cannot keep the slider maximum raised after a limit falls. Unavailable or invalid local data disables the range until a fresh read succeeds. A saved positive kW selection stays explicit during that outage, so a force switch cannot reinterpret it as Max.
