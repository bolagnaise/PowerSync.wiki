# Smart Optimization

Smart Optimization combines prices, solar and household-load forecasts to plan battery use. Configure it under **Settings > Devices & Services > PowerSync > Configure > Smart Optimization**. Initial setup uses a flatter form; later configuration has the groups below.

| Settings group | What belongs here |
| --- | --- |
| Core goals | Mode, enable, Profit Max, Cost Neutral, supply charge and Charge By Time |
| Reserve controls | Minimum discharge level, auto-apply and hardware reserve |
| Battery & forecast inputs | Capacity/power, load sources, EV forecast, efficiency and optional planning allowance |
| Grid & site constraints | Charging permissions, price/SOC restrictions and site limits |
| Dispatch behaviour | Spread import/export, idle/monitoring, Tesla force-discharge prices and supported surplus balancing |
| AI Plan Explanation | Provider/readiness, credentials/models and opt-in refresh |

[Settings reference](Optimization-Settings) · [Connection capabilities](Connection-Methods) · [Access and recovery](HA-Optimiser-Access) · [Technical reference](Optimization-Technical-Reference)


## Tesla battery output and native site limits

From v2.12.1713, advanced editing is under **Controls → Advanced options** in HA and **Controls → More controls** on Cloud/mobile. The sections are **Battery control**, **Site limits** and **Backup preparation**.

| Control | Meaning | Lifetime |
| --- | --- | --- |
| Fixed power | Positive battery watts discharge; negative watts charge | Timed renewable lease |
| Idle | Exactly zero battery watts | Timed renewable lease |
| Charge to % / Discharge to % | Chosen battery power until target SOC or timeout | Telemetry-supervised renewable lease |
| Site limits | Nonnegative import/export watts; zero is a hard limit | Persistent until changed |
| Backup preparation | Charge fully and retain energy for a native backup window | Fixed native end time |

Battery output differs from the existing Force Discharge grid-export target. With 5 kW home load and 1 kW solar, a fixed 1.8 kW battery discharge leaves 2.2 kW grid import. An export target of 1.8 kW instead supplies the home and exports 1.8 kW. Legacy Force meanings remain unchanged.

With V1R selected, true optimiser idle uses bounded zero-power control. Preserve-charge decisions remain separate so solar charging can continue. Manual ownership, fresh telemetry, reserve, permission and site-limit checks still apply. Expiry or an infeasible renewal ends dispatch through owned cleanup; restart never replays battery power.

Site limits can be edited directly without a document reference, approval date or attestation. Blank keeps the current direction. Independent readback and ownership checks protect changes and restoration; uncertainty blocks further writes until checked. Re-pairing requires confirming the new gateway. Legacy saved maxima remain restrictive until a confirmed explicit edit to that direction supersedes them. The optimiser and managed EV admission consume applicable recorded bounds, including zero.

Backup preparation does not enable grid charging or widen limits. It refuses competing owners and overlapping native backup events. Recovery checks do not restart, extend or cancel a healthy window, and owned cleanup leaves replacement windows untouched. Other applications are not atomically excluded.

