# Connection methods and sensors

During setup, select the [battery system](Battery-System-Setup) and then its connection method. To change the route later, open **Settings > Devices & Services > PowerSync > Configure > Battery connection method & sensors**. A connection method determines which device or integration supplies readings and which controls it can perform.

| Route | What PowerSync uses | What to check first |
| --- | --- | --- |
| Direct device connection | Device IP/serial connection owned by PowerSync | Supported model/firmware, enabled protocol and write permission; avoid competing clients |
| Configured provider | Selected Tesla energy API provider | Correct site, access and permissions; energy and vehicle API choices are separate |
| Companion integration | Telemetry/control entities from a selected HA integration | Install and configure that integration first; required telemetry and control entities must exist |
| Monitoring-only integration/cloud route | Readings used for sensors, accounting and planning | Fresh telemetry for the correct site; this route does not enable battery dispatch |
| Custom external controller | Explicitly selected household/battery telemetry | The custom battery route publishes a plan in monitoring mode and does not enable battery dispatch; separately configured curtailment has its own permission and route |

## Choosing the source

**Connection method** lists only the selected battery's registered routes. **Home Assistant integration** selects a source when companion entries are available. A single suitable entry can be selected automatically; with multiple sites/inverters, choose the intended entry explicitly. A selected integration takes precedence over a discovery anchor where both are supported. For Modbus devices that allow a single client, choose the companion route when another integration already owns the connection.

Sungrow YAML-based installations can use **Sungrow anchor sensor** to constrain discovery to the existing Modbus namespace when there is no config entry to select. Leave an optional anchor unset rather than choosing an unrelated sensor. Missing required telemetry, a wrong integration domain or ambiguous sources must be resolved before continuing. An enabled but currently unavailable entity can be discovered; discovery alone does not establish a healthy live reading.

**Additional sensors** chooses the amount of extra sensor exposure. It is separate from the source needed for canonical SOC, battery/grid/solar power and home load. GoodWe's **Whole-site solar power sensor (all PV)** can include all PV at the site, rather than only the battery inverter's PV; see [GoodWe](Battery-GoodWe).

## Power signs and measurements

PowerSync's normalized grid power is positive for import and negative for export. Battery power is positive for discharge and negative for charge. The supported integration profiles normalize known upstream conventions; do not invert a source again merely because its original sensor uses another sign. Custom telemetry must follow the requested conventions. Power sensors use W or kW; cumulative energy uses Wh/kWh and is not interchangeable with live power.

## Changing battery or connection

**Change battery / control method** selects a different battery brand. Selecting the current brand returns to the menu; use its separate connection page to edit credentials or endpoints. Selecting a new brand persists that choice and removes other-brand connection keys before its connection page is completed. Have the new details ready; cancelling is not an atomic preview or guaranteed undo.

Changing a connection profile can first restore control state owned by the old route. If that cleanup fails, PowerSync aborts the profile change rather than persisting the new route. Successful connection/profile saves reload the integration. Review telemetry again after reload before relying on dispatch.

Existing installations without a valid explicit profile resolve through their saved legacy connection type. An invalid or cross-brand profile does not grant another system's controls.

## Verify the connection

1. Save your changes and wait for the integration to reload.
2. Compare fresh SOC, grid, battery, solar and home-load readings with the upstream integration or vendor for the same site and time.
3. For a permitted and supervised control, check the returned status, device readback and measured power. A monitoring route can produce valid telemetry and a plan without sending battery commands. See [Controls and automations](Controls-and-Automations).

## Field reference

### Battery connection method & sensors — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Connection method | Only connection bundles validated for the selected battery are offered. | Saved/detected value or the form’s shown fallback |
| Additional sensors | Recommended shows useful battery, solar, grid, energy and status values without duplicating recorder entities. | Fallback recommended |
| Home Assistant integration | Select the exact upstream integration entry for this physical installation. | Saved/detected value or the form’s shown fallback |
| Sungrow anchor sensor | For YAML-based Sungrow setups, select a sensor belonging to the intended inverter. | Saved/detected value or the form’s shown fallback |
| Whole-site solar power sensor (all PV) | Optional. A sensor reporting TOTAL solar production for the whole property: the GoodWe inverter's own PV plus any AC-coupled array such as Enphase microinverters. Leave empty if the GoodWe PV strings are all your solar. If this sensor becomes unavailable, PowerSync ignores solar samples instead of using a partial reading. | Saved/detected value or the form’s shown fallback |

### Battery connection method & sensors — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Connection method | Only validated bundles are offered. Existing installations keep their current method until changed here. | Saved/detected value or the form’s shown fallback |
| Additional sensors | Recommended shows high-value battery, solar, grid, energy and status entities. All supported includes every sensor in the selected source scope. | Saved/detected value or the form’s shown fallback |
| Home Assistant integration | Select the exact upstream integration entry for this physical installation. | Saved/detected value or the form’s shown fallback |
| Sungrow anchor sensor | For YAML-based Sungrow setups without a config entry, select a sensor belonging to the intended inverter. PowerSync will restrict discovery to its stable namespace. | Saved/detected value or the form’s shown fallback |
| Whole-site solar power sensor (all PV) | Optional. A sensor reporting TOTAL solar production for the whole property: the GoodWe inverter's own PV plus any AC-coupled array such as Enphase microinverters. Leave empty if the GoodWe PV strings are all your solar. If this sensor becomes unavailable, PowerSync ignores solar samples instead of using a partial reading. | Saved/detected value or the form’s shown fallback |

<a id="monitoring-is-not-hardware-isolation"></a>

## Control permissions in Monitoring Mode

Monitoring-only connection profiles restrict battery hardware writes. On a writable profile, optimizer **Monitoring Mode** blocks automatic dispatch and can still allow manual actions. A separate automatic [curtailment route](Curtailment) can operate in monitoring mode when you grant its explicit permission. Check measured power after any owned-control cleanup.
