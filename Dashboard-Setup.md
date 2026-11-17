# Dashboard Setup

## Solar inverter controls (v2.12.1659+)

The **AC inverter** card provides **Load Follow**, **Stop** and **Restore** directly in the dashboard without requiring the HACS button-card. Load Follow requests home-load following or zero export, depending on the inverter; Stop requests zero output; Restore returns normal operation.

Tap an action twice to confirm. Controls are disabled when inverter status is unknown, unavailable, offline or in error. A sent request does not confirm a physical change: check inverter status and measured solar power. Update through HACS, restart Home Assistant and refresh the dashboard.

The **Tariff today** card matches period names to both the import and export rates. For AGL Battery Rewards, an ordinary period that shares the reward period's import price keeps its own name; check the Export column for the reward rate and its hours.

## Current GloBird export value

The **Optimizer plan** graph keeps **Base export price** visible and adds a
separate **Planned export value (quota applies)** line when the plan includes
Super Export. This uses the same shared allowance as the plan's earnings,
including partly used intervals, and returns to the base rate after that
allowance is used. Past price history remains the recorded base tariff.

Both the plan and **Tariff today** show the configured **Super Export offer**:
total rate, window in site time, and the first eligible kWh per day shared by
solar and battery export. This describes a conditional offer, not a guarantee
that unused allowance remains. The tariff table retains the base rates.

Update through HACS, restart Home Assistant and refresh the dashboard.

The **Right now** card includes the configured Super Export rate while the local
bonus window is active and measured premium allowance remains. For a plan set to
15c/kWh for the first 15 kWh, it shows 15c/kWh, then returns to the base feed-in
rate when that shared solar-and-battery export allowance is exhausted. A higher
base rate is retained.

If allowance history is incomplete or stale, the card labels the base rate and
shows **bonus unknown**. This is an estimated current value; it does not confirm
the retailer's bill or a battery command.

[Configuration index](Configuration) · [Battery connections](Battery-System-Setup)

PowerSync includes an **auto-generated Lovelace dashboard** that adapts to your configuration. The dashboard checks which entities exist and only builds cards for features you have set up.

## Self-consumption and current battery flow (v2.12.1582+)

Self-consumption allows surplus solar to charge the battery. The main status
heading uses measured battery power to show charging, powering the home or idle
while this control is active. When that reading is unavailable, the heading says
only that self-consumption is enabled.

The optimizer plan labels its selected action **Current control**. This describes
the control, while the live power tiles show the measured flows. A self-consumption
control can therefore appear alongside a **Solar charge** plan and a charging
battery. Update through HACS, restart Home Assistant and refresh the dashboard.

## Solar charging and Super Export in the optimizer plan

The battery band and upcoming windows distinguish **Solar charge** from charging
that uses the grid. **Next control** shows the next planned control action; natural
solar charging can begin earlier. Charging costs apply only to the grid-backed
share when the plan provides that source data. A mixed window shows both total
battery energy and the portion from the grid.

For GloBird ZeroHero, the plan shows the configured **Super Export bonus cap** and
the allowance remaining today. This is a daily premium-rate allowance, not a
limit on total export. Window earnings use the available premium allowance shared
by battery and natural solar export; additional energy can earn the base rate.

After updating through HACS, restart Home Assistant and refresh the dashboard.

## Redesigned graph tooltips (v2.12.1560+)

Hover over or tap **Prices today**, **Energy since midnight**, **Load forecast**, **Planned battery power**, or **Solar and load forecast** to read the time and values. You can also focus the graph and use the left and right arrow keys; press Escape to dismiss the tooltip. Power values use kW, prices use your tariff’s minor currency unit per kWh, and battery power above zero means charging. Update through HACS, restart Home Assistant, and hard-refresh your browser to load the fix.

The **Planned battery power** graph leaves out time labels that would overlap, including midnight close to the start of the plan. Labels adapt to the card width; hover, tap, or use the arrow keys to see the exact time for any bar.

## Configure dashboard settings (v2.12.1568+)

Settings with a chevron open a configuration popup when you select their name or description. The toggle beside each setting still turns the feature on or off directly. The popup uses the dashboard's colours, fonts, borders and controls in both light and dark themes.

