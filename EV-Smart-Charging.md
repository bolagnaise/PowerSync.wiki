# EV Smart Charging

PowerSync coordinates EV charging alongside battery optimization. The EV charging plan is included in the battery optimizer's schedule so both systems plan around each other — the EV won't compete with the battery for grid import at the worst time.

## How It Works

PowerSync shares your available grid capacity between the battery and the EV. When the battery is charging hard overnight, the EV gets what's left over. As the battery tapers off, more power flows to the EV automatically.

During the day, excess solar that can't go into the battery or power the house gets directed to the EV first before being exported.

Both the battery and EV plans update every 5 minutes.

## Charging Modes

| Mode | Description |
|------|-------------|
| **Solar Only** | Charge from excess solar, plus active free-grid periods |
| **Prefer Solar** | Prefer solar, use grid during cheap periods if needed |
| **Cheapest** | Charge during cheapest periods (grid or solar) |
| **Meet Deadline** | Charge to meet departure time, using cheapest available windows |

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

Scheduled Charging reconciles each eligible Tesla separately, including cars
already charging under Solar Surplus. It can take over Solar Surplus through
the existing ownership policy, but preserves Manual, external and Smart
Schedule ownership. A rejected start remains eligible for a later retry;
partial success is reported per vehicle. When the window ends or Scheduled
Charging is disabled, cleanup targets its own sessions even if Price-Level
charging continues on another car. An active mode describes accepted control,
not independent proof that the vehicle is drawing power.

Externally started charging follows the vehicle's **Externally Started Charging** policy. **PowerSync controls charging - recommended** is the default: enabled automatic modes can enforce their limits and change current. **Allow hands-off external charging** leaves an external session alone until unplugged; an explicit Manual or Boost command can take control sooner. Saved hands-off policies on older anonymous Generic/OCPP profiles remain associated with the exact configured charger; ambiguous profiles or conflicting charger mappings are not borrowed. A car's automatic start-on-plug and a start from the car app can look identical, so choose the policy for the behavior you want.

Price-Level applies the configured price and home-battery minimum to Generic and OCPP plug-in starts as well as sessions started by PowerSync. Untracked charging must have current charging-status or delivered-power telemetry from that exact configured charger. An on switch alone, stale readings, another charger's readings, and OCPP offered power do not establish charging. Other PowerSync owners, away/unplugged vehicles, and the hands-off policy remain protected. A pending PowerSync Generic start is cancelled when its Price-Level decision becomes ineligible or the mode is disabled.

Recent PowerSync commands and fresh restart recovery state take priority over delayed telemetry. A stop acknowledgement is not proof that charging physically stopped; check fresh charger power/status when confirming the result.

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

### Tesla Vehicle Charging

Tesla EV charging is separate from the Tesla Powerwall energy-site provider. Configure the EV provider under **Configure > EV charging**:

| Provider | Use When |
|----------|----------|
| Fleet API / Teslemetry | You want cloud vehicle commands and telemetry |
| Tesla BLE (ESPHome) | You have local Bluetooth entities exposed by ESPHome |
| Teslemetry Bluetooth | You use Teslemetry's native HA Bluetooth entities |
| Both | You want local BLE/BT first with cloud fallback |

For BLE-style providers, the entity prefix must match the ESPHome or Teslemetry Bluetooth entity names. For multiple vehicles, enter comma-separated prefixes.

In combined setups, manual plug/location checks select usable entities for the same vehicle across Tesla Fleet and Teslemetry, including Home Assistant's numbered entity names such as `_2`. A second vehicle's BLE plug cache cannot authorize a start.

A BLE bridge being online or discovering the car does not mean the vehicle has woken successfully. PowerSync requires fresh vehicle wake evidence before sending BLE start, current-limit or charge-limit commands. If wake-up fails, **Both** mode can use its configured fallback provider. Repeated wake attempts to that failed bridge are briefly delayed; another vehicle's bridge remains independent.

After a BLE command is sent, PowerSync checks fresh vehicle readback. An uncertain response is not an immediate reason to repeat the write through another provider. An uncertain start uses the vehicle-specific physical charging check; if charging cannot be confirmed, PowerSync requests a stop for that same vehicle. Charging-state aliases are supported, and actual current or power is required for start confirmation. Weak BLE coverage can still require moving or repairing the bridge; a software update cannot repair the radio connection itself.


With Solar Surplus enabled, PowerSync uses Tesla charging state and measured charging power to distinguish an active charge from a stopped session. When reliable telemetry reports stopped at 0 W, stale commanded current is removed from the surplus calculation and PowerSync can restart charging after the configured sustained-surplus delay. If either signal is unavailable, the previous commanded-load fallback remains in place rather than assuming the vehicle has stopped.

After Solar Surplus requests a stop, the loadpoint shows a pending, unsuccessful
or unconfirmed stop instead of an expired stop-delay countdown. The requested
target is zero while the previous commanded current and measured current remain
separate. An unsuccessful result does not establish whether a backend sent the
command. Stop warnings clear after a successful result, renewed surplus, or a
newer same-vehicle stopped observation with fresh zero power; that independent
observation does not establish that PowerSync caused the stop. BLE stops still
require the existing wake and fresh vehicle-readback checks.

For a Tesla Smart Schedule start, an accepted Home Assistant service call is not treated as proof that the vehicle began charging. PowerSync waits up to 90 seconds for fresh, vehicle-specific charging state plus measured current or power before it creates the managed session. A vehicle already proven to be charging, such as after a Home Assistant reload, is recovered into the managed session without another start request. If a new start is not physically confirmed, PowerSync sends a vehicle-scoped compensating stop request, records whether Home Assistant accepted that request, rebuilds the plan from current SOC, and retries with a bounded backoff; the failed attempt does not leave a timer or ownership lease behind.

The configured maximum current is a ceiling, not an instruction to overwrite a lower limit reported by the currently attached charger or vehicle. For example, if Smart Schedule is configured for 32 A but the active Tesla charging path reports 15 A, planning and commands remain capped at 15 A and the mismatch is logged. Raise that limit in the charger or Tesla controls only after confirming the circuit and EVSE support the higher current.

### Zaptec

PowerSync supports either a Zaptec charger entity from the Zaptec HA integration or direct Zaptec Cloud API mode. Standalone Zaptec Cloud mode can use the Zaptec installation ID for current limiting and does not require the HA integration to expose the charger switch.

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

If PowerSync cannot or should not control your charger, use **Configure > Optimization > Planned EV load forecast sensor** instead of setting up a controllable EV charger. This is intended for dumb EVSEs, read-only charger integrations, Node-RED flows, templates, MQTT sensors, or any other Home Assistant sensor that can publish expected EV demand.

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

<p align="center">
  <img src="images/app-ev-charging.png" alt="EV Charging" width="250"/>
</p>

1. In the mobile app: **Settings** > **EV Charging**
2. Enable **Smart EV Charging**
3. Select your **Charger Type**
4. Enter charger connection details
5. Set your **Grid Capacity** (typically 7kW single phase, 22kW three phase)

In Home Assistant, the same connection settings are available under **Settings > Devices & Services > PowerSync > Configure > EV charging**. Mobile app charging modes and automation actions are app-level PowerSync controls; they are not separate Home Assistant Developer Tools services.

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

Forecast-only EV load uses the same load forecast overlay step, but it does not require EV integration to be enabled and does not create charger commands.
