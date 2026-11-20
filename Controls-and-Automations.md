# Controls and automations

Use the PowerSync dashboard or Home Assistant actions for manual control. Use [Configuration](Configuration) to set ownership, pricing and other persistent options. The [Services Reference](Services-Reference) lists action names, parameters and result fields.

## Manual controls

Force charge/discharge, Restore normal, Hold SOC and hardware reserve require a writable [battery connection](Connection-Methods). Set the duration and target power before starting a supported force action. A force target of zero requests the inverter or BMS maximum. For deliberate zero battery output on a paired Powerwall, see [Fixed power and Idle](Services-Reference#tesla-battery-output-and-native-site-limits).

A manual action can take ownership from the optimizer. Monitoring Mode blocks automatic battery dispatch and still allows eligible manual actions on a writable route. Supported curtailment can run when separately authorized. Restoration can also command the device to release settings PowerSync owns. Select a monitoring-only connection profile when the battery connection itself should be read-only.

## Plan, command and result

Check the current action and its owner, then compare its command and device readback with measured battery, grid or solar power for the same interval. A plan describes expected operation. An accepted command records the provider response. Power readings show what happened at the site. See [Troubleshooting](Troubleshooting) for the readings and timestamps to collect.

## HA automations and PowerSync automations

Build HA automations with the actions and entities listed in the [Services Reference](Services-Reference). The PowerSync mobile app has its own [automation builder](Mobile-App). In either interface, choose the measurement and time window for an energy trigger such as **Import kWh**. Set retailer allowances in [tariff configuration](Tariffs-and-Time-Periods).

## After a restart or control change

Confirm restoration has finished, telemetry is fresh and the expected controller owns the device. After an access interruption, follow [HA optimiser recovery](HA-Optimiser-Access#optimiser-access-and-recovery) before enabling automatic dispatch.

<a id="powerwall-off-grid-control-v2120"></a>

## Powerwall Off-Grid Control

Use off-grid actions only on a supported Powerwall with local gateway access. Verify Backup Reserve and available battery energy before disconnecting from the grid.

### Setup

Powerwall 3 requires [gateway pairing](Battery-System-Setup#powerwall-local-control-pairing) and a supported PowerSync or Fleet access token. Powerwall 2 uses the local gateway address and customer password. The mobile controls are under **Settings > Battery Setup > Local Control**.

### Off-Grid Curtailment

For automatic islanding during eligible export-price windows, configure [Powerwall off-grid curtailment](Curtailment#off-grid-curtailment-in-the-optimizer).

### HA Services

The HA actions require a paired gateway. Use `power_sync.powerwall_go_off_grid` and `power_sync.powerwall_reconnect_grid`. Confirm the measured grid state before relying on either result.

### Requirements

Check gateway reachability and the conditions for your Powerwall model in [Setup](#setup).

## Away Mode

Away Mode protects the load forecast from holiday or low-occupancy periods. Without it, an extended trip can fill the recorder history with very low consumption, causing the optimizer to underestimate normal evening and overnight load when you return.

Switch on **Away Mode** before leaving. Turn it off when you return.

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
