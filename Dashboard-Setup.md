# Dashboard Setup

A pre-built Lovelace dashboard is included for visualizing all PowerSync data.

## Required HACS Frontend Cards

Install these via HACS > Frontend:

- `button-card` — Compact chips for controls
- `card-mod` — Custom card styling
- `power-flow-card-plus` — Real-time energy flow visualization
- `apexcharts-card` — Advanced charting for price/energy history

## Installation

1. Install the required HACS cards listed above
2. Copy the dashboard YAML from `HA Dashboard/power_sync_dashboard.yaml` in the repository
3. In Home Assistant: **Settings > Dashboards > Add Dashboard**
4. Edit the new dashboard > three dots menu > **Raw configuration editor**
5. Paste the YAML content and save

## Required Helper Entities

The Force Charge and Force Discharge controls require `input_select` helpers:

1. Go to **Settings > Devices & Services > Helpers**
2. Click **+ Create Helper > Dropdown**
3. Create `force_charge_duration` with options: `15`, `30`, `45`, `60`, `90`, `120`, `150`, `180`, `210`, `240`
4. Create `force_discharge_duration` with options: `15`, `30`, `45`, `60`, `90`, `120`, `150`, `180`, `210`, `240`

## Blueprints

### Battery Health from Capacity Sensor

If your battery integration exposes a capacity sensor (e.g. Tesla Powerwall), you can use this blueprint to automatically sync battery health data into PowerSync. It reads the current capacity, calculates degradation against the manufacturer spec, and calls `power_sync.sync_battery_health` every 6 hours.

**Import:**

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/bolagnaise/PowerSync/blob/main/blueprints/battery_health_from_powerwall_capacity_sensor.yaml)

Or manually: **Settings > Automations & Scenes > Blueprints > Import Blueprint** and paste:

```
https://github.com/bolagnaise/PowerSync/blob/main/blueprints/battery_health_from_powerwall_capacity_sensor.yaml
```

**Configuration:**

| Setting | Description | Example |
|---------|-------------|---------|
| **Capacity sensor** | Sensor reporting current battery capacity | `sensor.powerwall_capacity` |
| **Capacity sensor unit** | Whether the sensor reports in kWh or Wh | `kwh` |
| **Original capacity (Wh)** | Manufacturer spec total capacity | `13500` (1x Powerwall), `27000` (2x) |
| **Battery count** | Number of batteries (reporting only) | `1` |
