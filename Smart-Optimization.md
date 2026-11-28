# Smart Optimization

Smart Optimization plans battery charging, export and self-consumption using current electricity rates, expected solar and household demand, battery state of charge, and site limits. The rolling plan covers up to 48 hours in five-minute slots. PowerSync recalculates it as prices and measurements change.

## Get a usable plan

1. Select a supported [battery connection](Connection-Methods) and [electricity provider](Electricity-Providers). Check live battery state of charge (SOC), power readings and tariff timestamps.
2. Configure a [solar forecast](Weather-and-Solar-Forecasts) for your arrays or select **No solar installed**. Ensure Home Assistant records your household load.
3. Open **Configure > Smart Optimization**. Set the [goals, reserves and site constraints](Optimization-Settings). Pair and verify [HA optimiser access](HA-Optimiser-Access).
4. Review the current plan. Start with Monitoring Mode if you want to see decisions before automatic dispatch. Confirm battery, grid and solar power after enabling control.

## How It Works

The optimizer chooses when to charge from solar or permitted grid supply, use stored energy at home, and export where allowed. Startup waits for prior battery restoration and usable site readings. When GoodWe readings recover after startup, planning can run immediately once restoration finishes.

### Price interval boundaries

Current retail rates take priority over overlapping forecasts for the same interval. Compare the same forecast mode and time when checking Amber. Rates contribute only where their validity overlaps the planning window. The [technical reference](Optimization-Technical-Reference#price-processing) explains how the solver adjusts uncertain prices and models tariff features.

### Plan updates

During a routine refresh, the dashboard keeps the last completed plan. When you select Standard, Profit Max, or Cost Neutral, the dashboard shows the replacement as queued or calculating. The new plan appears after the planner checks reserves and dispatch constraints, and the current battery control stays visible while it works.

When the primary solver cannot provide a usable result, the fallback planner can use expected solar before scheduling a paid grid top-up. Forecast load, solar timing, a Charge By Time deadline and charge restrictions can still make grid charging necessary.

### Solver timing and EV charging

Each primary HiGHS solve has a 30-second allowance. Command-mode and Cost Neutral checks can use additional solves. A feasible incumbent can still pass the schedule checks after an allowance expires. The optional search for preferred free charging slots has up to three seconds per attempt and shares a twelve-second allowance for the planning cycle. If that search yields no usable result, PowerSync keeps the primary result and runs the normal schedule checks. Solve diagnostics record the attempts, the selected result and the fallback reason.

During free import, Cost Neutral can charge the home battery from the grid while a solar-only EV uses surplus solar. With multiple EVs, each car keeps its own permitted sources. The combined plan still has to fit the site import limit.

<a id="solcast-forecast-refreshes"></a><a id="solcast-forecast-refreshes-1"></a>
<a id="automatic-solcast-quota-fallback"></a><a id="live-solar-forecast-correction"></a>

### Solar forecasts with curtailment enabled

Export curtailment keeps available solar in the forecast. The solver models surplus curtailment alongside the battery and EV plan. A verified whole-site [negative-import PV stop](Negative-Import-Solar#optimizer-and-evidence) can reduce usable forecast production. See [Weather and solar forecasts](Weather-and-Solar-Forecasts) to select a provider, configure quota fallback or enable live correction.

## Understanding the Schedule

| Planned action | Purpose |
| --- | --- |
| Charge | Planned grid battery charging within the charge restrictions and site limits |
| Export | Planned battery discharge to the grid where export is allowed |
| Solar Export | Direct solar export during a supported solar charge hold |
| Idle | Hold SOC for a later charge, household demand or export opportunity |
| Self Consumption | Normal operation. Solar and stored energy can serve the home, subject to reserve and hardware limits |
| Off Grid | Island an eligible Powerwall during a permitted window |

<a id="action-model"></a><a id="features"></a><a id="forecast-sensors"></a>

The plan shows estimated cost, battery level, power and actions. Estimates include expected solar, home and EV consumption, battery charging and battery discharge. For example, 6 kW battery discharge with 1 kW household load and no other flow leaves 5 kW for grid export.

**Current control** follows the current battery action and owner. Check the source, time remaining, acknowledgement and restoration state. Compare the [optimizer forecasts](Sensors#forecast-sensors) with measured readings. Use [measured grid and battery power](Sensors#core-sensors) to verify what happened.

### Planned power ranges

An interval such as **100 W–5.0 kW** combines adjacent slots with different planned rates. A single displayed rate means the slot targets round to that rate.

### When the optimizer cannot find a usable plan

The dashboard shows **Optimizer degraded**. PowerSync returns optimizer-controlled batteries to self-consumption and tries again at the next optimization interval. The battery can serve household load down to its hardware reserve and charge from surplus solar. Manual battery controls retain ownership.

<a id="charge-by-time-fallback-plans"></a>

### Charge By Time

When a usable plan is available, the optimizer can use later forecast solar to fill the battery after household use. Holding energy may still be needed when available solar, charger limits, other control ownership or site limits leave too little time. A prolonged solver failure can delay charging or cause the battery to miss its target. Use [Charge By Time settings](Optimization-Settings#core-goals) to configure the deadline and target.

### When Idle is useful

The planner can hold SOC for a more expensive household interval or hold early in a flat-price period before a later grid charge, avoiding a discharge-and-recharge cycle. A solar-only charge later does not qualify for that flat-price rule. Use [Disable Idle](Optimization-Settings#disable-idle) if you prefer the battery to follow household demand during those periods.

## Load Forecasting

PowerSync builds its home-load forecast from the most recent 30 days of usable Home Assistant Recorder history. It groups readings by local weekday and time, gives recent readings more weight, and clips outliers where enough samples exist. It fills sparse time buckets from similar weekdays or weekends and smooths the result. Without usable history it uses a basic residential profile. A [weather input](Weather-and-Solar-Forecasts) can improve temperature-sensitive load estimates.

<a id="away-mode"></a>

Turn on [Away Mode](Controls-and-Automations#away-mode) before a long absence and turn it off on return so unusually low holiday consumption does not become the normal baseline.

<a id="tesla-vehicle-schedule-availability"></a><a id="existing-tesla-vehicle-schedules"></a>

### EV demand

[EV charging and optimizer integration](EV-Smart-Charging#optimizer-integration) covers PowerSync Smart Schedule and battery preservation. [Native Tesla schedules](EV-Smart-Charging#include-tesla-schedules-in-household-planning) contribute forecast demand per car. For an external or read-only charger, publish a [forecast-only EV load](EV-Smart-Charging#forecast-only-ev-load) in a Home Assistant sensor.

### Historical EV demand

**Use historical EV data** under **Battery & forecast inputs** estimates a car’s weekday return time and energy needed after driving. It is off by default and needs at least two comparable weekdays with usable vehicle SOC and presence observations. PowerSync uses available Recorder history and up to 56 days of bounded local observations. Away Mode suppresses routine estimates. A missed return estimate expires. Your own answer, navigation home or a range shortfall take priority; see [Away cars](EV-Smart-Charging#away-cars).

Actual presence and battery readings replace the estimate on return. External planned EV load takes priority, including an explicit forecast of zero. The estimate influences household planning. Starting a charge still requires normal EV eligibility and live safety checks.

<a id="stored-energy-acquisition-cost"></a><a id="measured-charging-sources"></a>

## Stored battery energy cost

PowerSync values measured solar charging at zero acquisition cost, grid charging at the measured import cost, and unknown energy conservatively from import prices. Fresh, timestamped power samples are used once to reconcile movement in SOC. This preserves measured origin when SOC updates in steps or charging pauses with continuous zero-power measurements. Discharge reduces each source share and retained cost proportionally.

Paired Powerwalls prefer consistent fresh local SOC and power. Unavailable or incomplete local samples use cloud readings and conservative reconciliation. Telemetry gaps, discharge, reloads and capacity changes end an unfinished tracking episode. Unexplained increases stay unknown. After a restart, saved inventory waits for measured SOC before reconciliation.

<a id="battery-efficiency-learning-at-full-charge"></a><a id="saving-accounting-and-learning-history"></a>

### Efficiency and saved history

See [Learn battery efficiency](Optimization-Technical-Reference#economic-model) for the cycle criteria and how PowerSync uses learned efficiency. PowerSync batches energy origin, daily cost and learning history writes. The first changed sample starts a five-minute save period that continued polling does not postpone. Normal shutdown flushes pending changes. An interrupted shutdown or disk failure can lose unsaved updates.

<a id="cost-neutral-export-timing"></a><a id="cost-neutral-solar-credits"></a>
<a id="solar-recharge-before-protected-exports"></a>

## Export goals and reserves

Use [Cost Neutral](Optimization-Settings#cost-neutral-mode) to target daily cost recovery, or [Profit Maximisation](Optimization-Settings#profit-maximisation-mode) to seek eligible margins. Planned solar charging before a protected export window can contribute to energy available above the forecast household requirement. Solar used directly or arriving later cannot contribute to that window.

### Reserve details and current export guard

**Reserve details** shows the saved manual minimum, forecast recommendation and its freshness, active software export floor, and the saved hardware reserve baseline when its source is verified. The saved baseline describes the value used for restoration. Use battery readback to check the live setting.

The current guard reports **blocked** when the reserve prevents export, **limited** when a positive shorter duration is safe, or **unknown** when available readings cannot establish a duration. The **Current Action** sensor’s `reserve_visibility` and `export_reserve_decision` attributes show the available evidence and command outcome for the current plan and slot. No applicable current decision is reported as `null`.

<a id="ev-home-battery-preservation-status"></a><a id="ev-battery-preservation-during-battery-charging"></a>
<a id="multiple-cars-sharing-one-generic-charger"></a><a id="rate-management-inside-native-tesla-windows"></a>

## Charger coordination

[EV battery preservation and shared charger setup](EV-Smart-Charging) are covered in the EV guide. [Rate management inside Tesla windows](Tesla-Native-Window-Rate) covers supported current control when Tesla owns the schedule.

<a id="tesla-battery-output-and-native-site-limits"></a><a id="paired-powerwall-spread-import"></a><a id="paired-tesla-spread-dispatch"></a>
<a id="powerwall-local-target-power"></a><a id="powerwall-export-at-low-soc"></a><a id="tesla-tariff-control-and-local-connectivity"></a>
<a id="powerwall-export-permission-readback"></a><a id="powerwall-tariff-discharge-confirmation"></a><a id="tesla-restart-cleanup"></a><a id="calibration-deferral"></a>

## Powerwall dispatch

[Preferred battery control](Services-Reference#preferred-battery-control) selects how Powerwall handles Max and optimizer actions. [Spread Import and Export](Optimization-Settings#spread-import-across-window) require eligible target power control. [Advanced Powerwall controls](Advanced-Powerwall-Controls) covers native settings, fixed battery watts, calibration, and backup preparation.

When changing the control method, wait for restoration of the previous session. A failed restore keeps the original method and recovery information. See [Powerwall dispatch services](Services-Reference#paired-powerwall-local-dispatch) for local and tariff-specific safeguards.

### Sungrow optimizer export targets

Sungrow SH Modbus optimizer export targets refer to grid export. PowerSync applies a separate limit while leaving battery power available for the house, then restores the temporary limit when export ends. This includes small Cost Neutral export slots with Spread Export off. Native iHomeManager has its own dispatch route. Manual force discharge on SH Modbus targets battery output.

<a id="negative-import-solar-production-control"></a><a id="enabling-monitoring-mode"></a>

## Monitor, verify and recover

When you enable Monitoring Mode, PowerSync restores the battery setting or temporary reserve it owns before blocking later automatic battery commands. If it cannot confirm cleanup, the switch remains off and the recovery state is kept. Use [Controls and automations](Controls-and-Automations#plan-command-and-result) to check ownership and outcome. For an EV stop alert, see [EV notifications and recovery](EV-Smart-Charging#verify-a-stop-and-recover).

<a id="home-assistant-events-and-ev-stop-warnings"></a>

The [Home Assistant action events reference](https://github.com/bolagnaise/PowerSync/blob/main/docs/ha-action-events.md) lists the optimizer and EV command events and an example automation for `power_sync_ev_stop_failed`.

<a id="local-ai-response-time"></a><a id="minimum-automatic-explanation-interval"></a>

## AI Plan Explanation

**Refresh Explanation** can summarize the current plan. **Right now**, **Next**, **Why this plan** and **Expected outcome** show short answers. Expand **Details** and **Forecast windows** for the timeline and estimated solar and home use. A valid overlong response can use a short built-in summary. Invalid responses can leave an earlier explanation marked stale.

Configure the provider, local timeout and **Minimum automatic explanation interval (minutes)** under [AI Plan Explanation settings](Optimization-Settings#ai-plan-explanation). The explanation describes the projected plan. Check current action, device readback and power readings for the outcome.

## Related references

| Reference | Use |
| --- | --- |
| <a id="optimization-settings"></a><a id="auto-apply-optimizer-reserve"></a><a id="cost-neutral-mode-v212997-daily-setting-v2121008"></a><a id="configure-cost-neutral"></a><a id="profit-maximisation-mode-v2121059"></a><a id="minimum-battery-export-price-and-solar-export"></a><a id="how-profit-max-values-stored-energy"></a><a id="profit-max-off-vs-on"></a><a id="what-changes-internally"></a><a id="what-does-not-change"></a><a id="when-to-use-it"></a><a id="account-specific-export-tiers"></a><a id="example-flow-power-happy-hour"></a><a id="example-globird-zerohero"></a><a id="spread-export-across-window"></a><a id="behaviour"></a><a id="supported-batteries"></a><a id="how-to-enable"></a><a id="spread-import-across-window"></a><a id="behaviour-1"></a><a id="supported-batteries-1"></a><a id="how-to-enable-1"></a><a id="disable-idle"></a><a id="hardware-backup-reserve-v250"></a><a id="enabledisable-optimizer"></a><a id="prerequisites"></a><a id="manual"></a><a id="via-powersync-automations"></a>[Optimization Settings](Optimization-Settings) | Settings, goals, reserves and dispatch |
| <a id="ha-optimiser-access"></a>[HA Optimiser Access](HA-Optimiser-Access) | Pairing and resuming automatic control |
| <a id="off-grid-curtailment-in-the-optimizer-v2120"></a>[Curtailment](Curtailment) | Solar and battery export controls |
| <a id="confidence-decay-dynamic-pricing-only"></a><a id="example"></a><a id="asymmetric-decay"></a><a id="opt-in-amber-forecast-confidence"></a><a id="technical-optimizer-details"></a><a id="solve-cycle"></a><a id="inputs"></a><a id="price-processing"></a><a id="lp-formulation"></a><a id="economic-model"></a><a id="constraints"></a><a id="export-permissions"></a><a id="action-mapping"></a><a id="execution-layer"></a><a id="optimizer-reserve-vs-hardware-reserve"></a><a id="runtime-safeguards"></a><a id="why-the-schedule-may-look-conservative"></a>[Optimization Technical Reference](Optimization-Technical-Reference) | Forecast processing, solver and command safeguards |
| <a id="how-to-use"></a><a id="recovery-status"></a>[Controls and Automations](Controls-and-Automations) | Manual ownership and Away Mode |
| [Sensors](Sensors) | Measured power, forecast and current status entities |
