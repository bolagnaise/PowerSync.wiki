# GoodWe

Choose your route in [Battery connection method & sensors](Connection-Methods). Edit connection details under **Configure > GoodWe connection**.

## Connection choices

| Connection method | What this route provides |
| --- | --- |
| PowerSync direct IP control | Direct device connection. Operations depend on the supported model, firmware and enabled write permissions. |
| Home Assistant GoodWe telemetry and EMS control | Uses the selected companion integration. Required control entities must be present and writable; telemetry alone is insufficient. |
| Home Assistant GoodWe integration — monitoring only | Monitoring and planning only; this route does not enable battery dispatch. |

<a id="features"></a>

### Supported Models

| Series | Type | Battery Control |
|--------|------|-----------------|
| **ET** | Three Phase Hybrid | Full support |
| **EH** | Three Phase Hybrid | Full support |
| **BT** | Three Phase Hybrid | Full support |
| **BH** | Three Phase Hybrid | Full support |
| **ES** | Single Phase Hybrid | Full support |
| **EM** | Single Phase Hybrid | Full support |
| **BP** | Single Phase Hybrid | Full support |
| **DT/MS/XS** | Grid-only (no battery) | Not supported |

### Connection Options

**UDP via WiFi Dongle (Default)**
- Port: **8899**
- Works with most GoodWe inverters out of the box

**TCP via LAN Dongle**
- Port: **502**
- Requires a GoodWe LAN dongle (WLA0000-01-00P V2.0)
- More reliable for installations with poor WiFi

