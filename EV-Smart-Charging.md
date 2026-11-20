# EV Smart Charging

[Configuration index](Configuration) · [Battery connections](Battery-System-Setup)

PowerSync coordinates EV charging alongside battery optimization. The EV charging plan is included in the battery optimizer's schedule so both systems plan around each other — the EV won't compete with the battery for grid import at the worst time.

## How It Works

PowerSync shares your available grid capacity between the battery and the EV. When the battery is charging hard overnight, the EV gets what's left over. As the battery tapers off, more power flows to the EV automatically.

During the day, excess solar that can't go into the battery or power the house gets directed to the EV first before being exported.

Both the battery and EV plans update every 5 minutes.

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

## Charging Modes

The table below describes strategies within **Smart Schedule**. The mobile EV screen also has separate **Solar Surplus**, **Scheduled Charging** and **Price-Level Charging** entries; they are not all one HA configuration dropdown.

| Mode | Description |
|------|-------------|
| **Solar Only** | Charge from excess solar, plus active free-grid periods |
| **Prefer Solar** | Prefer solar, use grid during cheap periods if needed |
| **Cheapest** | Charge during cheapest periods (grid or solar) |
| **Meet Deadline** | Charge to meet departure time, using cheapest available windows |

Clearing all departure times also clears any older saved departure time, immediately and after a restart. With no departure time set, Meet Deadline uses cost-based planning without a departure deadline.

An active free-grid period (0 c/kWh, allowing only tiny tariff rounding noise)
is used by every enabled Smart Schedule mode, including Solar Only. Target SOC,
vehicle location, plug state, demand-window policy, charger capability, and
explicit grid-import constraints still apply. Meet Deadline also uses a partial
free period immediately when it cannot supply the entire departure target; any
remaining energy stays in the later deadline plan.

During a free-grid Smart Schedule session, the home battery keeps priority and
the EV uses only remaining site-import headroom. PowerSync follows measured
battery charging rather than assuming the battery can always hold its configured
maximum. It learns a lower live acceptance rate from consistent samples with
proven grid headroom at any SOC, keeps a safety margin, and relearns each charging
session rather than carrying a stale curve forward. As battery acceptance tapers,
EV current can rise; if battery demand or other site load returns, that demand is
reserved immediately and EV current falls. Tesla BLE and Teslemetry Bluetooth
sessions normally refresh this allocation every 10 seconds; cloud-only sessions
normally refresh every 30 seconds. The active charger current limit remains a
hard ceiling.

When more than one automatic charging mode is enabled for the same vehicle,
PowerSync keeps a single physical owner for that charging session. A mode is
shown as active only after its start command has successfully acquired that
ownership; another mode's blocked start or stop decision does not replace the
active owner or send a duplicate charger command.

Native Tesla recovery holds are checked automatically after restart, including
when no charging session is active. Background checks use existing complete,
advancing stopped/zero-current/zero-power telemetry and never add cloud polling
or wake the car. Slow, stale or incomplete telemetry keeps recovery pending;
an eligible active plan can still use its existing bounded provider refresh.
Solar Surplus now reaches that recovery path even when an uncertain Start left
a nonzero possible current and vehicle telemetry is unavailable. That possible
load stays reserved for electrical safety and does not count as available solar.

A new PowerSync-owned plan can also reuse the same verified native connection
when a completed session's old ownership lease was blocking it. The handoff
preserves history and does not issue a charging command; normal fresh-data,
ownership and electrical checks still govern the new plan. Actual connection
changes and unfinished cleanup remain protected.

Scheduled Charging reconciles each eligible Tesla separately, including cars
already charging under Solar Surplus. It can take over Solar Surplus through
the existing ownership policy, but preserves Manual, external and Smart
Schedule ownership. A rejected start remains eligible for a later retry, and
partial success is reported per vehicle. If a Tesla under Scheduled Charging
reports `Stopped` and fresh measurements show zero draw, PowerSync retires the
old session. The next eligible evaluation can request a fresh start after
checking the schedule, price and home battery. When the window ends or Scheduled
Charging is disabled, cleanup targets its own sessions even if Price-Level
charging continues on another car. An active mode describes accepted control,
not independent proof that the vehicle is drawing power.

Externally started charging follows the vehicle's **Externally Started Charging** policy. **PowerSync controls charging - recommended** is the default: enabled automatic modes can enforce their limits and change current. **Allow hands-off external charging** leaves an external session alone until unplugged; an explicit Manual or Boost command can take control sooner. Saved hands-off policies on older anonymous Generic/OCPP profiles remain associated with the exact configured charger; ambiguous profiles or conflicting charger mappings are not borrowed. A car's automatic start-on-plug and a start from the car app can look identical, so choose the policy for the behavior you want.