- **Smart Optimization** opens battery planning inputs, import/export limits, grid charging and EV-plan preferences supported by your installation.
- **Apply recommended reserve** opens the manual export floor used when automatic reserve is off.
- **Cost neutral** opens the daily supply charge.
- **Charge by time** opens the target charge level and local deadline.
- **Configure solar charging**, under **Car charging → Modes → Solar Surplus**, opens battery and price thresholds, buffer, delays and multiple-car preferences. The existing mode control remains the place to enable automatic charging.
- **Auto update** opens the scheduled local update time. An administrator must save schedule changes. Changing the time keeps the enabled state and other settings intact; it does not reload the integration.

Only the options you change are saved. Cancel or Escape discards your draft. Failed saves remain open with an error so you can retry. Controls that have no additional options remain simple toggles.

**Solar Only** selects the source for a session started with **Start**. Automatic **Solar Surplus** charging is enabled under **Car charging → Modes → Solar Surplus**; the duplicate Optimizer settings switch has been removed.

Update through HACS, restart Home Assistant and refresh the dashboard to load these controls.

## HACS Frontend Cards

PowerSync bundles the dashboard strategy, price charts, and animated energy-flow card. Install these via HACS > Frontend only where noted:

- `button-card` — Required for compact control and status tiles
- `power-flow-card-plus` — Optional fallback/additional power-flow card for custom dashboards

### Optional: Tesla-Style Energy Flow (v2.6.5+)

This used to require the external `tesla-style-solar-power-card` HACS card. Current PowerSync releases no longer use that external card for the auto-generated dashboard.

PowerSync now registers its own built-in `custom:power-sync-energy-flow` card and uses it automatically for the dashboard power-flow scene, with full entity mapping including:
- Core sensors (solar, grid, battery, home load)
- EV charging power (when EV is configured)
- Individual PV arrays (when available)
- Weather entity for dynamic backgrounds
- Sun entity for day/night theming

You do not need to install `tesla-style-solar-power-card` for the PowerSync dashboard. `power-flow-card-plus` remains optional for custom dashboards and as a legacy fallback path.

The energy-flow animation illustrates allocations from the site power readings; it does not measure which source supplies each device. Solar is allocated to household load first. Where EV power is shown separately, the Home figure excludes that EV draw, while Tesla may include it in Home. A missing animated branch alone does not establish that charging has stopped.

## Installation

The dashboard is auto-created when PowerSync loads. It appears in your sidebar as **PowerSync**.

**No manual YAML configuration is required.** All cards are built dynamically based on your configured entities.

If you don't see it:
1. Ensure `button-card` is installed
2. Restart Home Assistant
3. Check Settings > Dashboards — "PowerSync" should appear

## Built-In PowerSync Panel

The integration also registers a built-in PowerSync panel served from the integration frontend. It provides PowerSync-native views for live status, controls, optimizer settings, tariff/price charts, EV charging, and the animated energy-flow scene. The panel uses the same entities and HTTP endpoints as the mobile app, so sections appear only when the matching feature is configured.

The **24-Hour Optimizer Plan** card identifies an expired HA optimiser licence, Smart Optimization disabled in settings, recovery pending, or a required manual Resume. It hides an old plan while automatic control is stopped or its status cannot be refreshed. Open PowerSync integration options → **HA optimiser access** to restore access or Resume when prompted.

For the energy-flow scene, optional weather and PV string entities are auto-detected where possible. Tesla local pairing adds off-grid controls and Powerwall block health details when available.

The generated energy-flow picture shows up to two distinct vehicles that are home and plugged in, including cars waiting to charge. Each car keeps its own name, battery level and measured power; selecting a different car in the charging controls does not change which cars appear in the picture. Unknown power appears as `--`. Custom standalone energy-flow cards can continue using their configured EV entities. After updating PowerSync and restarting Home Assistant, refresh the browser to load the updated picture.

For a standalone Zaptec charger, the picture can show the battery percentage from a connected BYD discovered through the BYD Home Assistant integration. Automatic matching requires one BYD and no competing EV loadpoint; shared charger profiles use their explicitly selected vehicle. Unavailable battery readings or ambiguous vehicle associations remain `--%`. This display uses existing Home Assistant readings and does not change charging control.

### Mobile Energy Summary

The mobile dashboard's Day, Week, Month, and Year tabs use the integration's calendar-history energy rows. For non-Tesla systems with a dynamic tariff, longer-period import cost and export earnings are estimates based on those period energy totals and the current half-hour tariff schedule; they are not historical invoice totals.