For a third-party Modbus TCP gateway, use the [shared EMS connection](#modbus-tcp-gateway-setup).

### GoodWe Setup

1. **Find the inverter's IP address** — check your router's device list for the WiFi or LAN dongle
2. Select **GoodWe** as your battery system during PowerSync setup
3. Enter the inverter's **IP address**
4. Select the **protocol** (UDP or TCP) matching your dongle type
5. The **port** defaults automatically (8899 for UDP, 502 for TCP)
6. PowerSync tests the connection and auto-detects your inverter model

### Whole-site solar for AC-coupled arrays

If the property has solar on both the GoodWe hybrid and a separate AC-coupled
array, select **Whole-site solar power sensor (all PV)** on **Battery connection
method & sensors** during setup. Choose a sensor reporting the total instantaneous
production of all arrays, including the GoodWe PV strings. The sensor can use W,
kW or MW. Leave the field empty when all solar is connected to the GoodWe.

Existing installations can select, replace or clear the sensor through the
**Battery connection method & sensors** options form or the direct GoodWe
connection options. Saving reloads the integration and applies the selection to
both direct and Home Assistant entity telemetry.

PowerSync uses the whole-site reading, with the inverter's own PV as a lower
bound, and calculates household load from solar, grid and battery power. This
also handles negative inverter house-consumption readings that can occur with
AC-coupled generation. Corrected readings feed solar nowcasting, forecast
learning and daily energy accumulation.

If the selected sensor is missing, unavailable, non-numeric, non-finite or
negative, the displayed readings remain inverter-only. PowerSync marks the solar
sample invalid, skips solar nowcasting and forecast learning for that sample,
and skips its daily energy accumulation. Clearing the optional field restores
the normal inverter-only telemetry.

### Battery holds

From PowerSync v2.12.2005, compatible Direct IP inverters can use **Hold SoC**
and planned optimizer holds. PowerSync uses GoodWe's Conserve mode, which
blocks on-grid battery discharge while letting surplus solar charge the
battery. At the end of a hold, PowerSync checks that the inverter is back in
EMS Auto and retries if the restore is unconfirmed.

The inverter must expose writable EMS controls and use the EMS fallback
setting **Keep last mode**. PowerSync checks the fallback and leaves the
setting as configured. Battery holds and EMS load-following curtailment use
the same inverter control, so they cannot run together.

### Solar curtailment method

Direct and supported shared GoodWe control can curtail uneconomic export in two ways. Choose under **GoodWe connection** → **Solar curtailment method** (existing installations). Saving reloads the integration.

- **Export limit 0 W (default)** enables the export limiter and sets a 0 W limit, then restores the saved limiter values. Before a force discharge, PowerSync releases only its own curtailment or a 0 W zero-export hold. An export limit it did not set, such as one configured by your installer, stays in place, and the export runs within it. The GoodWe integration shows GoodWe's 65,535 W "no limit" value as 0 W. PowerSync reads an enabled limiter at that value as no limit and leaves it on.
- **EMS load following (BuyPower 0 W)** puts the inverter in GoodWe's documented EMS BuyPower mode with a 0 W grid set point. The inverter balances against its own meter: solar keeps supplying the house and charging the battery, surplus solar is reduced, and the battery covers any shortfall. Release restores the saved EMS mode and set point. It does not change the export limiter, Off-grid mode, fallback or meter settings.

Use EMS load following if the export limit is accepted but the inverter keeps exporting once the battery is full (seen on the ESA/EHA-G20). It needs a working GoodWe meter on the grid connection. The inverter's EMS fallback must also be the factory default, "keep last mode". PowerSync checks this and will not start load following otherwise, and it never changes the fallback. Force charge and force discharge take over from the hold while they run. If SEMS or another controller has already replaced the hold, PowerSync releases without overwriting it. An interrupted release is retried after a restart.

The curtailment card shows **Active** only after fresh telemetry shows export below 250 W.

### Shared connection requirements and recovery

The EMS select, EMS power number and selected telemetry sensors must belong to
the same GoodWe device and integration entry. The upstream integration must be
loaded and expose its inverter client. PowerSync checks the device serial and
the supported register map before issuing commands. Unsupported or unavailable
clients remain Pending; PowerSync does not open a fallback connection.

The shared route supports force charge, force discharge, Hold SoC, restore
normal, verified on-grid backup reserve, and both curtailment methods described
above. Setting backup reserve leaves off-grid DOD unchanged. An unchanged
reserve is not rewritten. Battery targets and mode are sent together using the
documented multi-register write, including an explicit zero-watt target for
BuyPower. Register readback confirms settings, not physical performance.

Before curtailment, PowerSync durably saves the original settings and the exact
device binding. It starts a new hold only from on-grid self-use and refuses an
EMS mode already owned by another controller. Interrupted writes and restores
remain recoverable after restart. A different device or re-created upstream
entry cannot inherit the old recovery record. If recovery is Pending, keep the
original entry and report the diagnostic warning rather than deleting it.

Keep SEMS, SmartShift and other EMS-writing automations from competing with
PowerSync. A Modbus connection has no exclusive ownership mechanism. When a
fresh read shows that another writer replaced the held settings, PowerSync
retires its claim without overwriting those settings. It never changes meter,
fallback, grid-code or off-grid configuration to enable curtailment.

Confirm that the inverter meter measures whole-site grid exchange. Check measured import and export during a supervised BuyPower test on your installation.

### Modbus TCP Gateway Setup

Install and configure the [GoodWe Experimental integration](https://github.com/mletenay/home-assistant-goodwe-inverter). Confirm that the intended device exposes the EMS mode select and EMS power limit number, commonly named `select.goodwe_ems_mode` and `number.goodwe_ems_power_limit`.

In **Battery connection method & sensors**, choose **Home Assistant GoodWe telemetry and EMS control** and select the upstream entry. If needed, set **EMS Entity Prefix** under **Configure > GoodWe connection** to match its entities. PowerSync uses the upstream inverter client for supported EMS commands and register readback. Choose the monitoring-only route if the upstream client lacks the required control capability.

### Operation Modes

| Mode | Description |
|------|-------------|
| General / Auto | Normal self-consumption operation |
| ECO Charge / Buy Power | Force charge from grid |
| ECO Discharge / Sell Power | Force discharge to grid |

### Backup Reserve

GoodWe controls backup reserve using depth of discharge (how deeply the battery is allowed to deplete). PowerSync converts automatically:
- Setting backup reserve to 20% → battery allowed to deplete to 20%
- Setting backup reserve to 100% → battery kept fully charged (full backup)
- Internally this is written as DOD = 100 - reserve percentage

When leaving force-charge or force-discharge modes, PowerSync restores General / Auto operation before applying the reserve floor so the inverter is no longer stuck in ECO Charge or ECO Discharge while the DOD setting is updated.

## Check the result

Check whether the selected route reports fresh readings and is ready for control. For curtailment, compare the limiter or EMS readback with measured grid flow at the GoodWe meter. See [connection verification](Connection-Methods#verify-the-connection).

## Field reference

### GoodWe inverter connection — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Inverter IP address | Local IP address of your GoodWe inverter. | Saved/detected value or the form’s shown fallback |
| Protocol | UDP uses direct GoodWe control on port 8899. TCP uses Modbus on port 502 for LAN/Kit-20 setups. | Saved/detected value or the form’s shown fallback |
| Port | Default: 8899 for UDP, 502 for TCP. | 1–65535; step 1 |
| EMS control method | Choose how PowerSync sends GoodWe EMS commands. Direct IP requires UDP 8899 control. For TCP / LAN Kit-20 setups, PowerSync auto-uses detected GoodWe Experimental EMS entities because direct operation-mode writes do not reliably control the inverter. TCP / LAN Kit-20 telemetry can also use detected GoodWe HA sensors to avoid a second direct TCP/502 polling client. | Saved/detected value or the form’s shown fallback |
| GoodWe entity mode prefix | Required only when EMS control method is Home Assistant entity control. PowerSync will auto-detect a matching EMS entity pair when possible. You can also enter only the prefix for the GoodWe Experimental EMS controls. Example: goodwe uses select.goodwe_ems_mode and number.goodwe_ems_power_limit. | Saved/detected value or the form’s shown fallback |

### GoodWe connection — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Inverter IP address | Required for direct control. Leave empty when using the existing GoodWe Experimental connection. | Saved/detected value or the form’s shown fallback |
| Protocol | UDP uses direct GoodWe control on port 8899. TCP uses Modbus on port 502 for LAN/Kit-20 setups. | Saved/detected value or the form’s shown fallback |
| Port | Default: 8899 for UDP, 502 for TCP. | 1–65535; step 1 |
| EMS control method | Choose how PowerSync sends GoodWe EMS commands. Direct IP requires UDP 8899 control. For TCP / LAN Kit-20 setups, PowerSync auto-uses detected GoodWe Experimental EMS entities because direct operation-mode writes do not reliably control the inverter. TCP / LAN Kit-20 telemetry can also use detected GoodWe HA sensors to avoid a second direct TCP/502 polling client. | Saved/detected value or the form’s shown fallback |
| GoodWe entity mode prefix | Required only when EMS control method is Home Assistant entity control. PowerSync will auto-detect a matching EMS entity pair when possible. You can also enter only the prefix for the GoodWe Experimental EMS controls. Example: goodwe uses select.goodwe_ems_mode and number.goodwe_ems_power_limit. | Saved/detected value or the form’s shown fallback |
| Solar curtailment method | How supported direct or shared GoodWe control stops uneconomic export. Export limit writes a 0 W grid export limit. EMS load following holds grid exchange at 0 W with GoodWe's EMS BuyPower mode, so solar keeps supplying the house and battery while surplus PV is reduced. Use it when the export limit is accepted but the inverter keeps exporting at full battery (seen on ESA/EHA-G20). Needs a working GoodWe meter and EMS fallback 47505 = 10. | Export limit 0 W (default) |
| Whole-site solar power sensor (all PV) | Optional. A sensor reporting TOTAL solar production for the whole property: the GoodWe inverter's own PV plus any AC-coupled array such as Enphase microinverters. Leave empty if the GoodWe PV strings are all your solar. If this sensor becomes unavailable, PowerSync ignores solar samples instead of using a partial reading. | Saved/detected value or the form’s shown fallback |