Price-Level applies the configured price and home-battery minimum to Generic, OCPP and standalone Zaptec plug-in starts as well as sessions started by PowerSync. Untracked charging must have current charging-status or delivered-power telemetry from that exact configured charger. An on switch alone, stale readings, another charger's readings, and OCPP offered power do not establish charging. Other PowerSync owners, away/unplugged vehicles, and the hands-off policy remain protected. A pending PowerSync start is cancelled when its Price-Level decision becomes ineligible or the mode is disabled.

For standalone Zaptec, authentication does not bypass the price limit when **PowerSync controls charging** is selected. Pending start/stop commands keep their battery protection until fresh, valid charger readings confirm the outcome. Missing or invalid power readings cannot confirm a stop. A completed session releases its own battery protection without repeatedly restarting the car at cheap prices. This handling also applies when Zaptec uses a Tesla vehicle for its decision, including temporary loss of vehicle discovery. Ambiguous vehicle discovery blocks new starts; a price rejection shared by every candidate can still request one guarded stop when every candidate's policy permits it.

Zaptec can reuse an unchanged current allocation only after a fresh installation readback confirms the allocation. A genuinely different allocation still respects the installation update interval. Failed start and stop commands use a bounded retry cooldown while retaining unresolved command responsibilities.

For Generic chargers, Price-Level releases its home-battery preservation request when fresh charger status or measured power confirms charging has stopped, including after a manual stop or the car finishing. The logical charging mode can remain armed without holding the battery. Pending starts/stops and missing or stale telemetry retain the existing request; another active battery-preservation request still applies. The optimizer then resumes its current battery action, which may itself require a hold or charge rather than Auto.

Recent PowerSync commands and fresh restart recovery state take priority over delayed telemetry. A stop acknowledgement is not proof that charging physically stopped; check fresh charger power/status when confirming the result.

For Tesla vehicles connected through Home Assistant's Tessie integration, charging recovery can request a fresh reading from the same vehicle when cached data cannot confirm its state. This read does not wake the car or clear unresolved command history. Charging still requires fresh vehicle confirmation and the existing ownership checks.

### Retained Tesla EV headroom

An uncertain charging command can retain EV headroom and block Powerwall grid
charging after the EV session ends. From v2.12.1680, an ended ownership lease no
longer blocks read-only recovery when the native Fleet API or Teslemetry source
still matches and no command or hazard remains unresolved. Fresh stopped-vehicle
and local-meter proof is still required; stale or disconnected status alone does
not clear the reservation.

Use **Developer Tools → Actions → PowerSync: Inspect Tesla EV recovery status**
for the affected VIN. The `headroom_recovery` response shows the reservation,
command and settlement route checks, sidecar hold and native-source verdict.
`no_retained_history` concerns command history and does not establish that no
headroom reservation remains. Inspection does not refresh data or issue controls.

If natural fresh reports have not settled the reservation, **PowerSync: Recover
EV charging headroom** can request up to two independent vehicle reads and local
meter updates with **Allow provider refresh** enabled. Teslemetry reads may use
credits. It does not wake the vehicle or send charging commands; unavailable or
conflicting proof leaves the reservation held. `reservation_cleared: true` means
durable release, after which normal battery admission checks still apply. For a
refusal, preserve the record and send the response and time; no store edit or
test Start is needed. Update through HACS and restart Home Assistant first.

When a Tesla Price-Level session is waiting for transport recovery, its status
shows a pending start and the recovery reason rather than confirmed charging.
The managed session retains ownership while it waits, and a high-price decision
can still request Stop. This status does not clear an uncertain command or
unblock Start/current adjustments; leave recovery storage unchanged.

An explicit Tesla Stop sends the vehicle-specific stop request even when the charging sensor still says Stopped or Complete. A rejected request reports failure; an accepted request still needs fresh vehicle power/status to confirm the physical stop.

