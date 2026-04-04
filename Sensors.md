# Sensors

PowerSync automatically creates sensor entities for energy monitoring. The sensors available depend on your battery system and whether Smart Optimization is enabled.

---

## Core Sensors

All battery systems get these real-time power sensors:

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Solar Power | `sensor.power_sync_solar_power` | kW | Total solar generation |
| Grid Power | `sensor.power_sync_grid_power` | kW | Grid import (+) / export (-) |
| Battery Power | `sensor.power_sync_battery_power` | kW | Charge (+) / discharge (-) |
| Home Load | `sensor.power_sync_home_load` | kW | Home consumption |
| Battery Level | `sensor.power_sync_battery_level` | % | State of charge |

---

## Daily Energy Sensors

Accumulated energy totals that reset at local midnight. Available for **all battery systems**:

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Daily Solar Energy | `sensor.power_sync_daily_solar_energy` | kWh | Solar generation today |
| Daily Grid Import | `sensor.power_sync_daily_grid_import` | kWh | Energy imported from grid today |
| Daily Grid Export | `sensor.power_sync_daily_grid_export` | kWh | Energy exported to grid today |
| Daily Battery Charge | `sensor.power_sync_daily_battery_charge` | kWh | Battery charge energy today |
| Daily Battery Discharge | `sensor.power_sync_daily_battery_discharge` | kWh | Battery discharge energy today |
| Daily Home Consumption | `sensor.power_sync_daily_load` | kWh | Home energy consumption today |

All daily energy sensors use `state_class: total_increasing` and are compatible with the HA Energy Dashboard.

---

## EV Sensors (v2.6.5+)

Created automatically when EV charging is configured. These sensors feed into the tesla-style-energy-flow card and power flow visualizations.

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| EV Power | `sensor.power_sync_ev_power` | kW | Current EV charging power |
| EV Battery Level | `sensor.power_sync_ev_battery_level` | % | EV battery state of charge |

---

## PV Array Sensors (v2.6.5+)

Created automatically for systems that report individual PV string data via Modbus.

### Sigenergy

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| PV DC Power | `sensor.power_sync_pv_dc_power` | kW | DC-coupled solar array power |
| PV AC Power | `sensor.power_sync_pv_ac_power` | kW | AC-coupled solar inverter power |

### FoxESS

See [FoxESS Sensors](#foxess-sensors) below for PV1/PV2 string sensors.

---

## FoxESS Sensors

FoxESS users get additional sensors from the Modbus data PowerSync already reads. These replace the need for a separate Modbus integration:

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| PV1 Power | `sensor.power_sync_pv1_power` | kW | DC string 1 power |
| PV2 Power | `sensor.power_sync_pv2_power` | kW | DC string 2 power |
| CT2 Power | `sensor.power_sync_ct2_power` | kW | AC-coupled inverter (e.g. Solis behind FoxESS) |
| Inverter Work Mode | `sensor.power_sync_work_mode` | — | Self Use / Feed-in / Backup |
| Minimum SOC | `sensor.power_sync_min_soc` | % | Backup reserve setting |
| Daily Battery Charge | `sensor.power_sync_daily_battery_charge_foxess` | kWh | Today's charge energy |
| Daily Battery Discharge | `sensor.power_sync_daily_battery_discharge_foxess` | kWh | Today's discharge energy |

---

## Battery Health

Available for **all battery systems**. The data source depends on your system:

| Sensor | Entity ID | Unit | Description |
|--------|-----------|------|-------------|
| Battery Health | `sensor.power_sync_battery_health` | % | Battery state of health |

**How it works by system:**

| System | Source | Setup Required |
|--------|--------|----------------|
| Sungrow | SOH read automatically from inverter via Modbus | None — works out of the box |
| Sigenergy | SOH read automatically from inverter via Modbus | None — works out of the box |
| GoodWe | SOH read automatically from inverter | None — works out of the box |
| Tesla | TEDAPI scan via mobile app, or capacity sensor blueprint | See [Blueprint](#battery-health-blueprint) below |
| FoxESS | No SOH register available | Shows "Unknown" |

For systems that read SOH automatically, the sensor updates every coordinator poll cycle. The `source` attribute indicates where the data comes from (`inverter_modbus` or `mobile_app_tedapi`).

---

## Optimizer Sensors

When [Smart Optimization](Smart-Optimization) is enabled, these sensors are created for **all battery systems**:

| Sensor | Entity ID | Description |
|--------|-----------|-------------|
| Optimizer Current Action | `sensor.power_sync_optimization_status` | Current action: idle, charge, discharge, export, self_consumption. Attributes: `power_w`, `status` |
| Optimizer Next Action | `sensor.power_sync_optimization_next_action` | Next scheduled action. Attributes: `time` (ISO timestamp), `power_w` |

> **Note:** LP price forecast sensors (`powersync_price_import_forecast`, `powersync_price_export_forecast`) are only created for dynamic pricing providers (Amber, Octopus Agile/Flux, AEMO, Flow Power, Localvolts). They are skipped for fixed-price providers like GloBird and NZ TOU where prices are already known.
