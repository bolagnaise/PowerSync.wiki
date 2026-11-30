# EV Smart Charging

Choose the vehicle or charger that PowerSync can control, then choose how it should charge. A site can also publish a [forecast-only EV load](#forecast-only-ev-load) when another system owns charging.

## Configuration

1. In Home Assistant, open **Settings > Devices & Services > PowerSync > Configure > EV charging**. Select the [charger or vehicle connection](#supported-ev-chargers) and its status, power and SOC sources.
2. Set applicable electrical ceilings in [EV load management](EV-Load-Management) and [Grid & site constraints](Optimization-Settings#grid--site-constraints).
3. In PowerSync Mobile, open the **EV** tab. Under **Smart charging**, choose **Smart schedule**, **Solar surplus**, **Price level**, or **Scheduled**. Use **EVs and chargers** to set up equipment and **Home power** for site and phase limits. Home Assistant also provides [actions for enabling these modes](#home-assistant-charging-mode-actions).
4. Confirm a charge with fresh readings from the selected car or charger.

## How It Works

EV charging can run with the battery optimizer switched off. Scheduled Charging and Price Level can read the current EPEX, Octopus or Localvolts retail rate directly. When the battery optimizer includes Smart Schedule, it updates the joint plan on its five-minute cycle. Site, charger and session limits apply at runtime. PowerSync can adjust or pause managed charging as household demand and battery charging change. It applies the lowest available ceiling. An active Dynamic EV session reads changes to **Maximum grid import** during operation. Other applicable ceilings continue to limit the session when you clear this setting.

## Charging Modes

| Mode | When it charges |
| --- | --- |
| Smart Schedule | Plans toward the selected SOC and departure goals using the strategy below |
| Solar Surplus | Starts when measured surplus meets the configured minimum for the full start delay |
| Scheduled Charging | Evaluates the configured windows, price and home-battery conditions for each eligible vehicle |
| Price-Level Charging | Charges when import price and home-battery conditions allow |

Choose the Smart Schedule strategy for each vehicle.

| Strategy | Use |
| --- | --- |
| Solar Only | Use eligible solar surplus or an active free-grid period |
| Prefer Solar | Prioritize solar and use low-cost grid energy when needed |
| Cheapest | Use the lowest-cost eligible grid or solar windows |
| Meet Deadline | Plan enough eligible charge before departure |

Smart Schedule uses the actual length of each price interval. For example, a 6 kW charger can draw 0.5 kWh during a five-minute cheap period. For overnight charging, the next departure determines which day's price limit and priority apply.

Clearing all departure times clears the saved deadline. Meet Deadline then plans based on cost. All four strategies can use an eligible free-grid period, including a partial free window before the deadline. Vehicle availability, target SOC, charger limits, demand restrictions and site limits still apply.

**Prefer Solar** can switch to an eligible free-grid period if the live surplus falls below the car's minimum after reserving power for the home and battery.

During a free-grid Smart Schedule window, the home battery gets priority. PowerSync learns a usable battery acceptance level from fresh measurements with proven headroom, then reserves room for household changes. It discards the estimate after the charging session. Tesla BLE and Teslemetry Bluetooth normally refresh allocation every 10 seconds. Cloud-only sessions normally refresh every 30 seconds.

### Charging ownership and external starts

PowerSync tracks a single controller for each physical charging session. Scheduled Charging can take over eligible Solar Surplus charging and preserves Manual, Smart Schedule and external ownership. It reconciles each car independently. A confirmed stop retires the old session so a later eligible decision can start another.

When Tesla command recovery holds a Scheduled start, PowerSync shows the vehicle as waiting and keeps control for the next eligible retry. Charging history begins once the car confirms charging. For dynamic charging, intervals with insufficient evidence to identify the energy source count toward total energy. Solar and grid energy and cost estimates exclude those intervals. If the previous command has finished and the same vehicle and charging control are still available, PowerSync can set the permitted current before retrying Start.

Scheduled Charging can use fresh **Stopped** and near-zero current or power from the configured Tesla BLE bridge to retry a missed start. For a VIN paired with a BLE bridge, the bridge can supply this evidence when the native charging status is missing or stale. Fresh native readings showing charging or positive draw keep the existing session in place. A retry still has to meet the normal schedule and price conditions.

From PowerSync v2.12.1802, Scheduled Charging can request the Powerwall hold immediately if the optimizer planned to charge but no force charge is active. PowerSync also keeps an existing Powerwall hold if the shared EV headroom check blocks cloud tariff charging.

Choose **Externally Started Charging** for each vehicle. **PowerSync controls charging - recommended** lets automatic modes enforce their limits and change current for eligible external starts. **Allow hands-off external charging** leaves the session in external control until unplugged. A manual action or Boost can take control. Automatic plug-in charging and a start from the vehicle app can look the same, so choose the policy for both cases.

Price-Level Charging uses fresh status or measured power from the configured charger before enforcing its limit on an untracked Generic, OCPP or Zaptec session. Offered OCPP power and the on/off switch are insufficient evidence. A pending PowerSync start is cancelled when that mode becomes ineligible.

### Configure Solar Surplus

Enable **Solar Charging** for eligible vehicles under **Your EVs & Chargers**. Turning it off requests cleanup of that vehicle’s active Solar Surplus session on the next control update. A fresh stationary Tesla Fleet reading of zero current and power can release a waiting session that PowerSync never started without sending a Stop.

If Smart Schedule is enabled for a vehicle, standalone Solar Surplus stops at its Smart Schedule target. For a Tesla, the lower of that target and the charge limit reported by the car applies. Turning Smart Schedule off leaves the Tesla charge limit in effect. Solar Surplus skips cars at their ceiling when choosing the next vehicle.

From v2.12.1845, standalone Solar Surplus also leaves a car alone while that car's Smart Schedule has decided to charge it, for example in a planned grid or free-power window, including between Smart Schedule's start retries. Previously Solar Surplus could take the car at 0 A between retries, and each handover needed a Stop that a sleeping Tesla could not confirm, which then blocked Smart Schedule's Start. Solar Surplus can use the car again within two minutes of Smart Schedule no longer wanting to charge it.

From v2.12.1888, Smart Schedule and Solar Surplus can charge from live surplus outside Smart Schedule's planned windows. Before, a car whose next planned window was later stayed at 0 A while solar was exporting, because the optimizer's empty plan outside those windows counted as a pause. Inside a planned window, the optimizer's plan for the slot still applies.

While Smart Schedule is enabled, changing the target in PowerSync updates the paired Tesla, and changing the limit in Tesla updates the saved schedule. When first linked with different limits, the lower value applies unless you enter a new target. The car must report a fresh limit before PowerSync can confirm the change. A sleeping or disconnected Tesla catches up when it next reports. Turning Smart Schedule off stops the link.

A drop below minimum surplus resets the Start delay. When current Tesla state and measured power confirm a stopped car, PowerSync stops reserving its old commanded load as real consumption. Incomplete readings retain the conservative allowance. Solar Surplus can stop a Tesla that starts charging on plug-in below the home-battery minimum when the same-vehicle readings establish charging and the external-start policy permits control.

For Tesla Solar Only, live or explicit charging phases take precedence over **Home electrical phases**. At 240 V, 8.1 kW across three phases is about 11 A per phase. If Home Assistant raises the allowed charging-current ceiling during a session, Tesla can receive a higher request when surplus is still sufficient.

## Solar Surplus during negative export prices

On Sigenergy and Sungrow, an eligible Solar Surplus session can briefly lift the
native export limit to discover PV hidden by curtailment. This is a timed trial,
not a standing exemption for a plugged-in car. PowerSync reapplies the price
limit when increased EV consumption is observed, the trial expires, or conditions
become unsafe. Startup includes the configured sustained-surplus delay; repeated
trials share a site cooldown. Unknown EV SOC alone does not establish charging.

An unfinished native restoration is retained across reload and retried against
fresh inverter readback. Hardware or communication failures can delay physical
restoration; command acceptance alone is not proof that export stopped. Other
controllers' idle solar-load trials are bounded separately and are not counted
as measured surplus. A negative import price does not by itself authorize Solar
Surplus to charge from the grid.

## Supported EV Chargers

| Charger or vehicle | Connection |
| --- | --- |
| Tesla | Fleet API, Teslemetry, an ESPHome Tesla BLE bridge, Teslemetry Bluetooth, or a supported combined setup |
| OCPP | Charger entities exposed by the Home Assistant OCPP integration |
| Zaptec | Zaptec integration entity or direct Zaptec Cloud API |
| Generic | A writable HA switch and optional current-control number, with usable status or power telemetry |
| Sigenergy EVAC or EVDC | Sigenergy Modbus endpoint and matching charger type |

### OCPP Chargers

Set up the Home Assistant OCPP charger before enabling the PowerSync connection. PowerSync uses its status, session and current-control entities. The legacy WebSocket setting is retained for existing configurations. OCPP automation triggers use status and energy entities registered to that integration. See [OCPP vehicle SOC](#ev-soc-sensors-with-ocpp) for fallback sensors.

### Tesla Vehicle Charging

Configure vehicle controls under **EV charging** independently of the Powerwall energy site. Assign each vehicle the matching BLE device prefix or VIN mapping. **Both** uses the configured local connection first and can fall back to cloud if wake fails before a command. An uncertain submitted request requires confirmation or recovery before another charging write.

Use fresh telemetry from the same VIN to establish location and plug state. An equally recent away report takes priority over a conflicting home report. A recent unplug from a serial-matched Wall Connector can block a start while the car still reports plugged in. With a matched connector, an open contactor and fresh current and power can confirm stopping even if the connector draws standby power.

When Smart Schedule takes over a Tesla that was waiting for surplus solar, PowerSync can skip the Stop command if fresh readings confirm the car is stopped and drawing no power. If either the vehicle state or its control route is uncertain, PowerSync keeps the normal Stop and confirmation checks.

From PowerSync v2.12.1815, Boost can take over from a waiting Solar Surplus controller once fresh readings confirm the Tesla is stopped. A handoff that fails before Start shows the reason and clears the temporary Boost record. Submitted commands that await vehicle confirmation remain in transport recovery.

From v2.12.1817, **Both** can use fresh stopped, zero-current and zero-power readings from the matched Bluetooth bridge for this handoff even when the vehicle has an active Tesla Fleet route. It also uses those readings when Solar Surplus stops waiting because of its charge ceiling. Unresolved commands or newer evidence of charging still require the normal checks.

From v2.12.1818, when the shared site safety check refuses Boost before a Tesla Fleet Start, PowerSync shows the reason and allows a later retry after the safety check passes. An older expired Boost can clear while Solar Surplus is still waiting if a new report for the same car confirms it is stopped at zero current and power.

From v2.12.1840, Solar Surplus no longer sends a Stop just because a Tesla's battery level is briefly unavailable, provided PowerSync itself already stopped the car at 0 A and the car's own readings show it isn't charging. The car stays stopped and the rate is not raised until the battery level returns. When Smart Schedule or Boost takes over such a session, PowerSync also skips the extra Stop before its Start. A sleeping Tesla can't confirm a Stop, and an unconfirmed Stop holds later charging commands until recovery, which could block the next Smart Schedule window. A pending or unconfirmed command, a Start after the last Stop, readings that show charging, or a car with no charging-state reading still get the normal Stop.

From v2.12.1854, Boost takes over a Tesla that Smart Schedule, Solar Surplus or another automatic mode is already charging without stopping it first. PowerSync ends the old session, keeps the car charging, and raises the rate to the Boost current. Before this, Boost stopped the car and then started it again. On Bluetooth-controlled cars the unconfirmed Stop held later commands, so the Boost Start was refused and the car was left stopped. Boost keeps the normal Stop and Start when the car's own readings do not show it charging, when the session has not started, or when a command is still unresolved.

For a Tesla still waiting to start, Solar Surplus treats draw below one amp as standby when charging telemetry supplies no charging indication and there is no unresolved Start. Standby draw alone does not trigger repeated Stop commands.

From PowerSync v2.12.1801, when Smart Schedule ends its own Tesla BLE session while the car is waiting for solar, it skips Stop if fresh readings from the paired bridge confirm the car is stopped and drawing no power. If charging is active or the readings are uncertain, the normal Stop and confirmation checks still apply.

When Price Level takes over from Solar Surplus, PowerSync can keep an already charging Tesla running through Tessie. A fresh report for that car must confirm that both its measured and requested current fit the incoming plan. If the plan prohibits grid imports or PowerSync cannot verify the vehicle state, the normal start checks apply.

If the Tessie report becomes unavailable or no longer fits the Price Level plan during the handoff, Solar Surplus keeps control and Price Level can try again at a later evaluation.

In **Both** mode, Smart Schedule can use a fresh battery reading from the car's paired BLE bridge when Fleet and Teslemetry have no usable battery reading.

Tesla Smart Schedule confirms a start with fresh charging state plus measured current or power, allowing up to 90 seconds. An already charging car can be recovered after restart without a second start. For an unconfirmed start, PowerSync can request a vehicle-specific compensating stop and retry planning with a backoff. A BLE Start is blocked when fresh state reports **Complete**. See [Tesla BLE reliability](Tesla-BLE-Reliability) for firmware freshness support, confirmation budgets, and recovery across providers.

The active vehicle/charger current limit can be lower than the configured Smart Schedule maximum. Check the circuit and EVSE rating before changing the limit. For a manual **Solar Only** or **Limited Grid + Solar** request, check the measured charging state after the banner confirms PowerSync accepted the request.

A timed manual **Solar Only** session can start from sustained live surplus while Smart Schedule is enabled, even when the next scheduled charge is later. Smart Schedule keeps its plan for when it takes control again.

### Zaptec

Configure a Zaptec switch from Home Assistant or choose direct Zaptec Cloud. Direct mode verifies that the saved installation belongs to the charger before setting current. Reconnect Zaptec in PowerSync's Home Assistant integration options if current control is refused because the association could not be verified. Installation-current changes have a 15-minute minimum interval. A fresh readback can verify an unchanged allocation without another write.

Zaptec can show a charging session at 0 W while the car is waiting to draw power. PowerSync confirms a start once a charger poll detects power or phase current. It holds Price Level battery protection while a start or stop is pending. A completed session releases its protection, and stop confirmation requires valid readings from a poll started after the request. Quick EV Charge has its own control session, so **Preserve Home Battery** in Price Level applies only to Price Level sessions.

Ambiguous vehicle discovery blocks starts. A shared price rejection can still stop the charger when every candidate’s policy permits it.

### Generic Charger

Select the switch that can start and stop charging. Add confirmed status or measured power so PowerSync can verify starts. Select an amps entity for variable current and optional plug and SOC readings to enforce vehicle-specific conditions. A fallback SOC sensor is used only when the primary one is invalid or unavailable.

Generic starts wait up to **150 seconds** by default for fresh status or measured positive power. Set **Generic charger start confirmation timeout** to **30–300 seconds** to suit your reporting interval. If confirmation is missing, PowerSync attempts a compensating stop unless a different owner has taken over. Later charging feedback is reconciled under the current ownership and external-start policy.

<a id="generic-chargers-with-onoff-control"></a>

For switch-only Price-Level battery-target control, PowerSync pauses when the budget falls below the configured full charge draw. Select a supported amp control entity for reduced positive rates. Use measured current or charging power to verify the result.

If your inverter already reduces battery charging as household demand rises, enable **Prioritise switch-only charging in Price Level** in the Home Assistant integration's **EV Charging** options. It applies to Price Level sessions that allow grid import when phase-aware EV load management is off. Dynamic EV budgets the charger against measured grid import and the EV plan without reserving extra power for the battery. Enter the charger's full current correctly. Before turning the switch on, including after a configured wake action, PowerSync checks that the full draw fits the available site capacity and any current EV plan. An already-on charger uses the separate start confirmation timeout above while its status or power reading catches up.

### Multiple cars sharing one generic charger

In PowerSync Mobile, use **EV > EVs and chargers > Shared charger vehicles** to add each car with its SOC sensor and usable capacity. Each car stores its own Smart Schedule target and departure times. Stop and unplug the current car, wait for a fresh disconnected charger reading, then select the next vehicle. A missing selection, unavailable SOC, or an unresolved session or recovery blocks the relevant schedule or selection. The physical charger’s measured power contributes once to site EV power.

### Sigenergy EVAC / EVDC

Set **Sigenergy charger type** and the Modbus host, port and slave ID. EVAC supports repeated starts. EVDC uses conservative one-shot start protection and can vary the rate when a supported charge-power limit entity is available. For EVAC Price-Level, a fresh confirmed unplug can release that session’s home-battery request.

<a id="ev-sensors-v265"></a>

### EV Sensors

Use [EV sensors](Sensors#ev-sensors) to inspect measured power, vehicle SOC and freshness. A stale or sleeping Tesla record can obscure charging status. Fresh matching BLE or Wall Connector readings can establish live charge independently.

### Charging Parameters

| Setting | Description |
|---------|-------------|
| **Departure Time** | When you need the car ready |
| **Target SOC** | Desired battery percentage |
| **Charging Mode** | Solar Only, Prefer Solar, Cheapest, or Meet Deadline |
| **Home Battery Minimum** | Don't discharge home battery below this for EV charging |
| **Maximum grid price** | Highest eligible import price for Smart Schedule, in the site’s minor currency units per kWh. The initial vehicle limit is 25. |

Open **EV → Smart schedule**, select the vehicle and tap **Maximum grid price** under **Default Strategy**. The limit includes the price you enter. For example, 25¢/kWh permits a 25¢ import period. Zero permits free or negative prices. A limit of −2.5¢/kWh permits grid charging when you are paid at least 2.5¢/kWh. **Meet Deadline** can exceed the price limit to meet a departure.

Tap a weekday to enter its own limit or restore the vehicle default. The price and strategy use the next departure’s local weekday. With no departure they use today’s local weekday. Battery and grid-power protections use the day when the charging actually takes place. Saving a new ceiling changes eligibility at the next charging decision, even with an older plan on screen.

On the Home Assistant EV panel, expand **Modes** and find the car under **Smart Schedule**. Enter its **Maximum grid price** under **Default strategy**. Use **Weekday overrides** to set a different price for a day, or clear that day’s price to use the vehicle default. Choose **Save charging rules** for that car. If a change would both protect the home battery and let the car draw from it, PowerSync identifies the weekday to review. Home-battery protection takes priority if an older schedule already contains both rules.

## Optimizer Integration

Under **Smart Optimization > Battery & forecast inputs**, enable **PowerSync EV charger plans** to include Smart Schedule demand in battery planning. PowerSync can plan each vehicle independently, balancing solar, grid power, deadlines, reserve and shared site limits. Turning the setting off excludes Smart Schedule load and co-optimization from the home-battery plan while keeping Smart Schedule enabled for the vehicle.

| EV policy | Effect |
| --- | --- |
| Minimum battery to start | A new session waits for the home-battery threshold. Parallel solar charging can start below it if strict surplus covers the battery reservation and EV minimum. |
| Consume battery | Allows EV use down to the configured home-battery floor (0 means the battery's own backup reserve). With **Limit grid import**, **Stop at battery floor** makes the car wait at the floor; with it off, the car may use grid under its normal strategy and price limit once the floor is reached. |
| Preserve home battery | Holds battery discharge while the request is active. The optimizer can still charge the battery. |
| Limit grid import | The car never imports grid power for its own charging: it charges from spare solar and the home battery only (solar only with **Preserve home battery**). The only exception is grid after the floor, described under **Consume battery**. |

From v2.12.1888, a car with **Limit grid import** and **Stop at battery floor** has no grid fallback, and the plan reflects that. The car takes only home-battery energy above its floor, plus solar. PowerSync no longer charges the home battery from the grid to pass that energy on to the car. If the home battery can't supply the whole target, the rest is left undelivered rather than imported. With **Cost Neutral** on, a car the home battery can serve no longer causes the whole plan to fall back to self-consumption.

From v2.12.1901, **Limit grid import** holds in every case. Earlier versions switched the car to full-rate grid charging whenever the home battery stopped discharging (at its reserve, held idle by the optimizer, or charging from solar). The Smart Schedule plan now follows the same rules as live charging: hours the car will be fed from the home battery appear as **Home battery** windows, bounded by the energy above the floor, and grid hours appear only where grid is allowed. Home-battery charging is not limited by **Maximum grid price**. A car paused because the battery could not cover it retries at minimum current every five minutes while the battery is above its floor. Cheap, free or negative grid prices no longer start a car with **Limit grid import** outside its plan.

Per-day priorities, deadlines, price/demand limits, vehicle availability and charger power bounds apply to each slot. A home-battery preservation change prompts execution without waiting for the next plan. Multiple qualifying sessions can maintain the hold. PowerSync reapplies a needed hold after a manual battery force action or an intervening optimizer charge. For example, GoodWe can use `charge_pv` during the charge interval and `conserve` after it. A rejected hold stays eligible for retry. FoxESS uses **Backup** for a supported hold, subject to confirmation.

### Forecast-only EV load

Set **Planned EV load forecast sensor** under **Smart Optimization > Battery & forecast inputs** for a read-only charger or an external schedule. An authoritative usable `planned_load` replaces internal EV forecasts, including Smart Schedule and imported Tesla windows, to avoid double counting. Actual charging stays with its existing controller.

Publish explicit windows in kW or timestamped values. Timestamped values follow the sensor’s reported unit, with kW as the default.

```json
{
  "planned_load": [
    {
      "start": "2026-12-01T11:00:00+10:00",
      "end": "2026-12-01T14:00:00+10:00",
      "power_kw": 5.75
    }
  ]
}
```

```json
{
  "planned_load": {
    "2026-12-01T11:00:00+10:00": 5.75,
    "2026-12-01T14:00:00+10:00": 0
  }
}
```

Use timezone-aware timestamps. PowerSync ignores malformed timestamps, negative loads and ended windows. An unavailable or unusable external forecast allows normal internal forecasting.

### Away cars

A car that is away from home only counts as home charging demand from the time PowerSync expects it back. Until then the battery plan does not hold battery or import for it. PowerSync decides this each time it plans, in this order:

1. **Your answer.** **Not home tonight** removes the car's home charging until 10:00 the next morning, or until a time you choose. **Home at** a time plans its charging from that time. If that time passes by more than an hour without the car arriving, PowerSync stops planning for it.
2. **Navigation.** When the car is navigating home, charging is planned from its arrival time, using the charge it is expected to have left.
3. **Range.** When the car is too far away to reach home on its current range, it will need to charge on the way, so no home charging is planned.
4. **Usual return time.** With [Historical EV demand](Smart-Optimization#historical-ev-demand) on, a car's usual weekday return time is used.
5. **Otherwise** the car adds no home charging demand until it arrives.

Your answer clears when the car arrives home. Live data takes over as soon as the car is home again. Away cars never start or stop charging because of this; it only changes the battery plan.

The **Away cars** section of the Home Assistant EV panel and the mobile app's EV charging tab show each away car, how it is treated tonight and buttons for **Not home tonight** and **Back to automatic**. Automations can use the [`power_sync.set_ev_return`](Services-Reference#ev-charging-mode-actions) action.

#### Coming-home question

When it is unclear whether an away car is coming home, PowerSync works out how much the answer would change tonight's plan. If that reaches the car's **Ask if it's coming home** amount, the mobile app gets a notification about 90 minutes before the plans start to differ, for example *"Home before 6pm, after 8pm, or not tonight?"*. Tap **Before**, **After** or **Not tonight** to answer. PowerSync asks at most once per trip.

Set the amount per car with the slider under **EVs & Chargers** in the app, on the EV charging tab, or in the HA EV panel's **Away cars** section. It defaults to $1.00 and moves in $0.50 steps. **Never ask** turns the question off for that car.

## Tesla native Charge on Solar

For compatible Tesla vehicles with Powerwall and a PowerSync Fleet or Teslemetry connection, PowerSync can explicitly read and manage Tesla's native Charge on Solar settings. It is a separate controller from PowerSync Solar Surplus or Smart Schedule. Turn off PowerSync EV sessions before using it, and confirm disabled native readback before restarting PowerSync control. Reads and changes incur provider costs; Teslemetry may wake the vehicle. PowerSync Fleet requires vehicle registration and its paired virtual key. See [Native Tesla Charge on Solar services](Services-Reference#native-tesla-charge-on-solar) for eligibility, request costs, ownership holds and recovery.

### Include Tesla schedules in household planning

Under **EVs & Chargers > Vehicles**, **Plan Tesla charge schedules** defaults on per vehicle. It imports home schedules from compatible Tesla Fleet or Teslemetry integrations. The forecast can use recurring, overnight, one-time and finish-by windows in HA local time, including future windows while the car is unplugged. While the car is away, its windows count only from its expected return; see [Away cars](#away-cars). Turn off forecast inclusion when you do not expect home charging. The switch leaves Tesla’s saved schedules and Smart EV Charging settings in place.

Schedule reads use the existing integration and may incur provider charges. Online reads are limited to one per 15 minutes per vehicle per optimizer entry. Sleeping cars use already confirmed data within freshness limits. A failed read neither clears nor renews the saved data. Forecasting uses the configured rate and nominal voltage when the charger is unplugged, with 230 V and 60 kWh fallbacks where applicable. PowerSync counts overlapping Tesla and Smart Schedule windows once for the same car. Check **Home charge forecast** for estimated time, power and energy. To permit current adjustment while Tesla remains in charge of scheduling, use [native-window rate management](Tesla-Native-Window-Rate).

### Battery-powered charging near zero grid flow

Scheduled charging with grid import disabled holds its rate while measured grid flow stays within tolerance. Import above tolerance can reduce the rate. Inverter and charger limits still apply.

## Verify a stop and recover

A manual Tesla Stop targets the selected vehicle even if an old sensor says **Stopped** or **Complete**. PowerSync keeps a 15-minute automatic restart pause for that car, including across restart. Manual starts remain available within normal safety checks.

Solar Surplus shows a pending or unconfirmed stop while awaiting evidence. A battery-floor pause retains the previous commanded current until the stop is verified and limits retries to at most once per 30 seconds. Check fresh charging power and current for the exact vehicle. An accepted Stop or a zero target cannot establish the physical result.

Use the [action event reference](https://github.com/bolagnaise/PowerSync/blob/main/docs/ha-action-events.md) to notify on `power_sync_ev_stop_failed`. **PowerSync: EV stop needs attention** clears when newer stopped telemetry establishes the outcome. Some Tesla and Zaptec routes also warn when charging persists at least 90 seconds after Stop. For other chargers, check an independent meter if the car keeps charging after an accepted request.

### Retained Tesla EV headroom

An uncertain native Tesla command can reserve import headroom and block Powerwall charging after the EV session ends. Use [Inspect Tesla EV recovery status](Services-Reference#inspect-tesla-ev-recovery-status) for the exact VIN, then follow [EV headroom recovery](Services-Reference#ev-headroom-recovery). `no_retained_history` only describes command history. Check the headroom fields for a reservation.

After restart, automatic recovery can use advancing, complete stopped/zero measurements without waking or polling a vehicle. Missing or conflicting readings keep the hold. Use [native charging recovery](https://github.com/bolagnaise/PowerSync/blob/main/docs/ev-command-recovery.md#recover-native-tesla-charging-after-a-lost-response) or [BLE command recovery](Tesla-BLE-Reliability), depending on the original provider. Preserve pairing and records during recovery. For a refusal, capture the response and time before contacting support.

PowerSync can recover a supported Tesla Bluetooth bridge automatically once the matched vehicle reports stopped at zero current and zero power. If Boost finds an existing hold, it tries recovery first. Tap **Boost** again when PowerSync says recovery is finished.

## Home Assistant charging mode actions

Use **Developer Tools > Actions** or an HA automation to call the [charging mode action](Services-Reference#ev-charging-mode-actions) with `enabled: true` or `enabled: false`. The selected mode changes eligibility on the normal control cycle.

Older installations retain their Solar Surplus switch and its entity ID, including device- and area-targeted automations. You can migrate those automations to `power_sync.set_solar_surplus_charging`. Migrate direct and indirect targets before hiding the entity.

To preserve a battery margin during a Scheduled Charging window, disable Scheduled when the battery reaches your threshold, and check the threshold at window start and after HA restarts too. Re-enable for the next day's window with the same SOC check. Allow a margin for telemetry/evaluation delays. Disabling Scheduled leaves Solar Surplus and Price Level eligible; it is not a blanket charger stop.

For Solar Surplus, turning off eligibility also requests session cleanup. Verify measured charging power to confirm the stop.

## EV SoC sensors with OCPP

A single OCPP charger can reuse **EV battery SoC sensor** and **Fallback EV battery SoC sensor** from EV Charging options with **Enable generic charger** off. Both sensors must describe the same car. Native OCPP SoC takes priority; unavailable or invalid readings fall back to those sensors. The EV display, Smart Schedule and target-SoC checks share the resolved value. Smart Schedule waits for a usable SoC and requests a stop if its session loses that reading. Multiple OCPP chargers are not assigned the global sensor pair automatically. See [EV SoC setup and limitations](https://github.com/bolagnaise/PowerSync/blob/main/docs/ev-charging.md#ev-soc-sensors-with-ocpp).

## Field reference

The fields shown depend on the selected connection.

### Teslemetry vehicle token — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Teslemetry API token | Get a token from [https://teslemetry.com](https://teslemetry.com). This is only used for vehicle commands -- your Powerwall uses a separate connection. | Saved/detected value or the form’s shown fallback |

### Vehicle API token — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Teslemetry API token | Get a token from [https://teslemetry.com](https://teslemetry.com). This is only used for vehicle commands -- your Powerwall uses a separate connection. | Saved/detected value or the form’s shown fallback |

### EV charging settings — existing installation

The top of the form sets Tesla vehicle control. Each charger type has its own collapsible section, which opens when that charger is enabled or a field in it needs attention. Entity fields use Home Assistant entity pickers. The OCPP WebSocket port appears only on installs that changed it from the default.

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Enable Tesla EV charging | Let PowerSync control charging for Tesla vehicles. Not needed for OCPP, Zaptec, generic or Sigenergy chargers; set those up in their sections below. | Saved/detected value or the form’s shown fallback |
| Tesla control method | Tesla Fleet API / Teslemetry = cloud API. Tesla BLE (ESPHome) = local Bluetooth through an ESPHome bridge. Teslemetry Bluetooth = local Bluetooth through the Teslemetry Bluetooth integration in Home Assistant, detected automatically. Both = either local Bluetooth option with Fleet API fallback; choose it when the car also has a Teslemetry or Tesla Fleet integration. | Saved/detected value or the form’s shown fallback |

#### Tesla BLE (ESPHome) bridge

Only used with the Tesla BLE (ESPHome) or Both control method. Teslemetry Bluetooth needs nothing here.

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Tesla BLE entity prefix | Only used for ESPHome bridges (Tesla BLE (ESPHome) or Both). Must match your ESPHome device name(s). For multiple vehicles: my_tesla, wifes_tesla. Default: tesla_ble. Not needed for Teslemetry Bluetooth. | Saved/detected value or the form’s shown fallback |
| Tesla VIN to BLE bridge mapping | Only needed when Both mode controls more than one car. Enter VIN=prefix pairs separated by commas, for example 5YJTEST0000000001=tesla_bridge_a,5YJTEST0000000002=tesla_bridge_b. Cars without a mapping use Fleet API commands only. | Saved/detected value or the form’s shown fallback |

#### OCPP charger

Chargers added through the HACS OCPP integration.

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Enable OCPP charger integration | Use chargers exposed by the HACS OCPP integration for status, sessions, and smart charging control. | Saved/detected value or the form’s shown fallback |
| OCPP WebSocket port (old setting) | Kept only because this install changed it. PowerSync now talks to chargers through the HACS OCPP integration, so this port is not used. | 1–65535; step 1 |

#### Zaptec charger

Use the Zaptec Home Assistant integration, or connect to Zaptec Cloud directly.

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Zaptec charger entity (HA) | Charger entity from the Zaptec HA integration (e.g. switch.zaptec_charger). Leave blank if using standalone mode. | Saved/detected value or the form’s shown fallback |
| Zaptec installation ID | Installation device ID for current limiting. Leave blank to auto-detect. | Saved/detected value or the form’s shown fallback |
| Enable Zaptec Cloud API | Connect directly to Zaptec Cloud API without the HA integration. | Saved/detected value or the form’s shown fallback |

#### Generic charger

Any charger Home Assistant can switch on and off, with optional current control and sensors.

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Enable generic charger | Control any charger with a switch entity in Home Assistant. | Saved/detected value or the form’s shown fallback |
| Charger switch entity | The switch or `input_boolean` helper that starts/stops charging (`input_boolean` from v2.12.1891). Required. | Saved/detected value or the form’s shown fallback |
| Charger amps entity | Entity for charge current control in amps. Leave blank if not supported. | Saved/detected value or the form’s shown fallback |
| Prioritise switch-only charging in Price Level | When grid charging is allowed and phase-aware EV load management is off, let the inverter manage battery charging while the switch-only EV charger runs. Dynamic EV still checks grid import headroom and the EV charging plan. | Saved/detected value or the form’s shown fallback |
| Connector status sensor | Entity reporting connector status. Leave blank to skip plug detection. | Saved/detected value or the form’s shown fallback |
| EV charging power sensor | Entity reporting measured EV charging power in W or kW. Used for dashboard power and charging-state detection; leave blank if unavailable. | Saved/detected value or the form’s shown fallback |
| EV battery SoC sensor | EV battery percentage sensor for generic charging or a single OCPP charger. Generic charger control can stay disabled for OCPP. Leave blank if unavailable. | Saved/detected value or the form’s shown fallback |
| Fallback EV battery SoC sensor | Optional alternative percentage sensor for the same car. Used when the primary SoC sensor is unavailable or invalid; not a second vehicle. | Saved/detected value or the form’s shown fallback |
| Generic charger start confirmation timeout | Seconds to wait for fresh charging status or measured power after starting. Default 150 seconds; choose 30–300 seconds for your charger. An accepted command alone does not confirm charging. | 30–300 s; step 1 |
| Usable EV battery capacity | Optional usable capacity for the anonymous EV connected to this shared charger. Leave blank to use the estimated 60 kWh fallback. | 1.0–250.0 kWh; step 0.1 |

#### Sigenergy EV charger

Sigenergy EVAC or EVDC charger controlled over Modbus.

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Enable Sigenergy EV charger | Use Sigenergy Modbus for EVAC/EVDC charger status and start/stop control. | Saved/detected value or the form’s shown fallback |
| Sigenergy charger type | EVAC supports repeated starts. EVDC keeps conservative one-shot start protection; dynamic rate control is enabled when a charge power limit number entity is configured or detected. | Saved/detected value or the form’s shown fallback |
| Sigenergy charger Modbus host | IP address of the Sigenergy Modbus endpoint. Defaults to the inverter Modbus host when blank. | Saved/detected value or the form’s shown fallback |
| Sigenergy charger Modbus port | Modbus TCP port. Default: 502. | 1–65535; step 1 |
| Sigenergy charger slave ID | Modbus slave ID for the charger or inverter exposing the EV charger registers. | 1–247; step 1 |
| EVDC charge power limit entity | Optional HA number entity for EVDC max charging power in kW. Leave blank to auto-detect number.sigen_inverter_dc_charger_max_charging_power_limit. | Saved/detected value or the form’s shown fallback |
| EVDC discharge power limit entity | Optional HA number entity for EVDC max discharging power in kW. Stored for V2X capability visibility; PowerSync does not schedule EVDC discharge. | Saved/detected value or the form’s shown fallback |

### Zaptec Cloud credentials — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Zaptec email | Your Zaptec account email (same as Zaptec Portal login). | Saved/detected value or the form’s shown fallback |
| Zaptec password | Your Zaptec account password. | Saved/detected value or the form’s shown fallback |
