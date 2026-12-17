# Dashboard Setup

## Installation

Open **PowerSync** in your Home Assistant sidebar. In a standard Home Assistant Lovelace setup, PowerSync creates the dashboard automatically and builds its sections from the entities you have configured. If the sidebar item is missing, confirm the integration loaded, then look under **Settings > Dashboards**.

## Built-In PowerSync Panel

Use the dashboard to see live readings, read the optimizer plan, change supported settings and send manual commands. Cards depend on the available entities, connection, permissions and enabled features. The **24-Hour Optimizer Plan** shows when access, recovery or a required Resume is preventing operation and hides an unavailable or obsolete plan. [HA optimiser access](HA-Optimiser-Access)

### Dashboard Sections

| Card or section | What you can check |
| --- | --- |
| **Right now** and **Power Flow** | Current control, measured power, on-site energy flows and weather when available |
| **Battery controls** | Manual charge/discharge, duration, power and restoration |
| **Optimizer plan** and forecast charts | Planned actions and forecast inputs |
| **Actual Prices - Today**, **TOU Schedule**, **Tariff today** | Observed prices, tariff model and configured rate periods |
| **Amber forecast accuracy** | Amber only: whether forecast export price spikes actually happened. See [Amber Forecast Confidence](Amber-Forecast-Confidence#check-whether-forecast-spikes-happen) |
| **Car charging** | EV status, modes and controls for configured vehicles and chargers |
| **Solar Curtailment** and **AC inverter** | Curtailment state and supported inverter actions |
| **Additional cards** | Battery health, FoxESS telemetry, demand charges, AEMO spikes, Amber usage or paired Tesla controls, as configured |

## HACS Frontend Cards

PowerSync includes its dashboard, charts and energy-flow card. The Lovelace layout uses the HACS `button-card` for some compact control and status tiles. `power-flow-card-plus` is optional for custom dashboards or a fallback layout.

<a id="optional-tesla-style-energy-flow-v265"></a>

### Tesla-style energy flow

The built-in `custom:power-sync-energy-flow` card uses solar, grid, battery and home power. It can add separate vehicle readings, PV strings, weather and daylight as available. This animation allocates measured site flows, starting with solar to household load. Where EV power is separate, the figure labelled Home excludes it.

The automatic layout shows up to two different vehicles that are home and plugged in, including cars waiting to charge. A missing reading appears as `--`. With a standalone Zaptec and one discovered BYD, the dashboard can show BYD battery level when there is no competing EV loadpoint. A shared charger uses its explicitly assigned vehicle. The display association leaves charging control unchanged.

<a id="self-consumption-and-current-battery-flow-v2121582"></a>

## Self-consumption and current battery flow

**Current control** describes the selected battery action. Live power tiles describe measured flows. Self-consumption can appear alongside a **Solar charge** plan and a charging battery. If measured battery power is unavailable, the status shows the control without guessing its physical result.

From v2.12.1816, the dashboard status also shows when the battery is discharging while the site is exporting.

### Today’s weather and live power

The **Right now** weather chip includes current temperature, forecast high and low, hourly cloud cover and daylight times in Home Assistant's timezone. Missing cloud hours stay blank and the average is marked partial. When a refresh fails, same-day values can remain visible with an out-of-date notice. The daylight section works without a weather entity. Connected mobile apps can show these details when the integration provides them.

To add a location label to the weather summary, open **Settings → Devices & services → PowerSync → Configure → Advanced settings → Weather & solar forecast** and enter a **Weather display location**. Use a suburb, home name or any label you prefer. Leave the field blank to hide the label. Weather comes from the selected Home Assistant weather entity, and daylight times use Home Assistant's home location.

<a id="right-now-details-v2121908"></a>

### Right now details

From v2.12.1908, the Solar, Home, Battery and Grid readings in **Right now** are buttons, as in the mobile app. Select one to see its live value, a day of power or a rolling week, month or year of energy (use the arrows to go back), the totals for that period, and links to related cards such as **Battery health** or **Tariff today**. Where the inverter reports its solar strings, Solar also lists each string's power now and, in the Day view, the energy it generated. Powerwall strings show power only. Grid shows import above the line and export below; Battery shows discharge above and charge below. Day power comes from the Home Assistant recorder and energy from the integration's calendar history, using Home Assistant's timezone. If part of a period can't be loaded, or Home Assistant has no long-term statistics for it, the totals are marked incomplete. Up to two cars plugged in at home also appear as tiles; select one to jump to **Car charging**.

### Solar and load forecast

The **Solar and load forecast** shows the solar your panels are forecast to produce, including any solar the plan expects to curtail (from v2.12.1908), so the line no longer dips to the home load at midday.

From v2.12.1927 the plan books curtailment only where it would really happen: when export earnings are negative or an export limit leaves nowhere else for the solar to go. Spare solar that would export at 0c (for example during a free import window with a full battery) is planned as export, matching automatic Solar Curtailment, which leaves export on at exactly 0c by default. The **System Curtailment** band no longer shows scattered curtailed slots in those hours.

### Mobile Energy Summary

Day, Week, Month and Year use the integration's calendar-history energy rows. For non-Tesla dynamic tariffs, longer-period import costs and export earnings are estimates using the period totals and current tariff schedule. Use your retailer's bill for settled amounts.

**Self-Use** is shown only when the source supplies a measured solar destination split. Aggregate exports can include battery discharge and cannot establish how much solar was consumed at home.

## Read price and energy charts

### Today's Prices and the TOU Model

| Chart | What it measures or models |
| --- | --- |
| **Actual Prices - Today** | Recorder observations since midnight in Home Assistant's timezone. Gaps remain blank and observed spikes and negative prices remain visible. |
| **TOU Schedule** | A tariff model that can repeat rates or show tomorrow's model before its Now marker. |
| **LP Forecast - Import & Export Prices (48h)** | Future prices used by the optimizer. |
| **Tariff today** | Named periods and their import and export rates. For AGL Battery Rewards, check the Export column for the reward period even when the import rate is shared with another period. |

### Buy and Sell Prices on the Energy Chart

On **Energy - 24 Hours**, choose the **Buy Price** or **Sell Price** legend button to display that line. Both start hidden and use a separate price scale. The chart follows the local calendar day, including daylight-saving changes. Observed prices stop at now. If Recorder history is unavailable, only a current reading with a known observation time can appear.

<a id="redesigned-graph-tooltips-v2121560"></a>

### Read graph values and times

Hover or tap a graph to see its values. With keyboard focus, use the arrow keys to move and Escape to dismiss the tooltip. **Planned battery power** shows charge as positive and can omit overlapping time labels. Use the tooltip for the exact slot time.

## Solar charging and Super Export in the optimizer plan

**Solar charge** can begin before the **Next control** marker. When the plan identifies both sources, a mixed window shows total charging energy and its grid-backed portion. Only the grid-backed portion contributes to the charging cost shown.

## Current GloBird export value

**Tariff today** shows the base rates and the configured **Super Export offer**, including its local window and daily eligible kWh shared by solar and battery. The **Optimizer plan** shows available premium kWh and adds **Planned export value (quota applies)** for eligible planned energy. It uses the base rate for energy beyond the allowance. Past price history keeps the observed base tariff.

**Right now** estimates current export value from the active window and measured allowance. It keeps a higher base rate and shows **bonus unknown** when allowance history is incomplete or stale. Use the retailer's statement for settled results. [GloBird](Provider-GloBird)

<a id="configure-dashboard-settings-v2121568"></a>

## Configure dashboard settings

Select the label or chevron to open a setting's editor. The adjacent toggle changes the feature state. Save applies changed fields, Cancel or Escape discards edits, and failed saves keep the draft open.

| Editor | Options |
| --- | --- |
| **Smart Optimization** | Supported inputs, import/export limits, grid charging and EV preferences |
| **Apply recommended reserve** | Manual export floor used when automatic reserve is off |
| **Cost neutral** | Daily supply charge |
| **Charge by time** | Charge target and local deadline |
| **Car charging > Modes > Solar Surplus > Configure solar charging** | Battery and price thresholds, buffer, delays and vehicle preferences |
| **Auto update** | Local time for scheduled updates. An administrator must save time changes. |

Use the **Solar Surplus** mode control for automatic charging. **Solar Only** selects the source for a session started with **Start**. With a grid source, **Keep home battery for the house** stops the home battery supplying the car during that session. [EV charging](EV-Smart-Charging)

## Use manual controls

### Duration Selectors

Choose the duration before starting **Charge** or **Discharge**. The integration creates the duration selectors automatically.

### Power Limit

Where supported, set **Battery controls > Power limit**, then choose **Charge** or **Discharge** and confirm. The slider saves when you release it or change the value with the keyboard. **0 = Max** requests the greatest rate allowed by the system. The slider is disabled when its entity is unavailable.

### Tesla manual power targets

With a paired Powerwall and LAN gateway, charge kW targets battery input and discharge kW targets grid export. Home load and solar affect how much the battery must discharge to achieve the export target. Read the entity attributes for the current charge and export limits. [Paired Powerwall power targets](https://github.com/bolagnaise/PowerSync/blob/main/docs/powerwall-local-dispatch.md)

In **Advanced battery controls > Battery power and targets**, the dashboard prefills your last successfully applied mode, watts, maximum duration, and target percentage for that PowerSync entry in this browser. Review and confirm each new target. Select **Replace an active battery target** when you intend to replace a running target.

<a id="battery-command-progress-v2121563"></a>

### Battery command progress

**Starting charge…** or **Starting discharge…** means acknowledgement is pending. The active duration shows once the request is accepted. **Restoring…** means cleanup is still in progress. **Right now** and **Battery controls** label the request **Optimiser control**, **Manual override**, **Automation control** or **Price spike control** when the source is known. Otherwise they show **Battery control active**. Compare Battery Power, Grid Power and device readback to verify the outcome, including when settling remains pending after Restore.

<a id="solar-inverter-controls-v2121659"></a>

### Solar inverter controls

On the **AC inverter** card, tap **Load Follow**, **Stop** or **Restore** twice to confirm. Load Follow requests load following or zero export according to the device. Stop requests zero output and Restore requests normal operation. Controls are disabled for unknown, unavailable, offline or error status. Check inverter readback and measured generation afterward. [AC inverter curtailment](AC-Inverter-Curtailment)

## Battery Health

The **Battery Health** card uses `sensor.power_sync_battery_health` when a supported connection exposes state of health. A paired Powerwall can use its local battery-health data. A Tesla capacity sensor can supply the fallback below. [Battery Health sensor](Sensors#battery-health)

## Blueprints

### Battery Health from Capacity Sensor (Tesla)

Import the blueprint and supply the capacity sensor, its unit (kWh or Wh), the original total capacity in Wh and the number of batteries. Use your system's original rated capacity. The blueprint reads capacity every six hours and calls `power_sync.sync_battery_health`.

[Import the Home Assistant blueprint](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/bolagnaise/PowerSync/blob/main/blueprints/battery_health_from_powerwall_capacity_sensor.yaml)

## Today so far: average net energy cost

The dashboard divides net electricity cost by household energy use. Net cost includes the configured supply charge and subtracts export earnings and applicable credits. The optimizer accounts for battery acquisition cost separately.

When EV charging is configured, the card also lists **EV charged**: energy delivered to your vehicles since midnight, from `sensor.power_sync_ev_energy_today`. It counts charging that PowerSync recorded in a charging session, including Tesla charging it observed but did not start.

## Refer friends

HA administrators can copy their paired account's referral code or link and check rewards in **Refer friends**. If no code is available, check pairing and refresh the card. Cached information is labelled. [Referral rewards and billing rules](HA-Optimiser-Access#refer-friends)