Self-Use is shown only when the energy source provides a real solar destination split. If a battery system reports only aggregate solar and grid export, the app shows an em dash because total grid export can include battery discharge and cannot be used to calculate solar self-use accurately.

### Dashboard Sections

The dashboard includes feature sections that are shown only when the relevant entities exist:

| Section | When It Appears |
|---------|-----------------|
| Price Gauges | Price sensors exist |
| Battery Controls | Battery system configured |
| Smart Optimizer | Optimizer enabled |
| Power Flow | Core power sensors |
| Actual Prices - Today | Current import price sensor exists, including when a TOU schedule is available |
| TOU Schedule | TOU tariff synced |
| LP Forecast Summary | Smart Optimizer active |
| LP Solar/Load Chart | Forecast sensors exist |
| LP Price Chart | Price forecast sensors exist |
| Solar Curtailment | Curtailment configured |
| AC Inverter Controls | AC inverter configured |
| FoxESS Sensors | FoxESS battery system |
| Battery Health | Health sensor available |
| Energy Charts | Daily energy sensors |
| Demand Charge | Demand tracking enabled |
| AEMO Spike | Spike detection configured |
| Amber Usage | Amber metered usage tracking enabled |
| Tesla Local | Powerwall local pairing configured |
| EV Charging | EV smart charging configured |

### Today's Prices and the TOU Model

**Actual Prices - Today** shows recorded import and export prices from midnight in Home Assistant's configured timezone to now. The blue dashed **Now** line marks the current time; future hours remain blank. Earlier spikes and negative prices stay visible independently of changes to the TOU model. Hover or touch the graph for prices at a recorded time.

The graph uses Home Assistant recorder history. If history is unavailable or incomplete, it shows only available observations; it does not reconstruct past prices from the current tariff or forecast. Recorded sensor prices are not settled bill amounts.

**TOU Schedule** remains a separate tariff model. Hours before its now line can contain tomorrow's model or repeated prices used to fill the schedule, so they should not be read as today's price history. The **LP Forecast - Import & Export Prices (48h)** chart shows the optimizer's future price inputs.

Update PowerSync through HACS, restart Home Assistant, and refresh the PowerSync dashboard to load the new graph.

### Buy and Sell Prices on the Energy Chart

The **Energy - 24 Hours** card includes optional **Buy Price** and **Sell Price** lines when the matching price sensors exist. Both start hidden. Select either legend button to show or hide that line; the buttons also work with a keyboard. Your choice stays in place while the card is open, and a newly opened card starts with prices hidden.

Prices use their own scale alongside power in kW and battery level in percent. The chart covers the current calendar day in Home Assistant's configured timezone, including daylight-saving changes. Price lines use recorder observations and the current sensor reading, preserve negative prices, and stop at now. If recorder history is unavailable, the card shows only a current price with a known observation time; it does not reconstruct earlier prices or show a future tariff schedule.

## Duration Selectors

The Force Charge and Force Discharge duration selectors are created automatically by the integration. No manual helper setup is required.

## Power Limit

Where manual power control is available, **Battery controls → Power limit** uses a slider with a live kW readout. Drag to the desired value; the selection is saved when you release the slider. You can also use the keyboard arrow keys.

**0 = Max** uses the fastest rate allowed by the system. The slider follows the power entity's range and increments and is disabled when that entity is unavailable. Choose **Charge** or **Discharge** and confirm to start the manual action at the selected power.

## Battery Health

The Battery Health sensor (`sensor.power_sync_battery_health`) shows your battery's state of health as a percentage. How it gets populated depends on your battery system:

- **Sungrow, Sigenergy, GoodWe, AlphaESS, ESY Sunhome, FoxESS H3 Smart, Neovolt/Bytewatt when exposed by the upstream integration** — State of health is read automatically. No setup required.
- **Tesla** — Complete Powerwall Local Control pairing for the TEDAPI/BMS health path, or use the capacity sensor blueprint below as a fallback.
- **FoxESS (H1/H3/H3-Pro/KH), Solax Hybrid, SAJ H2/HS2** — Not available; the sensor shows "Unknown".