See [Services Reference](Services-Reference#tesla-battery-output-and-native-site-limits) and the broader [V1R capability inventory](Advanced-Powerwall-Controls#other-v1r-capabilities-reviewed). A command or matching configuration does not establish physical effect on every firmware.


## Planned power ranges

From v2.12.1658, the dashboard shows the lowest and highest planned power when
consecutive charge or export slots have different rates. For example,
**100 W–5.0 kW** means the target varies within that window. A single displayed
rate means all slots round to that rate. These values describe the plan, rather
than measured battery output. Update through HACS, restart Home Assistant and
refresh the dashboard to load the corrected display.

## Sungrow optimizer export targets

On Sungrow SH Modbus systems, optimizer export power is a grid-export target.
PowerSync applies the separate export limit while leaving battery power available
to serve the house. This also covers small Cost Neutral export slots when Spread
Export is off. Temporary limits are restored when export control ends. Native
iHomeManager uses its own dispatch route; manual force-discharge power remains a
battery-output setting.

## Solcast forecast refreshes

PowerSync processes Solcast's full cached forecast in the background so that
refreshing a plan, including after a manual force command, can keep Home
Assistant responsive on smaller hosts. No forecast settings need to change.

A plan is a proposed action. Monitoring, manual ownership, device permissions, reserves and site constraints can prevent dispatch; an accepted command still needs readback and measured power to establish the result.

Changes to EV **Preserve home battery** requests trigger execution of the current
battery action without waiting for the next five-minute plan update. The usual
monitoring, manual-control and command-safety checks still apply.

## Solcast forecast refreshes

From v2.12.1639, PowerSync processes Solcast's full cached forecast in the background when refreshing a plan, including after a manual force command. This removes one source of brief interface and automation delays on smaller Home Assistant hosts. Update through HACS and restart Home Assistant; no forecast settings need to change.

## Solar recharge before protected exports

When planning battery exports ahead of more expensive household use, the optimizer preserves energy for that later load. Solar charging planned before the export window can add to the usable stored energy, even when the battery is low at the start of the day. Solar sold directly or arriving later does not add to that allowance, and grid charging cannot replenish spent solar credit. The plan is recalculated as forecasts and the measured battery level change.

## Solar forecasts with curtailment enabled

From v2.12.1643, enabling solar curtailment keeps the available solar forecast in the battery plan. An earlier forecast adjustment could assume the battery would fill, discard later solar, and then schedule paid grid charging to replace that discarded energy. The optimizer now considers available solar alongside its chosen battery and EV plan; surplus curtailment is modeled by the solver.

Grid charging can still be selected when prices, load, reserves or a charge deadline require it. Explicitly configured whole-site solar production stops during negative import prices still reduce the forecast. Update through HACS and restart Home Assistant; no curtailment settings need to change.

## Automatic Solcast quota fallback

To use a backup forecast, install and configure **Open-Meteo Solar Forecast** in Home Assistant for your PV arrays, then leave **Solar forecast provider** set to **Solcast** under **PowerSync → Configure → Weather & solar forecast**. There is no separate fallback switch. The ordinary Open-Meteo weather integration does not provide the solar forecast PowerSync needs.

When Solcast reports that its daily API quota is exhausted, PowerSync uses a usable Open-Meteo forecast on the next forecast read or optimizer cycle, even if Solcast still has cached data. It automatically returns to Solcast when the quota resets at **00:00 UTC**. PowerSync reads existing integration data and does not spend extra API calls to check the quota.

The optimizer displays the active fallback and its reason. If Open-Meteo is missing or has no forecast covering the planning window, PowerSync keeps usable Solcast cache and shows that the fallback is unavailable. If neither provider has usable data, the existing missing-forecast warning applies. The LP solar forecast sensor's `forecast_status` attribute also reports the preferred provider, active provider, fallback reason, and quota status.

## Battery efficiency learning at full charge

Round-trip efficiency is the energy returned by the battery divided by the energy used to charge it. At 80%, each 10 kWh charged returns about 8 kWh. PowerSync compares a cycle that returns to its starting charge level so the estimate excludes energy still stored in the battery.

From v2.12.1752, **Learn battery efficiency** can follow a cycle through 100% or 0% and finish measuring it while the battery is still charging or discharging. The cycle starts and ends away from those limits. Learning uses paired battery power and charge level from normal operation. Missing, stale, or contradictory readings invalidate the unfinished cycle.

The Smart Optimization plan shows the measured estimate, the evidence behind it, and the efficiency used by the current plan. Learning needs at least five valid cycles across three local days and 1.5 equivalent full cycles. Until then, planning uses 84.64%. With enough evidence, the planning value moves gradually. The arbitrage calculation uses the lower of that value and 84.64%.

PowerSync retains accepted cycles for 30 days. A Home Assistant restart discards an unfinished cycle. Turning learning off restores the default planning value.

In Home Assistant, open **Developer Tools → States** and select the Battery Power Forecast sensor. Its `efficiency_learning` attribute shows the valid cycle count, confidence, measured estimate, applied value, and the reason for the most recent rejection.

## Saving accounting and learning history

PowerSync saves battery energy origin, daily costs, solar forecast learning, and
battery efficiency learning in batches. From v2.12.1584, continued polling does
not postpone a pending save: the first update starts a five-minute delay, and the
write includes the latest available data. Normal shutdown still flushes pending
writes. Disk failures or an interrupted shutdown can still lose unsaved updates;
an unexplained battery energy increase is retained as unknown origin after restart.

## Enabling Monitoring Mode

When Monitoring Mode is switched on, PowerSync first releases its active battery control and restores any backup reserve temporarily raised for an IDLE or EV preservation hold. The switch stays off if that cleanup cannot be confirmed, retaining the saved reserve for retry. Successful cleanup enables monitoring and blocks subsequent automatic battery commands; it does not confirm that an EV has stopped charging or restore exhausted provider credits.

## Tesla vehicle schedule availability

From v2.12.1577, a Tesla vehicle going offline during a schedule read does not stop regular home-battery replanning or reads for other vehicles. The last confirmed vehicle schedule remains usable only within its existing freshness limits; a failed read does not clear or renew it. PowerSync does not wake the vehicle for these reads.

## Paired Powerwall Spread Import

From v2.12.1478, Spread Import levels total grid import across eligible charging windows. Short local dispatch leases adjust battery input using measured home and EV demand and solar, so forecast EV demand does not leave unused headroom when the car is absent. Manual Charge input remains battery power. Spread Import and Spread Export are Home Assistant features; Cloud does not expose these switches.

The optimiser uses reported gateway charge/discharge ceilings and fresh site import limits when replanning from current SOC and remaining time. A limited command triggers a fresh plan without raising the connection cap. A charging target can remain unreachable when available power and time are insufficient; measured Grid Power and Battery Power show the physical result.

From v2.12.1479, fresh paired-gateway SOC also prevents a cached charge from being repeatedly applied at its configured ceiling, including 100%. Normal operation is restored once, and a later reading below the ceiling permits charging again. A charge request or acknowledgement is not a measurement of the battery's actual charging rate.

From v2.12.1501 this also covers paired **Tariff** charging and **Automatic** when it selects tariff control. A `0W` request on this route means Tesla-managed Max; it is not a measured zero-watt charge. Stale, failed or invalid local SOC does not establish that the battery is full, and the command's own safety checks still apply.

## Tesla Tariff control and local connectivity

From v2.12.1510, when **Automatic** selects native tariff charging and PowerSync allows grid charging, an optimiser charge can temporarily enable a known disabled Tesla charge-from-grid setting. From v2.12.1516 this also applies to **Local V1R** optimiser charging. PowerSync verifies the setting before commands and restores the original setting afterward, including after restart. Repeated requests retain the original baseline; manual V1R requests do not gain this optimiser permission. Disabling Tesla grid charging again during the action stops this control rather than repeatedly enabling it. Site limits, SOC ceilings, EV demand, Monitoring Mode and demand protection still apply.

If a setting write or restore is uncertain, PowerSync retains its recovery record and retries cleanup without restarting charging. Successful resume alone does not clear a failed grid-setting restoration.

From v2.12.1526, recovery after native Max discharge does not rewrite Grid Export when it was already set to allow battery export (`battery_ok`) before the action. An unavailable reading of that unchanged preference does not block cleanup. Settings changed by the action still need restoration evidence, and physical settling must finish before PowerSync releases the session. Update through HACS and restart Home Assistant to retry pending recovery; leave the saved recovery file intact.

From v2.12.1527, scheduled native discharge blocked by an unconfirmed Grid Export preference creates a **Powerwall discharge blocked** notification in Home Assistant and sends a push to registered PowerSync mobile devices. Repeated retries share one alert, which clears when a later native discharge passes admission. This notification does not bypass the gateway readback requirement or establish physical export.

From v2.12.1528, scheduled native charging refusals caused by gateway/site-limit readings, grid-charging permission or charging configuration also create a **Powerwall charging blocked** notification and a push to registered mobile devices. Changed reasons update the Home Assistant message without another push. Charging and discharge alerts clear independently when their respective admission check succeeds. Routine SOC-limit, EV and ownership deferrals do not generate charging alerts.

From v2.12.1529, the charging alert also covers Local V1R and Spread Import requests refused because **Allow Grid Charging** is off or unavailable, or the gateway's grid-charging permission is off or unknown. An off setting by itself produces no alert. The existing permission checks and any authorized, verified temporary enable remain in place; a successful local charge clears the charging alert.

From v2.12.1549, fresh gateway readings with unreadable grid-charging permission remove grid refills from **Local V1R** and **Automatic** optimizer plans. The plan still allows solar charging, and grid refills become eligible again when permission is readable. A readable disabled setting can still use the existing temporary-enable checks. **Tariff** control retains its separate command/readback compatibility checks; Local V1R and Automatic still refuse unsafe commands. A previous **Powerwall charging blocked** alert also clears after a later cloud Tariff charge confirms its mode, charging permission (or the existing accepted-command/missing-field compatibility check), reserve and tariff, including the final reserve pulse. Failed or unconfirmed attempts retain the alert. This confirms the command checks, not physical charging; check battery power and SOC for that.

From v2.12.1550, **Local V1R** and **Automatic** plans exclude grid refills when the permission snapshot is unavailable or stale; evidence does not become available merely because it ages past 90 seconds. The corrected native default handling in v2.12.1553 is described below; cloud **Tariff** retains its separate compatibility checks.

From v2.12.1553, a native `config.json` response with a `site_info` object correctly treats an omitted charge-from-grid disallow flag as false: Grid Charging is enabled. This native encoding applies across firmware versions. The firmware allowlist and additional firmware queries introduced in v2.12.1552 are removed. The correction covers manual Local V1R charging, Manual Max, scheduled charging and owned permission restoration. An unavailable native configuration or an explicit invalid permission value remains unknown. Cloud responses retain their separate parser and command checks.


From v2.12.1516, Automatic retries an empty or incomplete local reading once, uses the timestamp of the returned attempt, and refreshes local telemetry after slow configuration work before submission. Missing or stale local SOC still blocks control; the five-second evidence limit remains unchanged. Cloud or cached SOC does not substitute for missing local evidence.

From v2.12.1503, selecting **Tariff** uses Tesla cloud control for Max and optimiser charge/export. A paired Powerwall being unreachable over the LAN does not prevent cloud tariff uploads or require re-pairing. Tesla cloud access and successful settings/tariff confirmation are still required.

Tariff control uses Tesla’s own operating mode and prices; it does not hold an exact software watt target. Positive numeric power targets still use Local V1R and require live gateway access. Automatic retains its existing local/native selection. Pending restoration from a previous local/native action, existing control ownership, and reserved shared EV headroom still prevent an unsafe takeover. A published fix or accepted tariff is not proof of battery power; check measured battery/grid readings after updating.

## Stored-energy acquisition cost

From v2.12.1686, measured solar and grid charging retains its source when charging pauses before the battery's charge level catches up. A continuously observed zero-power pause no longer turns that measured energy into unknown energy. Telemetry gaps, discharge, reloads and capacity changes still end the tracking episode; energy beyond what was measured remains unknown. Updating does not reclassify previously accumulated unknown energy or bypass export safeguards.

From v2.12.1651, measured energy and cost tracking consumes fresh battery telemetry between optimizer solves, including paired local Powerwall readings when available. Charge and discharge transitions are counted at the available telemetry cadence instead of assigning an entire five-minute interval to its last reading. Existing unknown inventory is kept conservative; updating does not reconstruct its original source.

For a Tesla Powerwall paired to a local gateway, the optimizer uses one fresh local SOC and site-power sample, matching the local readings shown by the energy sensors. This prevents delayed cloud SOC steps from discarding measured solar/grid attribution during charging and discharging. If the local sample is stale, unavailable or incomplete, the optimizer falls back to cloud telemetry and conservative reconciliation. Previously accumulated unknown energy is not reassigned, and genuine telemetry gaps or unexplained SOC changes can still add unknown energy.

PowerSync values measured solar charging at zero acquisition cost, grid charging at its measured cost, and unknown stored energy conservatively from import prices. Discharge reduces the source categories and retained grid cost proportionally.

Timestamped battery measurements are settled once, so repeated plan updates using the same measurement do not replace known solar energy with unknown energy. Updating does not reclassify previously stored unknown energy; missing measurements and long telemetry gaps still retain the conservative valuation.

From v2.12.1595, when battery power updates before state of charge, measured energy keeps its source attribution across optimizer runs until state of charge changes. Startup, telemetry gaps and capacity changes still reconcile conservatively; previously accumulated unknown energy is not reassigned.

## AI Plan Explanation

The explanation opens with a short headline and four compact answers: **Right now**, **Next**, **Why this plan**, and **Expected outcome**. Every AI provider uses the same brevity limits. Cost comparisons use the supplied plan figures: a higher estimated cost is described as more than the baseline, rather than negative savings. Monitoring-only operation and important forecast limitations stay visible.

Expand **Details** to see the optional timeline. **Forecast windows** stays collapsed separately; opening it shows only each window’s average solar and home-use power. Expand an individual window for its forecast range and, where available, **Five-minute readings**. These are forecast inputs for the saved plan, not proof of battery activity or the cause of a decision.

If a provider returns a valid but overlong answer, PowerSync shows a short **Plan summary** built from the supplied plan facts without another AI request. Invalid or truncated answers retain the previous explanation or show an error. Generate or refresh an explanation after updating to use the new wording; an older cached explanation is still identified as an older plan.

## How It Works

Smart Optimization waits for startup battery restoration before solving. If that restoration is cancelled by a newer control operation, a later optimization cycle retries it automatically. Cancelling a plan refresh does not cancel the shared restoration; unresolved force cleanup still blocks new control.

The optimizer finds the cheapest way to run your home over the next 48 hours. It works out:

- When to charge the battery (cheapest grid periods, or from solar)
- When to discharge or export (highest price periods)
- When to leave the battery alone (when it's not worth the round-trip losses)

It runs every 5 minutes, updating the plan as prices and solar forecasts change.

If the main solver cannot finish, the fallback planner compares available solar with paid charging and keeps storage room for cheaper solar before later household demand. A sunny forecast can therefore remove an unnecessary early grid top-up while preserving Charge By Time targets. Grid charging can still be planned when solar is insufficient, arrives too late, or charging is restricted.

If GoodWe readings are still loading when the first startup attempt runs,
PowerSync starts that first plan when the readings recover and startup battery
restoration finishes, without waiting for the next five-minute interval.
Monitoring mode and manual battery controls still take precedence.

For Amber, fresh current prices take priority over overlapping cached forecasts in both the optimiser and price graph. Forecasts beyond the current interval still use the selected Amber price forecast (Predicted, Low or High). Compare the same interval and forecast mode when checking PowerSync against Amber.

## Price interval boundaries

Timestamped tariff rates apply only where their validity period overlaps the current planning horizon. Rates beyond that horizon are ignored until their period enters the plan; they do not replace the current import or export price. A period crossing the end of the horizon is included only for the part that overlaps.

## Stored battery energy cost

PowerSync retains the measured solar and grid origin of stored battery energy
across optimization runs, including closely spaced price updates. Measured
charging is accounted for before the battery level is reconciled, so the same
charge is not also treated as energy of unknown origin when valuing exports.
Energy present before tracking begins or added during a telemetry gap remains
unknown and is valued conservatively. Updating does not reconstruct the origin
of energy already stored as unknown; that portion reduces as the battery discharges.

The saved inventory also survives Home Assistant restarts and integration
reloads. If battery SOC has not arrived yet, PowerSync keeps the saved inventory
until measured SOC is available; a temporary planning estimate does not rewrite
it. Pending accounting is saved when shutdown battery restoration fails, while
restoration remains pending. Updating prevents new losses of attribution but
does not identify energy already recorded as unknown.

## Live solar forecast correction

**Live solar forecast correction** is an optional setting under **Weather & solar
forecast** in Home Assistant from v2.12.1537. It is
**off by default**, including after an upgrade. Enable it if you want PowerSync
to reduce its planning forecast when live solar production is much lower than
predicted. The reduction tapers over the next six hours and recovers gradually,
so enabling it can bring grid charging forward.

With the setting off, live production dips do not reduce the provider forecast
used for planning. Disabling it also clears a retained correction. Your selected
forecast provider and Solcast estimate, reserve limits, Charge By Time safety
allowances and curtailment rules continue to apply.

The Solar Forecast sensor includes `solar_nowcast_enabled` and
`solar_nowcast_derate` attributes. A correction factor of `1.0` means no live
reduction. Older mobile apps preserve the setting when saving other weather
preferences; use Home Assistant to change it until the separate mobile app update is available.

## Plan updates

From v2.12.1710, the dashboard keeps the last completed plan while a new calculation is running. Reserve adjustments and other planning stages finish before the replacement plan appears. A planned export still depends on execution safety checks; it is not proof of an accepted command or measured grid export.

For Tesla Powerwall, changing the control method first restores the previous session. Once cleanup succeeds, its optimizer commitment and current-control status are cleared before replanning. If restoration cannot be confirmed, PowerSync retains the pending session and refuses the method change.

## Action Model

| Action | What It Does | When It's Used |
|--------|-------------|----------------|
| **CHARGE** | Force charge battery from grid | Cheap import periods (overnight off-peak) |
| **EXPORT** | Force discharge battery to grid | Expensive export periods (evening peak) |
| **IDLE** | Hold battery at current level | Grid is cheaper than the battery round-trip |
| **SELF_CONSUMPTION** | Battery operates naturally | Solar hours, moderate prices |
| **OFF_GRID** | Physically disconnect from grid (Tesla only) | Negative export prices — avoids paying to export |

The dashboard plan's **Current control** follows the live command in **Battery controls**, including its source, remaining time, and pending acknowledgement or restoration. It can change between optimiser calculations. A discharge request is not proof of export; check measured battery and grid power for the physical result.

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

IDLE can also save battery energy for household use at a later, higher import
price. When the plan has identified that later use, PowerSync preserves the hold
even when the charge level is close to the optimiser reserve. You do not need to
lower the reserve to retain this hold. Disable Idle, demand-window protection
and Monitoring Mode still take precedence. On Tesla, Tariff control uses a
temporary backup-reserve hold, while eligible Local V1R control requests zero
battery power. A self-consumption slot allows the battery to supply the house
if actual demand exceeds solar, even when the forecast shows no discharge.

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

## Powerwall local target power

Paired LAN Powerwalls use timed local battery control as the primary path for optimiser charge/export requests. Export targets account for home load and solar instead of treating battery watts as grid export. The controller refreshes local telemetry and control gates before renewing a short hardware lease. A local failure uses the existing Tesla fallback only after uncertain local ownership has been released. Cloud-only Tesla sites retain their existing tariff control.

When native tariff control is selected, starting Max waits for any earlier PowerSync price-tariff upload to finish before saving the restore tariff. New price uploads defer during that handoff. This prevents a price refresh from interrupting native charge acquisition; changes made by another controller remain protected, and the original request deadline still applies.

## Powerwall export at low SOC

At or below **20% usable SOC**, optimiser-planned Powerwall export uses tariff
forcing, including when **Local V1R** is selected. Your configured reserve floor,
export permission and site export limits still apply. This changes the control
route; it does not impose a new 20% reserve floor.

If a local export crosses 20%, PowerSync releases local control and requests a
fresh plan that accounts for tariff forcing without a precise kW target. The
tariff action keeps its route until restored, and its original settings are
recovered through the normal restart-safe cleanup. No local startup pulse is
used for this low-SOC export. Manual kW requests keep their existing behaviour.
Battery Mode shows `powerwall_native_tariff` and the `low_usable_soc_export`
reason; Battery Power and Grid Power show the measured result.

## Powerwall export permission readback

From v2.12.1530, native Max discharge can read the exact export permission from Tesla cloud when the paired gateway omits it. PowerSync records whether the original value came from V1R or cloud and uses that source for confirmation and restoration. Local battery telemetry, reserves and site limits still need to pass their own checks.

Missing permission remains unknown. Contradictory permission readings block the affected operation, and an unconfirmed cloud change keeps restoration pending across a restart. Grid-charging permission is a separate setting; an export permission does not establish permission to charge from the grid.

## Rate management inside native Tesla windows

From v2.12.1482, an optional per-vehicle **Adjust rate in Tesla windows** permission is available. It adjusts positive charging current only while a Tesla is already charging at home in a supported recurring window. Tesla retains start/stop, schedule and charge-limit ownership. The existing forecast setting alone does not grant current control.

Native and PowerSync-managed EV demand share prospective site capacity with local battery charging. Increasing EV demand into battery headroom requires lowering the exact battery session and two fresh physical readings before the vehicle command. Pending restoration continues reserving demand until it settles. See [Rate management inside Tesla charge windows](Tesla-Native-Window-Rate) for requirements, restoration and mobile access. This is the Home Assistant control path; Cloud rate management and mobile build delivery are separate.

## Tesla restart cleanup

For Tesla sites, restoration also requires the normal tariff upload to verify.
If an upload is throttled or a setting cannot be confirmed, PowerSync retains
cleanup for retry. After a restart, Smart Optimization waits for that cleanup
to finish; a 30-second startup warning means that optimisation attempt was
skipped while restoration remains pending. Tesla/Teslemetry cooldowns still apply.

## Powerwall Tariff discharge confirmation

Manual Grid Charging changes and Tariff discharge preparation allow up to 60 seconds across configured sites for Tesla's cloud setting to confirm. After 45 seconds, PowerSync may resend the request once if a fresh response still explicitly reports the opposite setting. Missing fields do not trigger a resend, and each later site receives only the remaining time.

Tariff discharge still requires confirmed Grid Charging Off for every configured site. The optimiser rechecks the live plan, recent battery telemetry and reserve before starting discharge. Permissions and export restrictions still apply. Failed or cancelled preparation retains the saved settings for restoration; pending restoration blocks a new start. Setting confirmation does not prove physical battery discharge.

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
| Zero Setup | Built-in planning engine; battery routes and forecasts can require companion integrations |
| Off-Grid Curtailment | Automatically islands the Powerwall during negative export prices (opt-in, Tesla only) |

## Historical EV demand

**Use historical EV data** is an optional setting under **Battery & Forecast Inputs**, off by default. While a car is away, PowerSync learns its weekday return time and remaining driving consumption from recorded vehicle battery and home-presence observations. For example, it can plan for charging after a 4 p.m. return and charge the home battery during a cheaper 10 a.m.–2 p.m. window when that is economical. Cheaper eligible charging later can still be preferable.

Actual home presence and battery data replace the estimate on return. Historical estimates never authorise EV commands. Existing charging targets, deadlines, solar-only rules, price limits, site limits and home-battery preservation still apply. An authoritative external EV forecast takes precedence, including a valid forecast of zero demand.

Learning needs at least two comparable weekday trips with usable battery and home-presence observations. PowerSync backfills available Recorder history and retains bounded local observations for up to 56 days of learning. A charging-power curve, an unplugged charger or a disconnected BLE bridge alone cannot establish when a car returns. Missing or insufficient evidence uses the existing forecast and reports a learning or unavailable state; it is not treated as zero demand. Household Away Mode suppresses routine predictions. A missed predicted return expires rather than moving forward every five minutes.

## Load Forecasting

Battery-only sites can tick **No solar installed** in [Weather & solar forecast](Weather-and-Solar-Forecasts#sites-without-solar). PowerSync then plans with zero solar without requiring a forecast provider.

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

### EV home-battery preservation status

From v2.12.1495, a rejected or timed-out EV battery-preservation command keeps
the previous executed action instead of reporting `no_discharge` as applied.
PowerSync retries the hold on a later optimizer execution. For FoxESS, this hold
uses Backup mode; an unreachable inverter still needs its connection restored.
An accepted command alone does not prove that battery discharge has stopped.

After manual Force Charge ends, an active FoxESS EV home-battery-preservation request is applied again on the next eligible optimiser execution. PowerSync clears the earlier `no_discharge` acknowledgement when normal operation is restored, and reports it again only after the new hold succeeds.

### Existing Tesla vehicle schedules

The **Plan Tesla charge schedules** switch under **EVs & Chargers > Vehicles** includes or excludes each car's imported Tesla windows from household planning. It defaults on and is independent of Smart EV Charging. Turn it off during a longer absence when that car is not expected to charge at home; the setting survives restarts and affects that car only.

Future home charging remains planned while the car is away or unplugged. Known current unavailability removes the current slot, while actual charging still follows the separate availability and safety checks. Planning uses the configured home charger rate rather than an away/unplugged command-safety fallback. PowerSync keeps its own schedule settings, Tesla's actual schedules and native Charge on Solar ownership unchanged when this forecast switch changes. Disabled cars produce no imported Tesla forecast and cause no further native schedule polling until enabled again.


The accompanying Tesla schedule update imports charging schedules from loaded Home Assistant Tesla Fleet and Teslemetry vehicle integrations, including when PowerSync Smart EV charging is off or unconfigured. Only schedules near Home Assistant's home location are used. Recurring days, overnight windows, one-time schedules and finish-by times use the Home Assistant local clock.

Fresh schedules already held by Home Assistant can be used after a PowerSync restart while the vehicle sleeps. Schedule and battery timestamps retain their own freshness limits; missing or stale data is not treated as a new charge plan. Disconnected near-zero charger voltage uses the configured nominal supply, or a 230 V fallback, when forecasting future charging.

The mobile app shows a **Home charge forecast** with per-car times, energy and power on the optimisation screen and under **EVs & Chargers > Vehicles**, independently of Smart EV Charging. These are forecast windows, not confirmation that the car is charging.

When Tesla and PowerSync both have windows for the same car, overlapping periods count once and share one remaining charge target. Different cars still count separately. Tesla-owned charging stays fixed in the battery plan; the optimizer accounts for its expected load when allocating battery charging and site-import capacity. PowerSync does not edit Tesla's schedules as part of this forecasting.

Schedule reads occur at most once per 15 minutes per online vehicle per optimizer entry and may incur provider charges. Known sleeping cars are skipped and no wake command is issued. Forecasts use available SOC, charge limit, capacity and charger settings; missing capacity uses the shared 60 kWh estimate. Bounded last-known state may be used for up to 24 hours and is labelled in the optimizer's `tesla_schedule_forecast` diagnostics. These are forecasts, not proof of physical charging. Newer Powerwall/Wall Connector Smart Charging plans are outside this vehicle-schedule API.

If you have a read-only charger, a dumb EVSE, or an external automation such as Node-RED or MQTT that already decides when the car will charge, set **Planned EV load forecast sensor** under **Configure > Smart Optimization**. This sensor is forecast-only: PowerSync reads its `planned_load` attribute, adds the load to `sensor.power_sync_lp_load_forecast`, and never starts, stops, or changes the charger.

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

Scalar timestamped values are treated as kW unless the sensor unit is watts. Unavailable sensors, malformed timestamps, negative values, and windows that have already ended are ignored. A usable explicitly configured planned-EV-load sensor is authoritative over internal forecasts, including Smart EV and imported Tesla schedules, to avoid counting the same vehicle twice.

## Solver timing and EV charging

Each inner HiGHS solve has a 30-second allowance. Command-mode checks and Cost
Neutral budget reconciliation can run additional solves, so a complete cycle
can take longer. Reaching the allowance does not automatically select the
backup planner: a feasible incumbent can still be used after the normal
schedule checks.

Cost Neutral planning alongside EV charging keeps the limits from available
solar, battery charging power and remaining battery capacity separate.
Free-charge preferences keep the primary economic plan if the optional
preference solve fails or returns an invalid result.

Cycle diagnostics include all solve attempts, including discarded passes, and
identify the selected result and fallback reason.

## Cost Neutral export timing

Automatic Cost Neutral battery exports below **500 W** are omitted. This avoids
repeated switching for tiny exports and returns small remainders to normal
self-consumption, including solar charging.
This can leave a small part of the daily cost target uncovered. Manual controls
and natural surplus-solar export retain their existing behaviour.

From v2.12.1662, for ordinary export tariffs, the backup planner keeps higher-rate export candidates first when applying each local day's earnings limit. This avoids spending extra stored energy at a low rate when an already-planned higher-rate window can earn the same credit. Manual controls and capped export-reward allowances retain their existing chronological accounting.

From v2.12.1665, the main planner also keeps its preference for earlier exports below its existing preference to use less stored energy, including full-day and two-day plans. This prevents an equal daily credit from favouring a much larger low-rate battery sale merely because that slot is earlier. Cost Neutral does not model battery ageing; automatic battery exports remain subject to the 500 W minimum described above.

A low-rate export can still be valid when a different local day's costs need covering or the later window cannot cover the remaining target. Forecasts, battery charge and the remaining daily costs can change the plan at the next solve. Update through HACS and restart Home Assistant.

## Cost Neutral solar credits

From v2.12.1435, Cost Neutral credits solar export from the final plan before
deciding how much battery export is needed to cover the day's costs. This includes
solar surplus released when an export action prevents battery charging, reducing
unnecessary small battery-export windows. Small exports can still be planned
while daily costs remain uncovered, and unavoidable surplus solar export remains
uncapped.

### Reserve details and current export guard

The dashboard's **Reserve details** separates the manual minimum, forecast recommendation, active software export floor, and hardware reserve saved baseline. It also shows whether Auto-Apply is enabled and whether the forecast recommendation is current, stale, or unavailable. The hardware baseline is shown only when its provenance identifies a saved user reserve, an explicit hardware reserve setting, or a trusted battery reading. A software-floor fallback or unverified reading remains **Unknown**. The saved baseline does not establish the battery's current hardware reserve.

When the controller evaluates a reserve guard for the current plan and slot, the dashboard explains the result: `blocked` means the reserve guard prevented the requested export or full interval; `limited` means it shortened export to a positive reserve-safe duration; `unknown` means the inputs could not establish a safe duration. An unknown result does not establish that the reserve was reached. The explanation shows evidence relevant to that result; duration limits show both requested and allowed time.

Control outcomes describe command returns separately from the guard decision. An accepted self-consumption or shorter export command does not verify the battery's physical mode or power. If restoration is unconfirmed, export may still be active. The explanation uses existing controller evidence without extra hardware readbacks, applies only to the current plan and slot, and disappears when that evidence expires or is superseded. This transient explanation retains no history of reserve stops. An absent explanation establishes no reserve outcome.

The Home Assistant **Current Action** sensor exposes two additive attributes: `reserve_visibility` contains these separate reserve percentages, hardware-baseline source and quality, Auto-Apply status, and forecast freshness; `export_reserve_decision` contains the current guard status, reason, evaluation and slot times, available SOC and duration evidence, and control outcome. `export_reserve_decision` is `null` when no matching current decision is available, including stale plans, disabled optimization, monitoring mode, or active external controls. These attributes do not change the sensor's current-action state.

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

In the Home Assistant action plan, **Solar Export** identifies a period planned for direct solar export rather than battery export. Older mobile builds can show **Self Consumption** for the same period because they do not read the more specific action label. The mobile wording correction is implemented and awaits an app release; it does not change scheduling or battery controls.

From v2.12.1523, Profit Max checks whether storing solar gives a better complete
plan before retaining a delay to solar charging. Cheaper forecast solar arriving
after an earlier valuable battery-use period no longer justifies a worse plan.
Profitable direct solar export remains available. See
[Optimization Settings](Optimization-Settings#minimum-battery-export-price-and-solar-export)
for the solar-export checks and Charge By Time deadline option.

OpenRouter explanations use the selected model's default sampling temperature so
reasoning routes that do not support a temperature parameter remain eligible.
Strict structured-output support is still required. Changing only the OpenRouter
model preserves the saved API key; switching providers requires that provider's key.

<p align="center">
  <img src="images/app-optimization.png" alt="Optimizer — status and today's forecast" width="200"/>
  <img src="images/app-action-plan.png" alt="Optimizer plan — inspecting a planned interval" width="200"/>
  <img src="images/app-price-chart.png" alt="Optimizer plan — prices, battery level and actions, 12 hours measured and 24 hours planned" width="200"/>
</p>

---


## Related references

| Reference | Use |
| --- | --- |
| <a id="smart-optimization"></a><a id="optimization-settings"></a><a id="auto-apply-optimizer-reserve"></a><a id="cost-neutral-mode-v212997-daily-setting-v2121008"></a><a id="configure-cost-neutral"></a><a id="profit-maximisation-mode-v2121059"></a><a id="minimum-battery-export-price-and-solar-export"></a><a id="how-profit-max-values-stored-energy"></a><a id="profit-max-off-vs-on"></a><a id="what-changes-internally"></a><a id="what-does-not-change"></a><a id="when-to-use-it"></a><a id="account-specific-export-tiers"></a><a id="example-flow-power-happy-hour"></a><a id="example-globird-zerohero"></a><a id="spread-export-across-window"></a><a id="behaviour"></a><a id="supported-batteries"></a><a id="how-to-enable"></a><a id="spread-import-across-window"></a><a id="behaviour-1"></a><a id="supported-batteries-1"></a><a id="how-to-enable-1"></a><a id="disable-idle"></a><a id="hardware-backup-reserve-v250"></a><a id="enabledisable-optimizer"></a><a id="prerequisites"></a><a id="manual"></a><a id="ai-plan-explanation"></a><a id="via-powersync-automations"></a>[Optimization Settings](Optimization-Settings) | Earlier detailed links lead to this reference. |
| <a id="ha-optimiser-access"></a>[HA Optimiser Access](HA-Optimiser-Access) | Earlier detailed links lead to this reference. |
| <a id="off-grid-curtailment-in-the-optimizer-v2120"></a>[Curtailment](Curtailment) | Earlier detailed links lead to this reference. |
| <a id="confidence-decay-dynamic-pricing-only"></a><a id="example"></a><a id="asymmetric-decay"></a><a id="opt-in-amber-forecast-confidence"></a><a id="technical-optimizer-details"></a><a id="solve-cycle"></a><a id="inputs"></a><a id="price-processing"></a><a id="lp-formulation"></a><a id="economic-model"></a><a id="constraints"></a><a id="export-permissions"></a><a id="action-mapping"></a><a id="execution-layer"></a><a id="optimizer-reserve-vs-hardware-reserve"></a><a id="runtime-safeguards"></a><a id="why-the-schedule-may-look-conservative"></a>[Optimization Technical Reference](Optimization-Technical-Reference) | Earlier detailed links lead to this reference. |
| <a id="away-mode"></a><a id="how-to-use"></a><a id="recovery-status"></a>[Controls and Automations](Controls-and-Automations) | Earlier detailed links lead to this reference. |
| <a id="forecast-sensors"></a>[Sensors](Sensors) | Earlier detailed links lead to this reference. |

## Negative import solar production control

The optional [negative import solar policy](Negative-Import-Solar) can remove controlled PV from the plan during negative retail buy-price slots. Whole-site forecasting requires the explicit all-PV setting and confirmed device controls. Deliberate stops are excluded from solar forecast learning. Off-grid projections exclude negative import slots.

### Local AI response time

For Ollama, Open WebUI and other local OpenAI-compatible providers, **Local AI timeout (seconds)** defaults to **120 seconds** and accepts **30–600 seconds**. Set it in the AI Plan Explanation card’s settings or the integration’s AI explanation options. The card waits five seconds longer than the server budget; a compatibility retry shares the same budget. Reload the dashboard after updating to load the new control. Reasoning and effort settings remain controlled by your local server.

Native Charge on Solar settings can use PowerSync Fleet or Teslemetry. Both retain the same VIN ownership protections; settings readback does not prove physical solar charging. See [native solar services](Services-Reference#native-tesla-charge-on-solar) for setup and recovery.

## Paired Tesla spread dispatch

Paired Powerwall gateways also expose the persistent **Allow on-grid solar curtailment** permission through the [local control action](Services-Reference#tesla-powerwall-local-control). This works alongside the existing zero-export policy; enabling it alone does not request a PV output target. It is not an all-PV-off control and does not establish support for independently controlled AC-coupled solar. Confirm live solar and grid power before relying on physical curtailment.

A paired Tesla site with a configured Powerwall LAN address can enable **Spread Export** and **Spread Import** in **Dispatch behaviour**, or with the corresponding HA switches. Mobile shows these controls for the same paired HA capability. Spread Export distributes planned export across eligible windows; Spread Import distributes planned grid charging across same-price windows. Reserves, site limits, fresh telemetry and control ownership still apply.

Spread Import reserves the planned draw of PowerSync-managed EVs when redistributing battery charging. Supported native Tesla charge windows remain fixed forecast demand in the home-load model; PowerSync does not take vehicle control for those windows. Fresh local battery renewals also account for actual site consumption, including EV charging. Keep gateway site limits configured; software targets do not replace enforced connection limits.

These switches are specific to the Home Assistant optimiser. PowerSync Cloud uses its own planning controls and does not expose Spread Import/Export. A Powerwall paired only for Cloud relay without a usable HA gateway address does not qualify for HA spread dispatch.


### Calibration deferral

Paired Tesla gateways can expose a manual whole-hour calibration-delay action when their status endpoint reports support and an available allowance. This is separate from **Refresh calibration**, which only clears PowerSync's local guard. Requesting a deferral never clears that guard or resumes optimiser dispatch. Unimplemented/missing status disables the selector, and a command acknowledgement is not physical proof that calibration moved. See [local control actions](Services-Reference#tesla-powerwall-local-control).

### Minimum automatic explanation interval

In **Settings → Devices & services → PowerSync → Configure → Smart Optimization → AI Plan Explanation**, enable **Automatically refresh explanations** and set **Minimum automatic explanation interval (minutes)**. The interval accepts **5–1440 minutes** and defaults to **5** for existing and new installations; choose **30** to reduce requests when prices change every five minutes.

Automatic requests explain the newest materially changed committed plan after the interval, with a short debounce. Optimizer refreshes and battery controls continue independently. Manual **Refresh Explanation** remains immediate, and an older explanation stays marked stale when the plan changes. Changing AI settings cancels queued automatic work; restarting Home Assistant resets the timer.


## Home Assistant events and EV stop warnings

PowerSync publishes `power_sync_optimizer_action` for current battery action evaluation, Monitoring Mode and recorded runtime targets. `power_sync_ev_command` exposes recorded EV command and ownership results. A successful request is not proof of physical charging or stopping; only newer stopped telemetry is marked `physical_confirmation: true` with `command: stop_observed`.

Use `power_sync_ev_stop_failed` to trigger a phone notification when a recorded stop fails. PowerSync also creates a persistent **PowerSync: EV stop needs attention** warning in HA, with one unresolved warning per instance/loadpoint. Newer stopped telemetry clears it; a successful retry alone does not. Tesla observation and standalone Zaptec polling can also warn when fresh telemetry still reports charging at least 90 seconds after a stop. Missing or stale telemetry cannot establish the result, and other chargers need an independent power-sensor check for accepted requests that do not take effect.

See the [event payloads and phone-notification example](https://github.com/bolagnaise/PowerSync/blob/main/docs/ha-action-events.md). These events do not bypass command permissions or send extra charger commands. Keep a separate HA automation monitoring actual charger power and home battery level when independent protection is needed.

## Multiple cars sharing one generic charger

In **EV Charging → Shared charger vehicles**, add each car with its SOC sensor and usable battery capacity. Each car keeps its own Smart Schedule target and weekly departure times. Select the car before plugging it in; selecting it restores those saved settings.

Stop charging, unplug the current car and wait for a fresh disconnected charger reading before changing the selection. PowerSync refuses a change while a charger command, charging session or recovery is still active. Vehicle identification is manual. Missing selection or unavailable selected-car SOC blocks Smart Schedule charging rather than borrowing another car's battery percentage.

The configured power meter and connector-status sensor must describe the physical charger. That meter contributes once to EV/Home load accounting whichever car is connected. Existing single-car setups continue to work until shared-charger profiles are configured. Update through HACS and restart Home Assistant to use this feature.

## Measured charging sources

During uninterrupted measured charging, PowerSync reconciles stepped battery SOC readings against the cumulative measured charge. This prevents normal SOC update timing from gradually replacing known charging sources with unknown energy and changing the stored-energy cost used by optimization. Previously accumulated unknown energy is retained; telemetry gaps, discharge, capacity changes and restarts start a new measurement period.

## EV battery preservation during battery charging

EV home battery preservation blocks battery discharge while still allowing the optimizer to charge the battery. On GoodWe, a charging interval can use `charge_pv`; when that interval ends and EV preservation remains active, PowerSync reapplies `conserve`. Site import limits can reduce or pause EV charging even when the electricity price qualifies.
