# Smart Optimization

> [!WARNING]
> **The built-in optimizer is actively under development.** Expect occasional bugs, unexpected schedules, and behaviour that doesn't match your expectations — especially on less common tariffs, battery configurations, or edge-case scenarios. If the optimizer does something you didn't expect, please report it on [Discord](https://discord.gg/eaWDWxEWE3) with your tariff details and the action plan it generated. Your reports directly improve the algorithm.

> **Important:** Solar forecasting must be configured for accurate scheduling — install a supported Home Assistant forecast integration such as [Solcast Solar](https://github.com/BJReplay/ha-solcast-solar), [Open-Meteo Solar Forecast](https://github.com/rany2/ha-open-meteo-solar-forecast), or [Volcast](https://github.com/volter-labs/volcast-ha-integration), or enter your Solcast API key directly in PowerSync's Weather & Solar Forecast settings. Select the installed provider in PowerSync. Without solar forecast data, the optimizer cannot see when solar will be available and will make purely price-based decisions — which can result in unnecessary grid imports even when solar is available.

PowerSync includes a built-in optimizer that calculates the optimal battery charge/discharge schedule based on electricity prices, solar forecasts, and load patterns. No external tools or additional HACS integrations are required.

For **Custom / external controller** battery systems, Smart Optimization is planner-only. PowerSync reads the Home Assistant entities selected during Battery System setup, generates the same plan and optimizer sensors, and keeps monitoring mode enabled so no battery or inverter commands are sent. Use your existing controller or automations if you want to act on those decisions.

## HA optimiser access

The HA optimiser runs locally and uses PowerSync to verify a separate subscription: A$4/month directly, or a qualifying recurring GitHub sponsorship of at least US$3/month while active. Existing US$4/month and higher sponsors are included. Monitoring, dashboards and manual controls remain free; a PowerSync Cloud subscription does not include HA optimiser access.

Direct signup requires a card and provides one seven-day HA trial, then automatic A$4 monthly billing until cancelled. The trial starts at completed signup, independently of the existing-user transition. GitHub sponsorship starts paying immediately and has no HA trial. Paid HA subscriptions and qualifying sponsors include priority HA support without a response-time guarantee.

Open the integration options and choose **Optimiser access** → **Start pairing**. Sign in on the [HA account page](https://powersync.cc/app/ha), choose one payment option or link your sponsoring GitHub account, and approve your own temporary code. Return to HA and choose **Finish pairing**. After an access gap, refresh and explicitly **Resume optimisation** for the intended entry. [Full setup and cancellation guide](https://powersync.cc/ha-optimiser).

Subscription enforcement begins on **23 October 2026 at 00:00 UTC (11:00 am AEDT)**. Sign up and pair your HA installation before then. This is a fixed deadline; reinstalling and pairing do not change it. Removing the integration or unlinking GitHub/Discord does not cancel payments. Use the billing portal or GitHub Sponsors to cancel.

## How It Works

The optimizer finds the cheapest way to run your home over the next 48 hours. It works out:

- When to charge the battery (cheapest grid periods, or from solar)
- When to discharge or export (highest price periods)
- When to leave the battery alone (when it's not worth the round-trip losses)

It runs every 5 minutes, updating the plan as prices and solar forecasts change.

## Action Model

| Action | What It Does | When It's Used |
|--------|-------------|----------------|
| **CHARGE** | Force charge battery from grid | Cheap import periods (overnight off-peak) |
| **EXPORT** | Force discharge battery to grid | Expensive export periods (evening peak) |
| **IDLE** | Hold battery at current level | Grid is cheaper than the battery round-trip |
| **SELF_CONSUMPTION** | Battery operates naturally | Solar hours, moderate prices |
| **OFF_GRID** | Physically disconnect from grid (Tesla only) | Negative export prices — avoids paying to export |

The charging plan's grid import and export include solar, battery charging and
discharging, household use, and planned EV charging. When the battery serves the
home while exporting, household use is counted once: for example, 6 kW of
battery discharge serving a 1 kW home load leaves 5 kW for grid export. These
are forecast values; use current power readings to confirm actual grid flow.

When import and export prices are equal, the optimizer may deliberately hold
SOC earlier in the price window and grid-charge later in that same window.
PowerSync keeps that planned hold as **IDLE** so mode projection does not invent
an avoidable discharge-and-recharge cycle. A later solar-only charge does not
trigger this rule, and configurations that disable idle still use
**SELF_CONSUMPTION** as requested.

### Charge By Time fallback plans

When PowerSync uses a fallback plan, Charge By Time includes unused forecast
solar that the battery can absorb after serving the house. This allows
household self-consumption before the deadline when later solar can still
reach the selected battery level on time. The extra solar charging is included
in the planned battery power, battery level, and grid flows.

Holds remain necessary when solar availability, charge-rate limits, charging
restrictions, or manual controls prevent enough recharging. Forecast changes
can change the plan; current inverter readings establish actual charging.
Warnings about an earlier unsuccessful calculation can still appear when
PowerSync produces a fallback plan.

## Features

| Feature | Description |
|---------|-------------|
| 48-Hour Planning | Plans battery actions for the next 48 hours |
| 5-Minute Resolution | Fine-grained control throughout the day |
| Solar Integration | Uses Solcast, Open-Meteo, or Volcast forecast data for solar predictions |
| Load Forecasting | Learns household load from Home Assistant recorder history |
| Price Integration | Works with Amber, Localvolts, Octopus, Flow Power, EPEX, AEMO, NZ TOU, and custom TOU tariffs |
| EV Load Awareness | Incorporates planned EV charging into the load forecast |
| Daily Cost Tracking | Actual cost (midnight to now) + predicted cost (now to midnight) |
| Cost Neutral Goal | Optionally exports enough battery energy to offset today's supply and import costs, then preserves remaining battery energy for the home |
| Zero Setup | Built-in — no external integrations needed beyond a supported solar forecast source |
| Off-Grid Curtailment | Automatically islands the Powerwall during negative export prices (opt-in, Tesla only) |

## Optimization Settings

These settings are available during setup and later under **Settings > Devices & Services > PowerSync > Configure > Optimization**.

| Setting | What It Controls |
|---------|------------------|
| **Optimization mode** | Selects Smart Optimization or the battery's native/default behavior |
| **Enable Smart Optimization** | Turns the LP optimizer on or off without deleting saved optimizer settings |
| **Cost Neutral** | Allows discretionary battery export until today's fixed supply charge and import costs are offset by export credits |
| **Daily Supply Charge** | Your fixed electricity supply charge in major currency units per day, shown directly below Cost Neutral while that goal is enabled |
| **Auto-apply optimizer reserve** | Lets PowerSync adjust the software optimizer reserve floor from forecast recommendations |
| **Planned EV load forecast sensor** | Optional Home Assistant sensor whose `planned_load` attribute is added to the load forecast without controlling an EV charger |
| **Monitoring mode** | Blocks battery and inverter write commands while prices, sensors, forecasts, and plans keep updating |
| **Minimum discharge level** | Software reserve used by the LP and execution guard |
| **Hardware backup reserve** | Physical reserve written to supported batteries as a safety floor |
| **Battery capacity / maximum charge / maximum discharge** | Model values used by the optimizer and manual force controls |
| **Learn battery efficiency** | Learns effective AC round-trip efficiency from completed battery cycles and applies it to physical SOC planning |
| **Maximum grid import** | Optional total site import cap in kW. Set to `0` for no cap |
| **Allow grid charging** | When off, Smart Optimization can still use solar surplus but will not import grid energy just to charge the battery |
| **Spread export across window** | Smooths planned battery export across each eligible export window |
| **Spread import across window** | Smooths planned grid charging across same-price import windows |
| **Profit Max target time / SOC** | Defines when and how full the battery should be before known high-value export windows |

**Maximum grid import** is a site-level cap for total grid import, not a battery charge limit. When set, the optimizer keeps planned grid import at or below this value after accounting for forecast home load and solar generation. The battery's own maximum charge power remains separate, so available solar can still let the battery charge faster than the grid-only headroom would allow.

Smart Schedule also passes this configured limit to the live EV controller. The controller uses the lowest available positive ceiling from the EV session, optimizer, Tesla site and Home Power settings; an explicit session limit can reduce the ceiling but cannot raise it. The first Smart Schedule charging command checks live site headroom for every charger type and waits when telemetry is unavailable or the available power is below the charger's minimum current.

Deadline charging remains dynamically adjustable within the site import ceiling. Deadline sessions skip discretionary battery-charge reservation during initial and periodic control, including shared Tesla sessions, while preserving the vehicle's maximum-current setting. Whole-site power balancing uses site power telemetry. Optional per-phase current protection additionally requires fresh mains-current sensors in amps; a grid-power sensor in kW is not a phase-current sensor.

Monitoring mode is a control boundary, not a data boundary. It is useful for observing plans or debugging setup because PowerSync still refreshes tariffs and sensors, but it suppresses battery and inverter writes.

Custom / external controller systems always use this boundary. The selected telemetry entities still feed optimizer state, daily cost tracking, solar/load planning, and forecast sensors, but PowerSync never attempts hardware dispatch for that battery system.

### Auto-Apply Optimizer Reserve

**Auto-apply optimizer reserve** is an opt-in Smart Optimization switch that lets PowerSync adjust the software optimizer reserve floor from each forecast recommendation.

When enabled:

- PowerSync keeps **Optimizer Reserve** as the user's editable manual minimum.
- After each optimizer solve, PowerSync reads the forecast recommendation, clamps it so it is not below the **Hardware backup reserve**, applies it to the software optimizer reserve, and re-solves once with the new floor.
- The app shows the forecast-adjusted live floor separately as **Auto-Applied Reserve**. This value may move up or down as forecasts change without replacing the visible manual setting.
- If the user edits **Optimizer Reserve** while auto-apply is enabled, that edit becomes the new manual minimum before auto-tracking continues.
- With **Profit Max** enabled, auto-apply can still lower the live software floor when the forecast recommendation says home load is covered to the next charging opportunity. Profit Max forced export respects that live optimizer floor and must not project SOC below it.
- When an export window would otherwise leave too little energy for home load before the next charge opportunity, PowerSync can apply a higher export-only floor for that solve. The dashboard shows this separately as **Export Floor** so the global Auto Reserve value can stay low while planned export still stops at the higher home-load protection level.
- Because Auto-Applied Reserve is one live software floor, only export episodes that begin on the current local calendar day can raise it. Future-day episodes are recalculated when that day begins, so tomorrow's forecast load cannot block an eligible export today.

When disabled:

- PowerSync restores the active software floor to **Optimizer Reserve**.
- The saved manual value is kept for the next time auto-apply is enabled.
- The auto state and saved manual reserve survive Home Assistant restarts.

This setting only changes PowerSync's software optimizer floor. It does **not** write the hardware backup reserve, change the startup restore reserve, or call `power_sync.set_backup_reserve`. Keep using **Hardware backup reserve** when you want to change the battery's physical reserve for grid outages.

## Cost Neutral Mode (v2.12.997+; daily setting v2.12.1008+)

**Cost Neutral** is an opt-in Smart Optimization goal for users who want the battery to earn enough export credit to cover today's electricity costs without continuing to empty the battery purely for additional profit.

The daily target includes:

- The configured **Daily Supply Charge**.
- Grid import costs already incurred since local midnight.
- Same-day grid import costs predicted by the final optimizer plan.
- Export credits already earned and those predicted by the plan.

Once those costs are offset, PowerSync stops scheduling additional discretionary battery export and preserves the remaining energy for household self-consumption. Natural solar export is not capped: surplus solar can still flow to the grid after the target is met. The accounting resets at local midnight.

While the target is still uncovered, eligible positive-price slots may use battery energy above the optimizer's protected floor even when PowerSync's conservative stored-energy acquisition estimate is higher than the feed-in rate. That exception is limited to the remaining Cost Neutral amount; it does not turn on Profit Maximisation or bypass reserve, charging-deadline, site, or network constraints.

Cost Neutral prioritizes electricity costs before filling the battery in a free electricity window. It avoids unnecessary paid battery top-ups when the forecast can reach the free window without them, and applies the optimizer reserve to every planned battery export. It can still plan paid charging to meet an earlier Charge By Time target or to avoid more expensive electricity before the free window. Cost Neutral does not mean that all household grid imports are forbidden.

Cost Neutral remains subject to the normal optimizer safety and control boundaries, including optimizer and hardware reserve floors, site/network limits, export eligibility, Monitoring Mode, manual force controls, Charge By Time, and Spread Export. It is mutually exclusive with **Profit Maximisation**; enabling either goal disables the other in the same settings update.

### Configure Cost Neutral

In Home Assistant, open **Settings > Devices & Services > PowerSync > Configure > Optimization**, then under **Core Goals**:

1. Enable **Cost Neutral**.
2. Enter **Daily Supply Charge** in major currency units per day, such as `1.20` for AUD 1.20/day.
3. Save the settings. PowerSync immediately recalculates the plan.

In the PowerSync mobile app, open **Settings > Smart Optimization**. Cost Neutral appears under **Core Goals** when the connected PowerSync integration advertises support. **Daily Supply Charge** appears directly below it while Cost Neutral is enabled and uses the Home Assistant currency, for example `AUD/day`.

Daily Supply Charge is a fixed retailer charge, not a demand charge or a cents-per-kWh energy rate. New configurations should use the daily field. Existing installations that only have the legacy monthly supply-charge value continue to work: PowerSync converts it to a daily amount using the number of days in the current month when no positive daily value is configured.

## Off-Grid Curtailment in the Optimizer (v2.12.0+)

When enabled in Battery Setup > Local Control, the optimizer can physically disconnect the Powerwall from the grid during low-value export periods. This is a stronger curtailment method — the grid connection physically opens, guaranteeing zero export.

The optimizer identifies eligible periods where export value is below 1 c/kWh and projected SOC is near full, then groups them into runs of at least 15 minutes to avoid rapid reconnection cycling. A reconnect window is automatically inserted before any upcoming charge period.

**Requirements:**
- Tesla Powerwall with completed gateway pairing
- Off-grid curtailment enabled in Battery Setup > Local Control
- Optimizer enabled

**Safety gates:**
- SOC floor (default 40%) — won't go off-grid below this battery level
- Near-full battery gate — optimizer overlay only schedules off-grid curtailment when projected SOC is at least 98%
- Daily duration cap (default 6 hours)

When the optimizer is enabled, the independent curtailment loop is bypassed to prevent conflicts. If the optimizer is disabled, the independent curtailment loop still works.

Solar continues producing while off-grid — it charges the battery and powers the home. The battery is the sole backup when solar is insufficient, which is why the SOC floor is important.

---

## Confidence Decay (Dynamic Pricing Only)

When using dynamic pricing (Amber, Localvolts, AEMO, Octopus Agile/Flux, Flow Power, EPEX), the optimizer receives price forecasts up to 48 hours ahead. Near-term prices are accurate but far-future forecasts are speculative — a predicted 40c/kWh spike at 2am tomorrow might settle at 22c.

Without adjustment, the optimizer might charge overnight at 20c for a "spike" 18 hours away that never materialises, when cheaper midday solar charging is available in between.

**Confidence decay** pulls far-future above-median prices toward the median as they get further from now:

| Parameter | Value | Description |
|-----------|-------|-------------|
| **Horizon** | 6 hours; 12 hours with Profit Max | Prices within the horizon are unchanged; above-median prices beyond it are discounted |
| **Decay rate** | 0.15 | How quickly speculative prices are discounted beyond the horizon |

### Example

With a median of 21c/kWh and a raw forecast price of 30c/kWh:

| Hours ahead | Decayed price |
|-------------|---------------|
| 7h (just outside horizon) | **28.8c** |
| 10h | **25.9c** |
| 14h | **23.7c** |
| 24h | **21.6c** (nearly at average) |

### Asymmetric Decay

The decay is **asymmetric** — only above-median prices are decayed. Below-median (cheap) prices are preserved because cheap periods are structurally reliable: midday solar dumps and off-peak overnight rates are predictable, not speculative.

This keeps midday at 15c cheaper than overnight at 18c in the price model. It discounts distant spikes rather than removing them: a very large forecast can still influence charging and holds. Solar availability, forecast load, reserve constraints and Charge By Time also affect the result. The table above uses the normal 6-hour horizon; Profit Max starts decay after 12 hours.

> **Note:** Confidence decay is not applied to static TOU providers (GloBird, custom tariffs) where prices are known and fixed.

### Opt-in Amber Forecast Confidence

Amber users can enable [Amber Forecast Confidence](Amber-Forecast-Confidence) under **Battery & Forecast Inputs**. It discounts the premium above an ordinary-price band from the first future interval, using a provisional 90-minute half-life. It is off by default and replaces Amber export decay only when usable source metadata and ordinary-price samples are available. Import decay remains unchanged. Profit Max uses the same new weighting when this option is enabled.

Displayed and settlement prices remain intact. The setting can favour export sooner, but can also miss a higher later price and does not guarantee a partial hedge. Turning it off restores the existing six-/twelve-hour export-decay policy.

## Load Forecasting

Smart Optimization needs an estimate of future home load so it can decide whether stored battery energy is more valuable for household self-consumption or for export.

PowerSync uses load sources in this order:

1. **Home Assistant recorder history** — PowerSync builds its own load forecast from the configured or auto-detected home-load sensor.
2. **Simple fallback profile** — if no usable history exists, PowerSync falls back to a basic residential load curve based on the current load.

The local history model uses the last **30 days** of Home Assistant recorder data. It groups usage by local weekday, hour, and half-hour bucket, so Monday 7:30pm is compared mainly with previous Monday 7:30pm periods rather than with unrelated times of day.

To avoid overreacting to one unusual night, PowerSync applies several protections:

- Recent samples are weighted more heavily, with a 14-day half-life.
- Extreme high or low samples are clipped from buckets when enough history exists.
- Exact weekday/time buckets need at least two samples before they are trusted by themselves.
- A single exact sample is blended with similar weekday/weekend history rather than copied directly.
- If a bucket is missing, PowerSync falls back to same day type, then any day at the same time, then the overall robust average.
- A small smoothing pass removes sharp slot-to-slot jumps after the forecast is built.

If a Home Assistant weather entity is configured, PowerSync can also adjust load forecasts for temperature-sensitive usage such as air conditioning or heating. The temperature adjustment uses the same filtered history window as the load model.

Planned EV charging is added on top of the household load forecast before the LP solve, so the battery optimizer can plan around vehicle charging instead of competing with it.

If you have a read-only charger, a dumb EVSE, or an external automation such as Node-RED or MQTT that already decides when the car will charge, set **Planned EV load forecast sensor** under **Configure > Optimization**. This sensor is forecast-only: PowerSync reads its `planned_load` attribute, adds the load to `sensor.power_sync_lp_load_forecast`, and never starts, stops, or changes the charger.

Preferred window format:

```json
{
  "planned_load": [
    {
      "start": "2026-06-13T11:00:00+10:00",
      "end": "2026-06-13T14:00:00+10:00",
      "power_kw": 5.75
    }
  ]
}
```

Timestamped values are also supported:

```json
{
  "planned_load": {
    "2026-06-13T11:00:00+10:00": 5.75,
    "2026-06-13T14:00:00+10:00": 0
  }
}
```

Scalar timestamped values are treated as kW unless the sensor unit is watts. Unavailable sensors, malformed timestamps, negative values, and windows that have already ended are ignored. If controllable Smart EV Charging is also enabled, PowerSync adds both the managed EV schedule and this forecast-only overlay.

## Away Mode

Away Mode protects the load forecast from holiday or low-occupancy periods. Without it, an extended trip can fill the recorder history with very low consumption, causing the optimizer to underestimate normal evening and overnight load when you return.

Away Mode solves this in two stages:

**Stage 1 — Enable before you leave**
While the switch is on, PowerSync records the departure time. As the house sits empty, recent low-load history can still bias the optimizer toward exports rather than reserving battery for non-existent home load.

**Stage 2 — Disable when you get home**
Turning the switch off records your return time and starts a 7-day recovery status. The load forecaster excludes the away period from its 30-day history window, then uses the most recent normal data around it. As real post-return usage accumulates, it naturally replaces older pre-trip data. The visible recovery status ends after 7 days, while the away interval remains excluded from history until it ages out of the 30-day lookback.

> If you accidentally toggle the switch on and off within an hour, it is treated as a no-op and no recovery window starts.

### How to Use

```
switch.power_sync_away_mode
```

It appears under your PowerSync device in **Settings → Devices & Services → PowerSync → Configuration**.

1. **Before leaving:** turn the switch ON
2. **When you get home:** turn the switch OFF — recovery starts automatically
3. **After ~7 days:** the recovery status clears; the switch can be left off

### Recovery Status

While recovering, `sensor.power_sync_load_forecast_today_remaining` exposes these attributes:

| Attribute | Description |
|---|---|
| `away_in_recovery` | `true` during the 7-day recovery window |
| `away_recovery_remaining_hours` | Hours until the window closes automatically |
| `away_enabled_at` | ISO timestamp of departure |
| `away_disabled_at` | ISO timestamp of return |

> **Note:** Away mode affects the **load forecast** only. Solar forecasting uses weather/irradiance data and is unaffected.

---

## Profit Maximisation Mode (v2.12.1059+)

### Minimum battery export price and solar export

In **Settings > Devices & Services > PowerSync > Configure > Optimization**,
set **Minimum battery export price** to the lowest feed-in price at which the
optimizer may intentionally export stored battery energy. Enter c/kWh: `30`
means 30c/kWh. A price equal to the floor is eligible; `0` disables the extra
floor. Reserves, economic checks and site limits still apply.

The battery can still supply household loads, and solar surplus can still
export below this floor. For example, with a 30c battery floor, Profit Max can
export solar at 9c now and resume charging from solar at 3c later when its
supported charge-hold, export-limit and cheaper-replenishment checks pass.
An insufficient forecast or a Charge By Time deadline can prevent that hold.
Disable **Chip Mode** for this use case: its separate price suppression can
still block lower-price Solar Export.

The floor controls optimizer battery export, not user-owned manual force
controls or external controllers, and is not a physical zero-export guarantee.
`sensor.power_sync_optimization_status` exposes `battery_export_price_policy`
with the configured floor, evaluated price, permission and reason. The separate
`profit_max_solar_export` attributes explain solar eligibility and hold state.
A passing price check alone does not mean a command was sent or accepted.

### How Profit Max values stored energy

By default, the LP optimizer is conservative with stored battery energy. It still exports when the tariff makes export worthwhile, but it also values the battery charge left at the end of the planning horizon. That end-of-horizon value is the optimizer's "insurance" against bad solar forecasts, higher-than-expected overnight prices, or home load arriving after the visible export window.

**Profit Maximisation Mode** tells the LP to value near-term export revenue more than that future recharge insurance.

### Profit Max Off vs On

| Behaviour | Profit Max OFF | Profit Max ON |
|-----------|----------------|---------------|
| Main goal | Lowest bill with more SOC protection after the forecast horizon | Maximise high-value export opportunities, accepting more recharge risk |
| End-of-horizon battery value | Full terminal SOC weight (`1.0`) | Reduced terminal SOC weight (`0.3`) |
| What that means | Stored energy is treated as valuable, so the LP is reluctant to drain the battery unless the export margin is clearly worth it | Stored energy is treated as easier to replace, so the LP is more willing to discharge into strong export windows |
| Dynamic price confidence | Above-average prices beyond 6 hours are discounted toward the average | Above-average prices are trusted for 12 hours before decay starts |
| Flow Power Happy Hour | Happy Hour export prices are still shown and used, but the LP does not add a special "be full before Happy Hour" target | Makes the contractual export opportunity available and lowers future-SOC weighting; use Charge By Time for an explicit pre-window target |
| High-value solar export | Solar surplus follows the battery's normal self-consumption mode | On supported control paths, can hold charging at zero, export high-value solar directly, and replenish from a cheaper reachable interval later |
| GloBird FOUR4FREE | Uses the account tariff's import prices to avoid grid purchases while preserving more future SOC | Uses the same import costs, with lower future-SOC weighting when profitable export opportunities also exist |
| GloBird ZEROHERO | Works from the tariff's export-price schedule; low-value positive export rates can still invite small exports | More willing to spend battery energy in any positive export period, so set non-Super-Export periods to 0c if they should not trigger battery export |
| Grid charging before exports | Charges only when the normal LP economics choose it | More likely to charge ahead of a known export window if grid charging is allowed |
| Risk profile | Lower risk of finishing the day too empty | Higher risk of later grid import if solar underperforms or the next cheap charge period is missed |

### What Changes Internally

When the switch is **off**, PowerSync uses a terminal SOC weight of `1.0`. The LP compares export revenue against the estimated replacement cost of stored energy, including round-trip efficiency losses. This makes the schedule more likely to hold charge for the evening, overnight load, or the next day.

When the switch is **on**, PowerSync lowers that terminal SOC weight to `0.3`. The battery's future replacement value still exists, but it has much less influence. This makes exports more attractive and makes it easier for the LP to spend stored energy during high export periods.

For dynamic providers other than Flow Power, Profit Max also extends the confidence horizon from 6 hours to 12 hours. That means a high export price later today is discounted less aggressively, so the LP is more likely to plan around it instead of assuming it may disappear.

Flow Power is handled differently because Happy Hour is contractual rather than speculative. PowerSync does not apply confidence decay to the configured Flow Power export window. In Flow Power setup or options, choose the 17:30-19:30 or 17:30-21:30 window shown on the account's plan or energy price fact sheet. Profit Max makes that contractual export opportunity available, but it does not add a hidden pre-window target.

For an explicit pre-window fill, enable **Charge By Time** in **Settings > Devices & Services > PowerSync > Configure > Optimization** and set its target time and SOC. This is a user-selected deadline rather than a hidden Profit Max top-up.

GloBird ZEROHERO is not hard-coded like Flow Power. PowerSync follows the tariff schedule it reads from Tesla or the custom tariff configured in PowerSync. For ZEROHERO, set the Super Export window, commonly 6pm-9pm, to the boosted export value from the user's plan, and set export rates outside that window to 0c if those low feed-in periods should not trigger battery export. Profit Max can then help prioritise the special export window. For ZeroCharge, PowerSync turns the configured daily-average kWh allowance into one local calendar-month pool, counts every site import inside the free window against it, and caps the optimiser's free-import bonus at the remaining monthly capacity.

GloBird FOUR4FREE is also account-specific. Select automatic tariff discovery when Tesla or another complete imported source supplies the schedule; otherwise select manual/custom and enter the exact Welcome Pack periods and rates. In either mode, the LP receives the import price for each slot and treats battery energy used behind the meter as avoided import cost. It can still preserve charge for forecast load or a higher-cost period, and it cannot cross the optimizer floor, hardware reserve, or inverter limits.

### What Does Not Change

Profit Max does not remove the optimizer backup reserve or the hardware backup reserve. Those floors still apply. If Auto-apply optimizer reserve is enabled, the live forecast-tracked optimizer floor is the forced-export boundary, so Profit Max can only export down to the level the forecast bridge selected.

Profit Max does not allow battery export into negative or zero-value export slots. Solar surplus can still export normally, but intentional battery-to-grid export is only allowed where PowerSync has an allowed export slot, such as a positive sell price, Flow Power Happy Hour, Export Boost, or a joined Octopus Saving Session.

Profit Max does not override demand charge protection, grid charging disabled settings, inverter limits, SOC limits, or force-mode/manual actions.

On systems with a reversible, readable charge-only control, Profit Max can defer solar charging during a high feed-in-price interval and export that solar directly when a cheaper, reachable replenishment interval exists later in the 48-hour plan. This is built into Profit Max rather than exposed as another switch or target SOC.

The supported control paths are Sigenergy Modbus, Sungrow SH Modbus (including dual-inverter systems), FoxESS Modbus/entity/cloud variants with authoritative charge-limit readback, SolaX Modbus entities, Fronius Reserva/GEN24 Block Charging, and Neovolt No Battery Charge. Availability is checked for the actual configured variant before planning and again before hardware control. A supported family therefore remains on normal control when a required entity, device, current normal value, export limit, or verification readback is unavailable.

PowerSync persists the exact adapter version, every target, and each target's current normal value before changing hardware. It reports Solar Export only after every target verifies the charge block. Any preparation, write, verification, or restoration failure attempts normal restoration on every target and executes ordinary self-consumption. Incomplete cleanup remains persisted for retry and prevents another hold.

Tesla, GoodWe, AlphaESS, ESY Sunhome, SAJ H2, SolarEdge, Anker Solix, Custom controllers, and unsupported variants remain on normal control because their current PowerSync control surfaces do not provide a proven reversible, observable charge-only primitive. Monitoring mode remains write-free after cleaning any older hold. Provider charge blocks stay separate, and Charge By Time remains authoritative: replacement energy must be reachable before its deadline.

### When to Use It

Turn Profit Max **on** when you have a strong, predictable export window and you want the battery to prioritise that revenue. Good fits include Flow Power Happy Hour, GloBird ZEROHERO/Super Export when the tariff export rates are shaped correctly, and dynamic tariffs where export spikes are large and reasonably reliable.

Leave Profit Max **off** when you want a more conservative schedule, when solar forecasts are uncertain, when overnight recharge prices are volatile, when your battery capacity is small relative to evening load, or when you mainly care about avoiding imports rather than maximising export revenue.

### Account-specific export tiers

Select **Account-specific** in Flow Power electricity settings and enable **Configure custom export tiers** in Home Assistant. Enter the premium export rate, daily premium allowance in kWh, rate after that allowance, rate outside the export window, and the account's effective date.

Custom plans support one daily export window, with start and end times in 30-minute steps. The end must be later than the start; `24:00` is allowed as an end. Rates must be nonnegative, the allowance must be positive, and the premium rate cannot be lower than the rate after the allowance. For example, 16 kWh exported inside a window paying 30c/kWh for the first 15 kWh and 10c/kWh thereafter earns $4.60.

Only measured site exports inside the window consume the allowance. The allowance resets at local midnight and does not carry forward. Planned exports do not consume it. The optimizer values the remaining premium allowance separately from the rate available after it is exhausted. When telemetry cannot establish how much allowance remains, it conservatively uses the post-allowance rate until a safe baseline is available. A remaining allowance does not guarantee battery export: reserve, energy costs, export permissions and control ownership still apply.

Before the effective date, the saved legacy flat rate and window apply. Existing flat-rate accounts are not converted automatically. Reopening or saving unchanged settings preserves the contract and measured quota; changing contract terms invalidates incompatible quota state and requires a new baseline. Static tariffs uploaded to batteries contain the post-allowance and outside-window rates, because they cannot represent a cumulative daily premium.

### Example: Flow Power Happy Hour

With Profit Max **off**, the LP may decide that keeping SOC for later self-consumption is more valuable than fully emptying into Happy Hour, especially if the next cheap charge period is not obvious inside the horizon.

With Profit Max **on**, PowerSync makes the contractual Happy Hour export window available and is more willing to spend stored energy there. It does not force a pre-window fill or a hidden target SOC. Enable Charge By Time if the battery must reach a selected SOC before the window.

Users of any provider can enable **Disable idle mode** in **Settings > Devices & Services > PowerSync > Configure > Optimization**. This is a configuration-only option, not a Home Assistant switch. When enabled, Smart Optimization replaces planned `idle` hold actions with `self_consumption`, so the home load can keep using the battery instead of the optimizer holding SOC for later.

### Example: GloBird ZEROHERO

For GloBird ZEROHERO, the key setup is the export tariff shape. Use the user's own fact sheet, but a common current setup is:

| Period | Import price | Export price for LP |
|--------|--------------|---------------------|
| Free charge window, e.g. 11:00-14:00 | 0c/kWh if applicable | 0c/kWh |
| Super Export / ZEROHERO, e.g. 18:00-21:00 | Actual import rate | Boosted total export value, commonly 15c/kWh |
| All other periods | Actual import rate | 0c/kWh unless intentionally exporting for the ordinary FiT |

With that shape, the LP sees only the Super Export window as valuable battery-export time. Profit Max then lowers the future-SOC penalty, making the battery more willing to export during that window. If the user leaves the ordinary low FiT as a positive export price outside the window, PowerSync may export outside ZEROHERO because the LP sees those slots as valid export opportunities.

```
switch.power_sync_profit_max_mode
```

It appears under your PowerSync device in **Settings → Devices & Services → PowerSync → Configuration**.

> **Note:** Profit Max only helps static TOU plans when the tariff schedule exposes a meaningful export window. For GloBird ZEROHERO, that means positive export in the Super Export window and 0c export outside it. A flat positive FiT across the day gives the LP permission to export across the day.

---

## Spread Export Across Window

**Spread Export Across Window** is an optional Smart Optimization switch for supported batteries. When it is off, the optimizer keeps the existing behaviour: if the LP decides to export stored battery energy, PowerSync commands the export action at the configured maximum discharge/export power.

When the switch is on, PowerSync keeps the LP's total planned battery-export energy for each eligible export window, but spreads that energy evenly across the whole allowed window. For example, if the LP planned 5 kWh of battery export inside a 2-hour export window, PowerSync converts that window to a flat target of about 2.5 kW instead of exporting at maximum power for a shorter period.

This is useful when you want a smoother export profile across a known window such as Flow Power Happy Hour, GloBird ZEROHERO/Super Export, Export Boost, or another positive export-price period.

### Behaviour

- Default is off.
- Available in both normal Smart Optimization and Profit Max mode.
- Does not create extra export beyond the LP result; it only redistributes the planned export energy.
- Still respects the optimizer backup reserve, Auto Reserve export floor, hardware reserve, demand-window protection, export permissions, negative/zero export blocking, off-grid overlays, calibration guards, and manual force-mode ownership.
- The target is clamped to the configured maximum discharge/export power.

### Supported Batteries

The switch is shown only for batteries where PowerSync can send a target discharge/export power:

- GoodWe
- Sigenergy
- Sungrow
- FoxESS
- AlphaESS
- Solax
- SAJ H2/HS2
- Fronius Reserva
- Neovolt / Bytewatt
- Anker Solix direct Modbus or official HA bridge when writable controls are available

Tesla, ESY Sunhome, and telemetry-only Anker cloud bridge setups keep the existing max-rate or planner-only behaviour. Tesla export control is tariff/mode driven rather than a reliable target-watt dispatch path, ESY Sunhome is mode-only, and Anker cloud controls depend on unofficial cloud entities.

### How to Enable

For existing installations, go to **Settings > Devices & Services > PowerSync > Configure > Optimization** and enable **Spread export across window**.

PowerSync also creates a Home Assistant config switch on supported batteries:

```text
switch.power_sync_optimization_spread_export
```

It appears under your PowerSync device in **Settings -> Devices & Services -> PowerSync -> Configuration**.

---

## Spread Import Across Window

**Spread Import Across Window** is an optional Smart Optimization switch for supported batteries. When it is off, the optimizer keeps the existing behaviour: planned grid charging uses the configured maximum charge power where the LP asks for charge.

When the switch is on, PowerSync keeps the LP's total planned grid-charge energy for each same-price import window, but spreads that energy evenly across the whole window. For example, if the LP planned 4 kWh of grid charging inside a 2-hour off-peak period, PowerSync converts that window to a smoother target around 2 kW instead of charging at maximum power for a shorter burst.

This is useful for free or flat off-peak import windows where you want the battery to fill steadily rather than sprint at the start of the window.

### Behaviour

- Default is off.
- It only redistributes charge energy already planned by the LP.
- It does not spread through blocked slots, export/discharge slots, or different-price periods.
- It still respects grid-charge disabled settings, optimizer reserve, hardware reserve, battery capacity, maximum charge power, maximum grid import, demand-charge protection, and manual force-mode ownership.
- Free import slots can still be treated aggressively by the optimizer; Spread Import smooths the resulting planned energy where the battery supports target charge power.

### Supported Batteries

The switch is shown only for batteries where PowerSync can send a target charge power:

- GoodWe
- Sigenergy
- Sungrow
- FoxESS
- AlphaESS
- Solax
- Fronius Reserva
- Neovolt / Bytewatt
- SolarEdge
- Anker Solix direct Modbus or official HA bridge when writable controls are available

Tesla, ESY Sunhome, SAJ H2/HS2, and telemetry-only Anker cloud bridge setups do not use this spread-import path. Tesla control is tariff/mode driven, ESY Sunhome is mode-only, SAJ H2/HS2 uses percentage-based passive controls, and Anker cloud controls depend on unofficial cloud entities.

### How to Enable

For existing installations, go to **Settings > Devices & Services > PowerSync > Configure > Optimization** and enable **Spread import across window**.

PowerSync also creates a Home Assistant config switch on supported batteries:

```text
switch.power_sync_optimization_spread_import
```

---

## Disable Idle

**Disable idle mode** is available for every electricity provider, including Amber. Enable it under **Settings > Devices & Services > PowerSync > Configure > Optimization > Dispatch behaviour**, or in PowerSync Mobile's **Smart Optimization settings > Dispatch behaviour**. It is a configuration setting rather than a Home Assistant switch.

When it is off, the optimizer can plan `idle` to preserve SOC for a later opportunity while the home imports from the grid. With it on, PowerSync replaces every planned `idle` action with `self_consumption` before displaying or executing the schedule, so the battery can serve the house subject to its hardware reserve.

This takes precedence over Charge By Time holds. Spending stored energy on household load can make a later SOC target unreachable, and the plan must account for that consumption. It does not disable planned grid charging or guarantee no imports; use **Allow grid charging**, **Maximum grid-charge price**, or [Amber Spike Protection](Electricity-Providers#amber-spike-protection) for those charging restrictions.

---

## Hardware Backup Reserve (v2.5.0+)

The **hardware backup reserve** is a floor that supported battery hardware enforces independently of the optimizer. This is useful as a safety net — even if the optimizer schedules a full discharge, the hardware should not go below this level.

- Set via the mobile app: **Settings > Optimization > Reserve Levels > Hardware Backup Reserve**
- This value is written through `power_sync.set_backup_reserve` using the `percent` field
- The optimizer's backup reserve is a separate, software-level floor used during schedule planning
- If **Auto-apply optimizer reserve** is enabled, that software floor can change from forecast recommendations; the hardware reserve remains user controlled
- On Tesla Powerwall, PowerSync may initially align a reserve above the current SOC down to the current whole-percent SOC so self-consumption does not trigger an unintended grid charge. That temporary safety target is held for the rest of the optimizer session instead of following a falling SOC downward; disabling and re-enabling the optimizer starts a fresh alignment.
- Typically set the hardware reserve a few percent below the optimizer reserve as a safety margin
- ESY Sunhome and SAJ H2/HS2 do not expose backup reserve writes, so this hardware floor is not available on those systems
- Fronius Reserva exposes this when the upstream Fronius Modbus integration provides the Reserva minimum SOC entity
- Neovolt / Bytewatt exposes this when the upstream Neovolt integration provides the default discharging cutoff SOC entity
- SolarEdge exposes this when the upstream SolarEdge storage-control entity set includes a writable backup reserve or minimum SOC number
- Anker Solix direct X1 Modbus does not expose a validated backup reserve register in the current Anker map. The unofficial cloud bridge can only write charge priority when that entity exists, so PowerSync treats reserve support as unavailable unless reported by the selected path.

## Enable/Disable Optimizer

### Prerequisites

**Solar forecast data is required.** Without it, the optimizer cannot see when solar will be available and will make decisions based only on electricity prices — leading to unnecessary grid imports even when the sun is shining.

Configure one of:
- **[Solcast Solar HA integration](https://github.com/BJReplay/ha-solcast-solar)** — install via HACS, PowerSync auto-detects it. No API key needed in PowerSync.
- **[Open-Meteo Solar Forecast HA integration](https://github.com/rany2/ha-open-meteo-solar-forecast)** — install via HACS, configure your PV array geometry, and leave its API key blank unless you have your own Open-Meteo endpoint/key. PowerSync auto-detects its forecast sensors and combines multiple configured arrays.
- **[Volcast HA integration](https://github.com/volter-labs/volcast-ha-integration)** — install and configure Volcast in Home Assistant, then select **Volcast** under PowerSync's Weather & Solar Forecast settings. PowerSync consumes Volcast's aggregate multi-string forecast; Volcast API access is managed by that integration and currently requires its Premium access or trial.
- **Solcast API key in PowerSync** — enter directly in the Weather & Solar Forecast settings. Requires a free account at [toolkit.solcast.com.au](https://toolkit.solcast.com.au).

### Manual

1. **Configure a supported solar forecast source** (see prerequisites above)
2. During initial PowerSync setup, choose your electricity provider and battery system first
3. On the **Optimization Provider** step, select **Smart Optimization (Built-in LP)**
4. Set battery capacity, maximum charge/discharge power, the optimizer backup reserve, hardware backup reserve, grid-charge allowance, optional **Maximum grid import** site cap, and any optional optimizer goals or switches such as **Cost Neutral** with its **Daily Supply Charge**, **Auto-apply optimizer reserve**, **Spread export across window**, **Spread import across window**, and Profit Max target settings
5. Complete the battery connection step for your battery system
6. In the mobile app: **Controls** > toggle **Enable** on the Smart Optimization card
7. View the schedule by tapping **View Full Schedule**

For existing installations, go to **Settings > Devices & Services > PowerSync > Configure > Optimization**.

### AI Plan Explanation

The PowerSync dashboard and mobile optimization screen can show an optional natural-language explanation of the existing 24-hour action plan. This feature is **descriptive only**: the AI response cannot change optimizer settings, replace the LP plan, call Home Assistant services, or send battery/inverter commands.

To configure it:

1. Open **Settings > Devices & Services > PowerSync > Configure > Optimization** in Home Assistant.
2. Under **AI Plan Explanation**, choose **Gemini** or **Grok**.
3. Enter your provider API key. The key field always opens blank; leave it blank to retain the saved key.
4. Save the settings, then use **Generate Explanation** on the dashboard or optimization screen.

The key is submitted over the authenticated Home Assistant connection and stored in the PowerSync config entry. It is write-only through the API: PowerSync returns only whether a key is configured, never the saved key itself. Replacing providers requires a new key, and **Clear saved provider key** explicitly removes it.

Generating an explanation is always a deliberate action. Opening, refreshing, or polling the optimization screen does not contact the provider. A matching explanation is cached in memory for the current plan; **Refresh Explanation** deliberately makes a new request. The cache is cleared by a Home Assistant restart or provider/key change.

PowerSync sends a compact plan snapshot to the selected provider: action-window times and types, boundary SOC, relevant prices, material forecasts and warnings, cost/savings values, EV planning totals, and optimizer constraints. It excludes provider keys, tokens, entity IDs, device/vehicle identifiers, raw logs, and hardware command payloads. Gemini requests use stateless mode. Provider account terms and data handling still apply.

The provider returns structured text only. PowerSync validates it, rejects invented/unknown action-window references, and adds action names/times plus provider/model/timestamps from the deterministic plan on the server. If the plan changes while a response is being generated, the response is discarded. A previously generated explanation is visibly marked stale when it no longer matches the current plan.

### Via PowerSync Automations

Use the mobile app's **Automations** screen to add **Enable Optimizer** and **Disable Optimizer** actions. These are PowerSync automation actions, not Home Assistant Developer Tools services. For Home Assistant YAML automations, call `power_sync.force_charge`, `power_sync.force_discharge`, or `power_sync.restore_normal` as needed, and use the PowerSync app control to change the optimizer state.

## Forecast Sensors

PowerSync creates forecast sensors for dashboard visibility:

| Sensor | Description | Unit / Attributes |
|--------|-------------|-------------------|
| `sensor.power_sync_lp_import_price_forecast` | Average grid import price over the optimizer horizon | $/kWh; attributes include `min_price`, `max_price`, `price_values` |
| `sensor.power_sync_lp_export_price_forecast` | Average export/feed-in value over the optimizer horizon | $/kWh; attributes include `min_price`, `max_price`, `price_values` |
| `sensor.power_sync_lp_solar_forecast` | Total forecast solar energy over the optimizer horizon | kWh; attributes include `peak_kw`, `forecast_values_kw` |
| `sensor.power_sync_lp_load_forecast` | Total forecast home load over the optimizer horizon | kWh; attributes include `peak_kw`, `forecast_values_kw` |
| `sensor.power_sync_load_forecast_today_remaining` | Remaining load forecast for today | kWh; includes Away Mode recovery attributes when active |
| `sensor.power_sync_load_forecast_tomorrow` | Tomorrow's load forecast | kWh |

Forecast arrays can contain up to 576 data points (48 hours at 5-minute intervals).

## Understanding the Schedule

The optimization screen in the mobile app shows:

| Section | Description |
|---------|-------------|
| **Status** | Whether optimization is active and the current mode |
| **Current/Next Action** | What the battery is doing now and what's coming next |
| **Predicted Cost** | Estimated electricity cost for the day |
| **Savings** | How much you're saving vs no optimization |
| **AI Plan Explanation** | Optional, user-generated explanation of the current deterministic 24-hour plan |
| **48-Hour Chart** | Visual timeline of battery level and power |
| **Upcoming Actions** | List of scheduled charge/discharge periods |

OpenRouter explanations use the selected model's default sampling temperature so
reasoning routes that do not support a temperature parameter remain eligible.
Strict structured-output support is still required. Changing only the OpenRouter
model preserves the saved API key; switching providers requires that provider's key.

<p align="center">
  <img src="images/app-optimization.png" alt="Smart Optimization summary — current & next action" width="200"/>
  <img src="images/app-action-plan.png" alt="24-hour action plan" width="200"/>
  <img src="images/app-price-chart.png" alt="TOU schedule and 48-period price forecast" width="200"/>
</p>

---

## Technical Optimizer Details

This section describes how the Smart Optimizer works internally. It is intended for users who want to understand why the LP chose a particular action, why it may hold charge instead of exporting, or why the battery returned to self-consumption at the optimizer reserve.

### Solve Cycle

PowerSync's optimizer is a rolling linear program. Each solve builds a fresh forecast from the current Home Assistant state, calculates a 48-hour schedule at 5-minute resolution, stores the schedule for the dashboard and mobile app, then immediately executes the current slot.

The optimizer normally re-runs on aligned 5-minute wall-clock boundaries. It can also be triggered by fresh price data or coordinator refreshes. A lock prevents overlapping solves, so if multiple triggers arrive at the same boundary only one LP run is allowed to proceed.

The schedule is not a static upload to the battery. PowerSync keeps recalculating, then applies the current action through the active battery controller. This lets the plan react to updated prices, updated solar forecasts, changed SOC, EV charging plans, manual force modes, curtailment state, and Home Assistant restarts.

### Inputs

Each solve uses these main inputs:

| Input | How It Is Used |
|-------|----------------|
| Import prices | Cost of drawing from the grid for each 5-minute slot |
| Export prices | Value, or cost, of exporting to the grid for each slot |
| Daily supply charge | Fixed retailer cost included in the local-day Cost Neutral target when that goal is enabled |
| Solar forecast | Expected PV generation in kW from Solcast, Open-Meteo Solar Forecast, or Volcast |
| Load forecast | Expected home load in kW, learned from Home Assistant recorder history |
| Current SOC | Starting battery state of charge |
| Battery capacity | Converts charge/discharge power into SOC movement |
| Maximum charge/discharge power | Caps the LP's battery power decisions |
| Maximum grid import | Caps total planned site grid import after forecast load and solar are accounted for |
| Optimizer backup reserve | Software SOC floor used by the LP and execution guard |
| Hardware backup reserve | Optional physical reserve written to supported batteries as a safety net |
| Grid-charge setting | Controls whether grid import may charge the battery |
| Export permission slots | Controls where intentional battery-to-grid export is allowed |
| EV plan | Adds planned EV charging to the load forecast so the battery and EV do not fight each other |
| Demand charge state | Adds import penalties and can override actions during demand windows |

Load forecasting uses a 30-day recorder-history model grouped by local weekday and time bucket. Recorder samples are recency-weighted, outlier-clipped, and blended with same weekday/weekend history when an exact bucket is sparse. Away Mode excludes the away interval from that history window so holiday usage does not become the normal baseline.

Solar forecasting uses the selected Solcast, Open-Meteo Solar Forecast, or Volcast source where available. If no supported solar forecast source is configured, stale, or unavailable, the optimizer has little or no visibility of future solar and the schedule becomes mostly price-driven.

### Price Processing

The prices shown in the app are the display prices. The LP may use adjusted prices internally so it can model tariff features and operational protections:

- Dynamic provider forecasts are converted to 5-minute import/export arrays.
- Static TOU tariffs are expanded into 5-minute forecast slots.
- Flow Power Happy Hour is applied as a fixed export window where configured.
- Export Boost, Octopus Saving Sessions, Chip Mode, and demand-charge penalties are overlaid before the LP solve.
- For dynamic tariffs, confidence decay pulls far-future above-median prices toward the median. Cheap prices are preserved because cheap periods are usually structural, while distant spikes are less certain.
- Flow Power is not confidence-decayed because Happy Hour is contractual rather than speculative.

This means the chart can show the raw tariff while the LP uses a more conservative or feature-aware price signal.

### LP Formulation

When SciPy is available, PowerSync calls `scipy.optimize.linprog` using four variables for every time step:

| Variable | Meaning |
|----------|---------|
| `grid_import[t]` | Grid power imported in kW |
| `grid_export[t]` | Grid power exported in kW |
| `battery_charge[t]` | Battery charging power in kW |
| `battery_discharge[t]` | Battery discharging power in kW |

The objective is cost minimisation:

```text
minimise sum(import_price[t] * grid_import[t] - export_price[t] * grid_export[t]) * interval_hours
```

PowerSync then adds a few practical terms:

- A terminal SOC value so the LP does not treat the final slot as a reason to empty the battery for free.
- A free-electricity charge bonus so 0c import windows are used decisively.
- Small tie-breaker values so equal-price periods form stable contiguous blocks instead of scattered one-slot actions.
- A Profit Max terminal weight reduction when Profit Max is enabled, making future stored energy less valuable relative to near-term export revenue.

When equal-price smoothing bridges a single self-consumption slot inside a planned export, target-power batteries keep the active export command for its validated 20-minute commitment instead of dropping to the bridge slot's lower natural-discharge target. Export eligibility and price, EV preservation, calibration, demand protection, projected reserve, site and network limits, and manual or external ownership remain immediate safety gates.

### Economic Model

The LP does not simply compare the buy price and sell price directly. It models battery energy losses and the cost or opportunity cost of replacing stored energy later.

PowerSync starts with a conservative default battery efficiency of `92%` in
each direction:

```text
stored_energy = charge_energy * 0.92
battery_energy_used = delivered_energy / 0.92
```

For a grid-charge-then-discharge cycle, the effective AC-to-AC efficiency is approximately:

```text
0.92 * 0.92 = 0.846
```

That means a buy/sell or buy/consume decision needs roughly an 18% higher future value before round-trip losses are covered:

```text
future value >= buy price / (0.92 * 0.92)
```

Examples:

| Buy price | Approximate break-even future value |
|-----------|-------------------------------------|
| 10c/kWh | 11.8c/kWh |
| 20c/kWh | 23.6c/kWh |
| 30c/kWh | 35.4c/kWh |

With **Learn battery efficiency** enabled, PowerSync observes aggregate AC
battery power and SOC during normal operation. It accepts an efficiency sample
only after the battery completes a meaningful charge/discharge loop and returns
to the same SOC band. Learning remains at the legacy `92%` value until there
are at least five valid loops across three local days and at least 1.5
equivalent full cycles. Implausible values, telemetry gaps, SOC/power direction
mismatches, near-empty/full SOC periods, and changed battery topology are
rejected or reset.

The learned value changes gradually and is used for physical charge, discharge,
and SOC conversion. Economic decisions remain at least as conservative as the
legacy `0.92 × 0.92 = 84.64%` hurdle, so a high measured physical efficiency
cannot create newly permissive grid-charge/export arbitrage. Turning the
setting off keeps collecting evidence but restores the legacy value used by the
optimizer.

Current learner state is available in the `efficiency_learning` attribute of
the Battery Power Forecast sensor. It includes confidence, valid cycle/day/EFC
counts, candidate and applied efficiency, measurement boundary, and bounded
rejection reasons.

PowerSync does not currently add an explicit battery degradation or cycle-wear cost, such as `2c/kWh` cycled. The optimizer accounts for energy losses, reserve constraints, inverter power limits, export permission windows, and stored-energy acquisition cost, but it does not currently price long-term battery wear as a separate cost.

For self-consumption, stored energy is valuable when it avoids a future import price high enough to justify the efficiency loss. For export, the optimizer checks whether the export value is worthwhile compared with import price and stored-energy acquisition cost. This helps avoid exporting energy below the best known cost of replacing it.

### Constraints

The LP is bounded by physical and user-configured constraints:

- Power balance must hold for every slot: solar, grid import, and battery discharge must cover load, grid export, and battery charge.
- SOC must remain between the optimizer backup reserve and 100%.
- Battery charge and discharge power cannot exceed the configured limits.
- If Maximum grid import is set, total planned site grid import cannot exceed that cap. Feasible battery grid charging is calculated from the remaining site headroom after forecast home load and solar are applied.
- If grid charging is disabled, battery charging is limited to solar surplus.
- When intentional battery export is not allowed, grid export is capped to solar surplus only.
- Battery discharge is limited to home self-consumption unless the slot is explicitly allowed for battery-to-grid export.
- Export must be backed by solar surplus or battery discharge; the LP cannot invent grid-import-to-export arbitrage.
- Same-slot charge/discharge loops are blocked.
- Charge can be blocked inside export-only windows so the battery charges before the window rather than during it.
- Profit Max can add a pre-window SOC floor so the battery targets full SOC before a known high-value export period.

If the current SOC is already below the optimizer reserve, the normal LP would be infeasible. PowerSync temporarily uses the current SOC as the effective reserve for that solve. That lets the LP plan recovery without allowing the battery to discharge any further. An infeasible first calculation can use a native self-consumption fallback without authorizing battery export or grid charging. A failed calculation without a usable result can instead use the greedy scheduler.

If a later command-mode projection fails, PowerSync can retain the previous usable plan. From v2.12.1395, the log and optimization JSON distinguish a timeout or iteration limit from genuine infeasibility. The retained plan keeps its own calculation status; `mode_projection_failure_status` and `mode_projection_failure_message` describe the failed later pass. PowerSync still checks the retained plan against the charging deadline and removes its reserve recommendation if that deadline is unmet. A retained plan or solver warning does not prove a hardware command or physical result.

### Export Permissions

Battery-to-grid export is not allowed everywhere. PowerSync builds a per-slot export mask from:

- Positive export-price opportunities.
- Flow Power Happy Hour when Profit Max is enabled.
- Export Boost windows.
- Joined saving-session windows.

Solar surplus can still export when battery export is not allowed. The restriction is specifically about spending stored battery energy for grid export.

The LP also checks acquisition cost. If stored energy was likely bought from the grid and the export price is below that acquisition cost, discharge is restricted to home self-consumption rather than battery-to-grid export. For mixed same-day inventory, PowerSync values the measured grid-origin share at its actual cost, proven solar-origin energy at zero acquisition cost, and any unknown carry-over conservatively from import prices; a small grid top-up does not price the whole battery at that one sample's rate. That conservative valuation reads only the intervals your provider actually published. Where a provider interval carries no usable price, the planner gap-fills it by repeating the neighbouring price so the solver has a complete series, but those copied values are excluded from the acquisition-cost reference and cannot move the valuation.

If **Spread Export Across Window** is enabled on a target-power-capable battery, PowerSync post-processes the LP schedule after these export permissions are applied. For each contiguous allowed export window, it sums the battery-export energy the LP already planned, then spreads that Wh value evenly across eligible slots as flat `export` actions. Slots at or below the applicable Auto Reserve export floor are not used for spreading. This happens independently of Profit Max; Profit Max only changes how willing the LP is to plan export and which Flow Power pre-window targets apply.

### Action Mapping

The LP solves power flows, not Home Assistant service calls. After solving, PowerSync maps the flow result to user-visible actions:

| Action | Technical Meaning |
|--------|-------------------|
| `charge` | Grid import is greater than home load and battery charge power is above the action threshold. Free import slots are forced to max charge. |
| `export` | Battery discharge and grid export are both above the action threshold. |
| `idle` | The LP wants to hold useful SOC for a future opportunity while the home draws from grid. |
| `self_consumption` | Natural battery operation: solar charging, battery serving home load, or no forced action needed. |
| `off_grid` | A Tesla-only post-LP curtailment overlay physically disconnects the site from grid during eligible low-value export periods. |

The action threshold is 100 W, which avoids rapid action changes from tiny solver values. A short export window near this threshold may earn less than one cent, so its displayed estimate can round to $0.00. That is a small planned export, not evidence that a command ran. **Minimum export price** can exclude low-price battery exports, but it is a price threshold rather than a minimum dollar return per window. Forecast updates can change or remove future windows.

A forecast showing export value above import cost can support charging now and exporting later when enabled and feasible. PowerSync does not schedule simultaneous grid import and export as a pass-through profit strategy; its battery, site-flow, efficiency and ownership constraints still apply.

`idle` is deliberately different from `self_consumption`. In `idle`, PowerSync is trying to hold SOC for later, so it may use a hold mode or a temporary reserve change. In `self_consumption`, the battery should behave naturally and serve the house, subject to the hardware reserve.

With **Disable idle mode** enabled for any provider, PowerSync converts planned `idle` actions to `self_consumption` after the LP solve, before the schedule is displayed or executed.

### Execution Layer

After a solve, PowerSync immediately executes the current slot. The polling loop then keeps re-solving and reapplying actions on 5-minute boundaries.

Execution is battery-system specific:

- `charge` calls the controller's force-charge path for the current action window.
- `export` calls the force-discharge path. By default, PowerSync requests the configured maximum discharge power because many inverters use that value as an export limit. When **Spread Export Across Window** is enabled on a supported target-power battery, PowerSync uses the post-processed action power instead.
- `idle` uses the safest available hold mechanism for the battery system. This can be a native hold/backup mode, a temporary backup reserve change, or self-consumption mode when no stronger hold is available.
- `self_consumption` calls the battery's self-consumption or restore-normal path and avoids unnecessary repeat API calls when the hardware is already in the right mode.
- `off_grid` delegates to the Tesla local curtailment fallback, which enforces pairing, SOC, duration, and reconnection checks.

When leaving `idle`, PowerSync restores the pre-idle reserve or work mode before applying the new action. This prevents a temporary hold value from becoming the user's permanent hardware reserve.

**FoxESS (v2.12.1243+):** IDLE selects Backup mode, which prevents discharge into household load, without raising the inverter's minimum SOC. A failed or unavailable Backup command is retried instead of using a reserve change as a fallback. This applies to the direct Modbus, foxess_modbus entity, and FoxESS Cloud connections.

If an older hold left minimum SOC elevated after a Home Assistant restart, update PowerSync and reset the inverter's minimum SOC to your intended value once. The update does not automatically lower an existing setting because it may have been set by you or another controller. A FoxCloud Mode Scheduler or third-party-control lock is separate: if the setting is blocked or returns again, check its control ownership and capture logs covering the recurrence.

### Optimizer Reserve vs Hardware Reserve

The optimizer backup reserve is a software floor. It means the LP must not plan forced discharge/export below that SOC, and the executor must stop forced/max discharge once the battery reaches the floor.

At or below the optimizer reserve, PowerSync should return the battery/inverter to `self_consumption`, not keep it in an optimizer discharge/export mode and wait for hardware to stop it. This contract applies across supported battery systems.

The hardware backup reserve is separate. Where supported, it is a physical or manufacturer-enforced floor. It is best treated as a lower safety net, usually a few percent below the optimizer reserve. The optimizer reserve controls scheduling intent; the hardware reserve is a last line of defence.

Auto-apply optimizer reserve works only on the optimizer reserve side of that boundary. It may change the software floor used for planning and execution, but it never changes the hardware reserve or calls the battery reserve service. Turning it off restores the saved manual optimizer reserve. When Profit Max is enabled, forced export still uses the live optimizer floor, including any forecast-driven reduction.

### Runtime Safeguards

Before executing the LP action, PowerSync applies runtime guards:

- Blocks forced export/discharge when current SOC is at or below the optimizer reserve.
- Blocks forced export/discharge when the planned action would project SOC at or below the applicable reserve floor.
- Overrides export to self-consumption when the current export price is below 1c/kWh.
- Skips force charge/export during suspected battery calibration.
- Overrides idle to self-consumption during demand-charge windows so the battery helps reduce grid import.
- Blocks export near demand windows when preserving battery is more valuable.
- Reconnects from off-grid before any action that needs the grid.
- Retries pending reserve restoration after IDLE until it succeeds.
- Cancels optimizer-created force modes if the new LP plan changes direction.

Manual force modes are tracked separately from optimizer-created force modes so a user command is not accidentally treated as an LP decision.

### Why the Schedule May Look Conservative

The LP is not only chasing the highest price in the visible chart. It also accounts for:

- Round-trip efficiency losses.
- The cost or opportunity cost of replacing stored energy later.
- The optimizer backup reserve.
- Whether battery export is allowed in that slot.
- Whether solar is forecast to refill the battery.
- Whether the export price is real, boosted, contractual, or speculative.
- Upcoming EV charging and home load.
- Demand-charge protection and other overlays.
- Battery-specific execution limits.

For example, the optimizer may hold SOC during a moderate-price period if a stronger export window is forecast later, or it may avoid export if the sell price does not beat the value of using that energy for home load after efficiency losses. Profit Max reduces that future-SOC penalty, so it is more willing to spend stored energy in high-value export windows, but it still respects reserves, export permissions, and hardware limits.