From v2.12.1653, finite Tesla controls distinguish retained native command outcomes
from a changed producer or unavailable entity. The read-only
[`power_sync.get_ev_recovery_status` action](Services-Reference#inspect-tesla-ev-recovery-status)
shows the exact VIN's original attempts without refreshing the car or clearing a
hold. New native current/limit values are saved before dispatch; old unknown
values and deadlines remain unchanged. This diagnostic/recording repair does not
recover older unknown native commands or change location/plug eligibility.

From v2.12.1654, PowerSync adds bounded operational recovery for native Fleet, Teslemetry
and Tessie commands and a general BLE companion recovery action. Native recovery
checks two advancing stopped/zero source reports and stable settings; BLE also
restarts the original producer into a persistent read-only session. Original
unknown outcomes stay in history while completed recovery releases their
operational holds. Stop can interrupt recovery, and later commands still require
current ownership and electrical admission. See [recovery services](Services-Reference#ble-charging-command-recovery)
and [native recovery details](https://github.com/bolagnaise/PowerSync/blob/main/docs/tesla-native-recovery.md).


Tesla Solar Only charging uses the configured electrical phases when live charger phase telemetry is missing. Set **Single phase** or **Three phase** under **Configure > EV load management** for your installation. Explicit session phases and usable live charger phase data take precedence. At 240 V on three phases, 8.1 kW corresponds to about 11 A per phase rather than 16 A.

For Sigenergy EVAC Price-Level charging, a fresh confirmed unplugged reading releases that session's home-battery preserve request, so an old session cannot keep blocking optimizer export. Pending commands, missing or conflicting readings, and another charging mode's valid preserve request keep the battery hold in place.

For manual **Solar Only** and **Limited Grid + Solar**, the dashboard banner says
the charging request was accepted. Charging may still be waiting for sufficient
solar or transport recovery. Check live vehicle status and measured charging
power to confirm charging; request acceptance does not clear retained command
holds.

## Supported EV Chargers

> EV charger support is **experimental** and depends on the HA integration for your charger exposing the right entities and services.

| Charger Type | Control Method | Notes |
|--------------|----------------|-------|
| **Tesla vehicle charging** | Tesla Fleet API, Teslemetry, Tesla BLE, or combined cloud + local fallback | Vehicle SOC/location/plug state is read from the selected Tesla EV provider |
| **OCPP Chargers** | Built-in OCPP central system or HACS OCPP entities | Works with chargers that expose OCPP status/start/stop/current control |
| **Zaptec** | Zaptec HA integration entity or direct Zaptec Cloud API | Standalone Zaptec Cloud mode does not require the Zaptec HA integration |
| **Generic** | Switch + Number entity, with optional status and SOC sensors | Use for any charger that exposes simple on/off and current-control entities |
| **Sigenergy EVAC / EVDC** | Sigenergy Modbus charger support | Uses the Sigenergy charger type, host, port, and slave ID configured in PowerSync |

> If your charger's HA integration uses different service names or entity patterns, configure it as a Generic charger or report the entity pattern on Discord.

### OCPP Chargers

OCPP chargers connect via the Home Assistant OCPP integration. PowerSync can start/stop charging sessions and adjust the charge rate through it. The legacy OCPP WebSocket port setting is retained for existing installs, but current control expects charger entities from the HA OCPP integration. The mobile app includes an OCPP charger management screen — view connected chargers, start/stop, and monitor status.

OCPP automation triggers use status and energy entities registered to the Home Assistant OCPP integration. Tesla BLE connection sensors, inverter or tariff status sensors, and unrelated energy sensors do not supply OCPP automation state. Updating this behavior does not clear an existing Tesla BLE recovery hold.

### Tesla Vehicle Charging

Turning off native Tesla schedule rate management for the last vehicle releases
its shared-site charging guard on the next controller update, even when no
vehicle is connected. Active or unconfirmed EV reservations still block
Powerwall tariff charging until their cleanup is confirmed; turning a setting
off does not discard those reservations.

Tesla EV charging is separate from the Tesla Powerwall energy-site provider. Configure the EV provider under **Configure > EV charging**:

| Provider | Use When |
|----------|----------|
| Fleet API / Teslemetry | You want cloud vehicle commands and telemetry |
| Tesla BLE (ESPHome) | You have local Bluetooth entities exposed by ESPHome |
| Teslemetry Bluetooth | You use Teslemetry's native HA Bluetooth entities |
| Both | You want local BLE/BT first with cloud fallback |

For BLE-style providers, the entity prefix must match the ESPHome or Teslemetry Bluetooth entity names. For multiple vehicles, enter comma-separated prefixes.

For a Tesla BLE bridge that exposes a matching `Charge power received` or `Charger power received` timestamp, PowerSync uses that timestamp value to keep confirmed steady charging readings fresh. Enable the bridge's optional raw charging freshness package and rebuild its firmware; each vehicle needs its own matching receipt entity. The 90-second expiry remains in place when raw power samples stop. An HA reconnect, a fresh SOC reading, or a timer that republishes cached power cannot renew the measurement. Without a matching receipt entity, the existing HA timestamp behavior remains unchanged.

See [Tesla BLE power freshness](https://github.com/bolagnaise/PowerSync/blob/main/docs/tesla-ble-power-freshness.md) for setup and verification.

In combined setups, manual plug/location checks select usable entities for the same vehicle across Tesla Fleet and Teslemetry, including Home Assistant's numbered entity names such as `_2`. A second vehicle's BLE plug cache cannot authorize a start.

A BLE bridge being online or discovering the car does not mean the vehicle has woken successfully. PowerSync requires fresh vehicle wake evidence before sending BLE start, current-limit or charge-limit commands. If wake-up fails, **Both** mode can use its configured fallback provider. Repeated wake attempts to that failed bridge are briefly delayed; another vehicle's bridge remains independent.

When fresh vehicle telemetry reports `Complete`, PowerSync refuses a BLE Start before sending it. This prevents an unnecessary recovery hold when the bridge declines to restart a car already at its charge limit. Updating does not clear an existing retained-command hold; that still requires the supported recovery action.

From v2.12.1652, the BLE transport allows up to 35 seconds from command handover for confirmation and can request at most three reads using the exact same-device Force Data Update button. Ownership changes, Stop pre-emption and expired requests end the wait; the positive command is never repeated. The optional PowerSync freshness packages pair each raw measurement with its receipt timestamp, so a new receipt cannot refresh an older displayed value. The Pedro Stop-recovery package includes freshness automatically; yoziru uses its separate native-power package. See [Tesla BLE reliability](Tesla-BLE-Reliability) for version pins, firmware build requirements and recovery limits.

After a BLE command is sent, PowerSync checks fresh vehicle readback. An uncertain response is not an immediate reason to repeat the write through another provider. An uncertain start uses the vehicle-specific physical charging check; if charging cannot be confirmed, PowerSync requests a stop for that same vehicle. Charging-state aliases are supported, and actual current or power is required for start confirmation. Weak BLE coverage can still require moving or repairing the bridge; a software update cannot repair the radio connection itself.

During Start confirmation, newer native readings from the same vehicle and provider replace earlier readings, including when charging starts or stops while confirmation is pending. In Fleet API or Both mode, an old Home Assistant cache can trigger a bounded, read-only Fleet request for that exact vehicle. A successful command response alone still does not confirm charging; the vehicle must report fresh charging state with actual current or power.

During Tessie Start recovery, PowerSync can use the Wake button for the car
already bound to the charging plan. PowerSync checks for a new Tessie report
from that car before sending Start. A car can come online before Tessie
receives its next charging-state report.

During Solar Surplus charging, PowerSync tracks the Tesla charge current it
sent after applying Home Assistant's limit. When that limit rises, PowerSync
can request a higher rate if there is still enough surplus.

When Tesla BLE reports Stopped or Complete, PowerSync rejects an unchanged positive power value that predates that state. A delayed positive value is also rejected once the non-charging state has continued reporting for more than 90 seconds. Updates to entity attributes do not restart this window or make unchanged watts a new measurement. This prevents phantom EV power from reducing Home Load after charging finishes; it does not establish a measured zero or prove that PowerSync stopped the vehicle.

The calculated site EV total is not a separate charger reading. PowerSync uses actual Tesla Wall Connector records or Home Assistant charger meters to add Wall Connector telemetry. This keeps an old EV total from restoring charging after completion or appearing as an extra Wall Connector after unplugging, and prevents it from repeatedly reducing Home Load.

From v2.12.1602, a native Tesla connectivity sensor reporting asleep prevents retained charging readings from showing the vehicle as charging. An unknown or unavailable connectivity sensor makes its retained power and plug readings unknown, including immediately after a Home Assistant reload. Disabled connectivity entities are ignored. Fresh readings from a matching BLE bridge or Wall Connector can still establish current charging and power.

Sleeping or offline Fleet vehicles no longer keep an includes-EV Home Load unavailable merely because their retained charging state says Charging. An awake charging vehicle whose power is unavailable still leaves Home Load unknown. The loadpoint status API includes `telemetry_state` (`live`, `asleep`, `offline` or `stale`) and `observed_at` (an ISO timestamp or `null`); fresh accepted Wall Connector measurements update both. The 15-minute display freshness window does not extend the 90-second power window used for control and Home Load accounting.

If Home Assistant has a local Tesla Wall Connector entry, PowerSync can match
its serial number to the connector reported for the vehicle by Tesla Fleet or
Teslemetry. A fresh unplugged report from that connector blocks a Solar Surplus
start while the vehicle still shows an older plugged-in state. If PowerSync
observed the plug session, it can also use the connector's recent unplug when
Tesla clears the charger’s vehicle identity first. A newer vehicle cable-on
transition lets PowerSync consider the next charging session.

If Tesla Fleet and Teslemetry both provide location trackers for the same car,
PowerSync uses the latest report for that car. When equally recent trackers
disagree, an away report keeps charging automation from taking control.

**Charge now** uses the newest Tesla Fleet or Teslemetry location report for
the selected car. An equally recent away report blocks the request.

An open contactor with fresh current and power readings from the matched Wall
Connector can confirm a stopped car while the charger measures a small standby
draw. While a car is charging, the EV screen can show its measured current from
that connector.


With Solar Surplus enabled, PowerSync uses Tesla charging state and measured charging power to distinguish an active charge from a stopped session. When reliable telemetry reports stopped at 0 W, stale commanded current is removed from the surplus calculation and PowerSync can restart charging after the configured sustained-surplus delay. From v2.12.1754, a dip below the charging minimum resets the start countdown. Charging waits for a fresh sustained-surplus period when solar returns. If either signal is unavailable, the previous commanded-load fallback remains in place rather than assuming the vehicle has stopped.

Starting in PowerSync 2.12.1754, a drop below the minimum charging surplus clears the Start delay countdown. The full delay begins again when enough surplus returns.

A manual Stop pauses automatic restarts for the selected Tesla for 15 minutes. PowerSync saves that pause before sending Stop so it can recover the pause after a Home Assistant restart. You can still start charging manually during the pause.

From v2.12.1765, turning off Solar Surplus for a waiting Tesla releases the session without sending a Stop command when fresh Tesla Fleet readings confirm zero charging current and power and PowerSync has never started that session.

From v2.12.1768, a waiting Solar Surplus session can stop a Tesla that starts charging on plug-in while the home battery is below its configured minimum. PowerSync needs current charging state and measured power for the same vehicle. The hands-off external charging policy continues to leave these sessions alone.

After Solar Surplus requests a stop, the loadpoint shows a pending, unsuccessful
or unconfirmed stop instead of an expired stop-delay countdown. The requested
target is zero while the previous commanded current and measured current remain
separate. An unsuccessful result does not establish whether a backend sent the
command. Stop warnings clear after a successful result, renewed surplus, or a
newer same-vehicle stopped observation with fresh zero power; that independent
observation does not establish that PowerSync caused the stop. BLE stops still
require the existing wake and fresh vehicle-readback checks.

From v2.12.1415, these stop warnings also cover Solar Surplus pauses caused by
the home-battery floor, including Parallel Charging. If a stop fails or remains
unconfirmed, PowerSync retains the previous commanded current and retries no
more often than every 30 seconds while the pause remains in effect. It keeps
checking fresh vehicle readings during the pause, including while the battery
is between the pause and resume thresholds. A pending stop is no longer shown
as a completed zero-current command.

For a Tesla Smart Schedule start, an accepted Home Assistant service call is not treated as proof that the vehicle began charging. PowerSync waits up to 90 seconds for fresh, vehicle-specific charging state plus measured current or power before it creates the managed session. A vehicle already proven to be charging, such as after a Home Assistant reload, is recovered into the managed session without another start request. If a new start is not physically confirmed, PowerSync sends a vehicle-scoped compensating stop request, records whether Home Assistant accepted that request, rebuilds the plan from current SOC, and retries with a bounded backoff; the failed attempt does not leave a timer or ownership lease behind.

The configured maximum current is a ceiling, not an instruction to overwrite a lower limit reported by the currently attached charger or vehicle. For example, if Smart Schedule is configured for 32 A but the active Tesla charging path reports 15 A, planning and commands remain capped at 15 A and the mismatch is logged. Raise that limit in the charger or Tesla controls only after confirming the circuit and EVSE support the higher current.

### Zaptec

PowerSync supports either a Zaptec charger entity from the Zaptec HA integration or direct Zaptec Cloud API mode. Standalone Zaptec Cloud mode can use the Zaptec installation ID for current limiting and does not require the HA integration to expose the charger switch.

For standalone Zaptec chargers, the site import limit can reduce EV current while the home battery or other loads use the available power. Installation-current updates have a 15-minute minimum interval. If an update fails or is rate-limited, PowerSync retains the last acknowledged current and retries on later control cycles. Recovery also depends on available site headroom and the charger and vehicle accepting the current.

After PowerSync stops a standalone Zaptec session, a fresh charger poll confirming a stopped state with low measured power clears the pending stop guard. Price-Level charging can then start again when its normal conditions allow it. A poll begun before the stop, missing or invalid power, or an uncertain charger state cannot confirm the stop. Genuine externally controlled sessions remain protected, and Zaptec authorisation still applies.

### Generic Charger

Use Generic Charger for any charger that exposes simple Home Assistant entities. The switch entity is required and must be a full entity ID such as `switch.charger_charge`.

| Entity | Required | Purpose |
|--------|----------|---------|
| Charger switch entity | Yes | Starts and stops charging |
| Charger amps entity | Optional | Sets charging current |
| Connector status sensor | Optional | Confirms the vehicle is plugged in or preparing |
| EV battery SOC sensor | Optional | Provides the primary vehicle SOC |
| Fallback EV battery SOC sensor | Optional | Used only when the primary SOC sensor is missing, unknown, unavailable, or non-numeric |

The fallback SOC sensor is useful when one integration exposes charger state and another exposes the car battery level. PowerSync only uses it as a fallback, so a healthy primary SOC sensor remains authoritative.

Generic managed starts, including Price-Level charging, wait up to **150 seconds by default** for fresh charging-status or positive measured-power feedback after the start command. Set **Generic charger start confirmation timeout** under **Configure > EV Charging** to a value from **30 to 300 seconds** for your charger's polling interval. This applies to existing installations too; an invalid saved value falls back to 150 seconds.

An accepted command or an on switch alone does not create a managed session, start notification, or home-battery preserve request. If confirmation never arrives, PowerSync attempts a compensating stop and leaves the start unmanaged; cancellation also attempts that stop unless another owner has taken over. Explicitly disconnected vehicles remain blocked before starting.

Late feedback after a timeout does not retroactively turn the failed start into a managed session. Subsequent Price-Level evaluation reconciles current Generic/OCPP charging through the normal policy and ownership checks: PowerSync control can stop an ineligible untracked charge, while hands-off external charging remains protected. Configure a working stop control as well as status/power telemetry; a measurement sensor alone cannot stop a granny charger.

### Forecast-only EV load

If PowerSync cannot or should not control your charger, use **Configure > Smart Optimization > Planned EV load forecast sensor** instead of setting up a controllable EV charger. This is intended for dumb EVSEs, read-only charger integrations, Node-RED flows, templates, MQTT sensors, or any other Home Assistant sensor that can publish expected EV demand.

The sensor must expose a `planned_load` attribute. PowerSync adds that planned load to the optimizer's household load forecast, but it does not start, stop, throttle, or otherwise own the charger. Controllable Smart EV Charging and forecast-only EV load can be used together; their load overlays are added before the battery optimizer runs.

Window format:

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

Timestamped value format:

```json
{
  "planned_load": {
    "2026-06-13T11:00:00+10:00": 5.75,
    "2026-06-13T14:00:00+10:00": 0
  }
}
```

Values are kW by default, or watts when the sensor unit is `W`.

### Sigenergy EVAC / EVDC

Sigenergy chargers can be configured as either EVAC or EVDC. PowerSync connects over Modbus using the configured host, port, slave ID, and charger type, then exposes the charger to the same EV planning and dashboard paths as other chargers.

### EV Sensors (v2.6.5+)

When EV charging is configured, PowerSync creates dedicated EV sensors:

| Sensor | Entity ID | Description |
|--------|-----------|-------------|
| EV Power | `sensor.power_sync_ev_power` | Current charging power (kW) |
| EV Battery Level | `sensor.power_sync_ev_battery_level` | EV battery state of charge (%) |

These sensors are used by the dashboard power flow card and are available for automations.

## Configuration

In HA, open **Settings > Devices & Services > PowerSync > Configure > EV charging**. Configure the actual Tesla, OCPP, Generic, Zaptec or Sigenergy charger connection shown for the supported path. Select status/power and optional SoC/current entities from the correct charger/vehicle. A sensor alone does not provide stop/current control. The field reference below covers the connection choices and conditional inputs.

Configure phase-current telemetry separately under **Configure > EV load management**. Use the installation's actual mains/EVSE limits rather than assuming a universal single/three-phase power value. The optimizer's total-site kW cap, session limit and phase-current limits are separate ceilings.

In PowerSync Mobile, **Settings > EV Charging** opens **Smart Schedule**, **Solar Surplus**, **Scheduled Charging**, **Price-Level Charging**, **Home Power Setup** and **Your EVs & Chargers**. Choose the relevant mode or setup entry. The four charging modes also have Home Assistant enable/disable actions (see below). Other mobile automation actions are separate from HA Developer Tools services; see [Mobile App](Mobile-App) and [Controls and automations](Controls-and-Automations).

In **Your EVs & Chargers**, turn on **Solar Charging** for each vehicle you want
to include in automatic Solar Surplus. From v2.12.1757, turning it off requests a
stop for that vehicle's active Solar Surplus session on the next control update.
Check the vehicle or charger power reading to confirm charging has stopped.

### Charging Parameters

| Setting | Description |
|---------|-------------|
| **Departure Time** | When you need the car ready |
| **Target SOC** | Desired battery percentage |
| **Charging Mode** | Solar Only, Prefer Solar, Cheapest, or Meet Deadline |
| **Home Battery Minimum** | Don't discharge home battery below this for EV charging |
| **Max Grid Price** | Maximum price (c/kWh) willing to pay for grid charging |

The per-day overrides for these settings are part of the same policy. The
optimizer uses the effective setting for each forecast slot, rather than only
the global default.

## Optimizer Integration

Use **Configure > Smart Optimization > Battery & forecast inputs > PowerSync EV charger plans** to choose whether Smart Schedule demand influences the home-battery plan. From v2.12.1570, turning it off excludes both the Smart Schedule load overlay and its co-optimized demand, including cached plans. It leaves the EV's own schedule running. Other configured forecasts and the battery optimizer's own reasons for grid charging still apply.

When EV integration is enabled, the optimizer automatically:
1. Reads each vehicle's own Smart Schedule windows, charger limit, target energy, and departure deadline
2. Co-optimizes EV power with household load, solar, the home battery, and the site import limit
3. Keeps each vehicle's power and deadline separate when more than one EV is configured
4. Attributes planned EV energy to grid, solar, or home-battery supply and shows that EV demand in the battery SoC and grid-flow forecast
5. Adjusts the battery schedule — for example, charging the battery earlier instead of promising the same import headroom to both the battery and EV

The battery model follows the effective Smart Schedule safety settings in each
slot:

- **Minimum battery to start** blocks a new EV session below the configured
  home-battery SoC. An already-running session may continue. A solar session
  can start below the threshold only when parallel charging is enabled and the
  forecast has enough strict surplus for both the configured battery-charge
  reserve and the EV minimum power.
- **Consume battery** allows the EV plan to use home-battery energy only down
  to its configured floor. With **Stop at battery floor** enabled, the EV stops
  at that floor. With it disabled, the EV may continue from an allowed grid or
  solar source without taking more battery energy.
- **Preserve home battery** prevents the optimizer from allocating home-battery
  discharge while that EV is charging.
- **Limit grid import** prefers permitted solar and home-battery energy while
  usable battery energy remains, then follows the runtime controller's grid
  fallback once the battery can no longer discharge.
- The current per-day priority, maximum grid price, demand-window policy,
  vehicle availability, and charger minimum/maximum power remain hard planning
  gates. An old window is not reused after one of those policies blocks it.

The battery and EV plans update together every 5 minutes.

Changes to an active **Preserve home battery** request also trigger battery
control immediately, without waiting for the next five-minute plan update.
This applies to Price-Level, Scheduled charging and Smart Schedule. Repeated
evaluations and handoffs between modes keep an existing hold in place without
reissuing it. Monitoring mode and manual battery controls still take precedence;
failed battery commands remain eligible for the normal execution retries.

Forecast-only EV load uses the same load forecast overlay step, but it does not require EV integration to be enabled and does not create charger commands.

## Field reference

The tables use the current form labels and help text. They list the conditional field union: a field can be hidden for a different battery, provider, route or available integration. The instructions above explain those conditions. Existing saved/discovered values take precedence over fresh fallbacks. Rate units follow the provider; check the displayed currency/energy unit.

### Teslemetry vehicle token — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Teslemetry API token | Get a token from [https://teslemetry.com](https://teslemetry.com). This is only used for vehicle commands -- your Powerwall uses a separate connection. | Saved/detected value or the form’s shown fallback |

### Vehicle API token — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Teslemetry API token | Get a token from [https://teslemetry.com](https://teslemetry.com). This is only used for vehicle commands -- your Powerwall uses a separate connection. | Saved/detected value or the form’s shown fallback |

### EV charging settings — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Enable Tesla EV charging | Enable smart charging for Tesla vehicles. Not required for OCPP or Zaptec chargers. | Saved/detected value or the form’s shown fallback |
| Tesla control method | Fleet API/Teslemetry = cloud API. Tesla BLE = local Bluetooth via ESPHome. Both = BLE with Fleet API fallback. | Saved/detected value or the form’s shown fallback |
| Tesla BLE entity prefix | Must match your ESPHome device name(s). For multiple vehicles: my_tesla, wifes_tesla. Default: tesla_ble. | Saved/detected value or the form’s shown fallback |
| Tesla VIN to BLE bridge mapping | Required for multiple Fleet vehicles in Both mode. Enter VIN=prefix pairs separated by commas, for example 5YJTEST0000000001=tesla_bridge_a,5YJTEST0000000002=tesla_bridge_b. Unmapped vehicles use Fleet commands only. | Saved/detected value or the form’s shown fallback |
| Enable OCPP charger integration | Use chargers exposed by the HACS OCPP integration for status, sessions, and smart charging control. | Saved/detected value or the form’s shown fallback |
| Legacy OCPP WebSocket port | Legacy setting kept for existing installs. PowerSync uses the HACS OCPP integration for charger communication. | 1–65535; step 1 |
| Zaptec charger entity (HA) | Entity ID from the Zaptec HA integration (e.g. switch.zaptec_charger). Leave blank if using standalone mode. | Saved/detected value or the form’s shown fallback |
| Zaptec installation ID | Installation device ID for current limiting. Leave blank to auto-detect. | Saved/detected value or the form’s shown fallback |
| Enable Zaptec Cloud API | Connect directly to Zaptec Cloud API without the HA integration. | Saved/detected value or the form’s shown fallback |
| Generic charger start confirmation timeout | Seconds to wait for fresh charging status or measured power after starting. Default 150 seconds; choose 30–300 seconds for your charger. An accepted command alone does not confirm charging. | 30–300 s; step 1 |
| Enable generic charger | Control any charger with a switch entity in Home Assistant. | Saved/detected value or the form’s shown fallback |
| Charger switch entity | Entity ID of the switch that starts/stops charging. Required. | Saved/detected value or the form’s shown fallback |
| Charger amps entity | Entity ID for charge current control in amps. Leave blank if not supported. | Saved/detected value or the form’s shown fallback |
| Connector status sensor | Entity ID reporting connector status. Leave blank to skip plug detection. | Saved/detected value or the form’s shown fallback |
| EV charging power sensor | Entity ID reporting measured EV charging power in W or kW. Used for dashboard power and charging-state detection; leave blank if unavailable. | Saved/detected value or the form’s shown fallback |
| EV battery SoC sensor | Entity ID reporting EV battery SoC as a percentage. Leave blank if unavailable. | Saved/detected value or the form’s shown fallback |
| Fallback EV battery SoC sensor | Optional second EV battery SoC sensor. Used only when the primary SoC sensor is unavailable or invalid. | Saved/detected value or the form’s shown fallback |
| Usable EV battery capacity | Optional usable capacity for the anonymous EV connected to this shared charger. Leave blank to use the estimated 60 kWh fallback. | 1.0–250.0 kWh; step 0.1 |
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

## Tesla native Charge on Solar

For compatible Tesla vehicles with Powerwall and a PowerSync Fleet or Teslemetry connection, PowerSync can explicitly read and manage Tesla's native Charge on Solar settings. It is a separate controller from PowerSync Solar Surplus or Smart Schedule. Turn off PowerSync EV sessions before using it, and confirm disabled native readback before restarting PowerSync control. Reads and changes incur provider costs; Teslemetry may wake the vehicle. PowerSync Fleet requires vehicle registration and its paired virtual key. See [Native Tesla Charge on Solar services](Services-Reference#native-tesla-charge-on-solar) for eligibility, request costs, ownership holds and recovery.

### Include Tesla schedules in household planning

**EVs & Chargers > Vehicles > Plan Tesla charge schedules** controls imported Tesla schedule demand per car. It starts on, including when PowerSync Smart EV Charging is off. Future home windows remain in the plan while away or unplugged; turn this switch off for a longer absence if no home charge is expected. It changes PowerSync's forecast only: Tesla keeps running its saved schedules. PowerSync Smart Schedule is controlled separately.

The **Home charge forecast** below this switch lists the car's planned home windows, estimated energy and power. It also appears on the optimisation screen when Smart EV Charging is off. Fresh schedules already held by HA remain usable while the car sleeps, with bounded schedule and battery freshness. Near-zero unplugged voltage does not represent the next charge's supply voltage.

### Battery-powered charging near zero grid flow

Scheduled charging with no grid import holds its rate while the home battery keeps measured grid flow within the configured tolerance. Small fluctuations inside that tolerance do not reduce the rate repeatedly. Inverter capacity limits and reductions for grid imports above tolerance still apply.


## Home Assistant charging mode actions

Use **Developer Tools → Actions** or an HA automation to set a mode's enabled state:

| Action | Parameters |
| --- | --- |
| `power_sync.set_solar_surplus_charging` | `entry_id`, `enabled` |
| `power_sync.set_scheduled_charging` | `entry_id`, `enabled` |
| `power_sync.set_price_level_charging` | `entry_id`, `enabled` |
| `power_sync.set_smart_schedule_charging` | `entry_id`, `enabled`, exact configured `vehicle_id` |

Set `enabled` to true or false; repeating an action keeps that desired state. Existing mode settings are preserved. New installations use these actions rather than EV mode switches on the integration screen.

**Existing Solar Surplus automations keep working:** the old switch retains its entity ID and visibility. It is not hidden or removed, preserving device- and area-targeted switch actions too. Migration is optional: replace its switch action with `power_sync.set_solar_surplus_charging` when convenient. Only hide an old switch after migrating indirect automation targets too.

To preserve a battery margin during a Scheduled Charging window, disable Scheduled when the battery reaches your threshold, and check the threshold at window start and after HA restarts too. Re-enable for the next day's window with the same SOC check. Allow a margin for telemetry/evaluation delays. Disabling Scheduled leaves Solar Surplus and Price Level eligible; it is not a blanket charger stop.

Settings apply through the normal EV evaluation cycle; Solar Surplus also uses its existing disable cleanup. Successful action completion proves saved eligibility, not a physical charging stop. Monitoring Mode and existing ownership and provider safeguards still apply.

## EV SoC sensors with OCPP

A single OCPP charger can reuse **EV battery SoC sensor** and **Fallback EV battery SoC sensor** from EV Charging options with **Enable generic charger** off. Both sensors must describe the same car. Native OCPP SoC takes priority; unavailable or invalid readings fall back to those sensors. The EV display, Smart Schedule and target-SoC checks share the resolved value. Smart Schedule waits for a usable SoC and requests a stop if its session loses that reading. Multiple OCPP chargers are not assigned the global sensor pair automatically. See [EV SoC setup and limitations](https://github.com/bolagnaise/PowerSync/blob/main/docs/ev-charging.md#ev-soc-sensors-with-ocpp).
# Generic chargers with on/off control

For price-level battery-target control, a generic charger without an amps entity supports on/off operation. PowerSync pauses charging when the available budget cannot support its configured full charge rate; a switch cannot apply a reduced positive amp setting. Check the grid-import limit and battery-charge reservation when investigating a pause. Variable-rate control requires a supported amps entity; do not assign a kW entity to the amps field.

From v2.12.1766, Dynamic EV applies changes to Smart Optimization's **Maximum grid import** during an active session. Clearing the optimizer limit still leaves other applicable site and charger limits in effect.