See [Battery System Setup](Battery-System-Setup#powerwall-local-control-pairing) for Powerwall pairing and [Sensors](Sensors#battery-health) for full sensor details.

## Blueprints

### Battery Health from Capacity Sensor (Tesla)

If your Tesla Powerwall exposes a capacity sensor, you can use this blueprint to sync battery health data into PowerSync. It reads the current capacity, calculates degradation against the manufacturer spec, and calls `power_sync.sync_battery_health` every 6 hours.

> **Note:** Sungrow, Sigenergy, GoodWe, AlphaESS, ESY Sunhome, and FoxESS H3 Smart users don't need this blueprint — state of health is read directly from the inverter.

**Import:**

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/bolagnaise/PowerSync/blob/main/blueprints/battery_health_from_powerwall_capacity_sensor.yaml)

Or manually: **Settings > Automations & Scenes > Blueprints > Import Blueprint** and paste:

```
https://github.com/bolagnaise/PowerSync/blob/main/blueprints/battery_health_from_powerwall_capacity_sensor.yaml
```

**Configuration:**

| Setting | Description | Example |
|---------|-------------|---------|
| **Capacity sensor** | Sensor reporting current battery capacity | `sensor.powerwall_capacity` |
| **Capacity sensor unit** | Whether the sensor reports in kWh or Wh | `kwh` |
| **Original capacity (Wh)** | Manufacturer spec total capacity | `13500` (1x Powerwall), `27000` (2x) |
| **Battery count** | Number of batteries (reporting only) | `1` |

### Tesla manual power targets

A paired Powerwall with a LAN gateway address supports a Force Power slider for timed controls. Charge kW means battery input; discharge kW means grid export, with home load and solar included in the battery command. Site limits update automatically from local telemetry. The shared HA slider covers both directions; each command enforces its own limit. The mobile HA controls also refresh their bounds from the integration. PowerSync Cloud uses separate charge-input and grid-export sliders through Tesla's Internet relay. Spread Import and Spread Export are HA-only features.

## Battery command progress (v2.12.1563)

The battery controls and status summary show **Starting charge…** or **Starting discharge…** while a request awaits acknowledgement, then show the active duration. During cleanup they show **Restoring…** instead of the previous force-action countdown. Local V1R publishes pending requests before waiting for the gateway.

**Right now** and **Battery controls** identify the recorded command source: **Optimiser control**, **Manual override**, **Automation control**, or **Price spike control**. An optimiser-started charge or discharge is no longer labelled as a manual command. If the source is missing or unrecognised, the cards show **Battery control active**. The remaining time describes the current command and can change when the optimiser replans.

A manual Restore no longer reports failure solely because Native Max settings were restored while physical settling is still being checked. Control ownership and recovery remain held until verification finishes; settings and readback failures still report an error. Check measured Battery Power and Grid Power to confirm physical behaviour.

### Today’s weather and live power

The Right now weather chip shows the site’s current temperature, forecast high and low, cloud cover by hour, and today’s dawn, sunrise, sunset and dusk. Times use Home Assistant’s timezone. Missing cloud hours are shown as gaps and a partial average; hourly temperature ranges are labelled as estimates from available forecasts. Failed forecast refreshes retain same-day values with an out-of-date notice and retry after a minute. No weather entity is required for the daylight section.

The iOS and Android apps show the same weather details for Home Assistant connections after updating the integration and app. Older integrations hide the chip. Self-consumption status describes measured solar and battery flow, including solar powering the home while charging the battery. Energy-flow backgrounds without a car hide its labels.

## Today so far: average net energy cost

The average is net electricity cost divided by the energy used at home. Net cost includes the configured supply charge and subtracts export earnings and applicable credits. It is not the tariff paid for grid imports or the acquisition cost of energy stored in the battery.

Solar and free-window battery charging can therefore coexist with a positive household average. The stored-battery acquisition guard uses its separate tracked energy inventory.

## Refer friends

HA administrators can use the **Refer friends** dashboard card to copy their
paired account's referral code or link, check the annual reward count, refresh
its status, or open the account's referral page. Pair through **HA optimiser
access** first if a code is unavailable. Cached information is labelled when
it cannot refresh; this does not change optimiser access.

See [Referral rewards](HA-Optimiser-Access#refer-friends) for first-payment,
free-month activation and billing rules. Update through HACS, restart Home
Assistant and refresh the dashboard to load the new card.
