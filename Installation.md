# Installation

## Prerequisites

Set up Home Assistant and [HACS](https://hacs.xyz/). Check the companion integrations, network access and permissions required by your battery connection. Have your electricity plan details, and any account or site credentials the provider requires. [Battery connections](Battery-System-Setup) · [Electricity providers](Electricity-Providers)

## Install via HACS

1. In HACS, open **Custom repositories**.
2. Add `https://github.com/bolagnaise/PowerSync` as an **Integration** repository.
3. Find PowerSync in HACS, download it and restart Home Assistant.

## Add the Integration

Open **Settings > Devices & services > Add integration**, search for **PowerSync** and add it. To edit an existing installation, open its **Configure** menu. [Configuration index](Configuration)

## Configure

1. Choose your **Electricity provider**. Follow the provider's account, region, site or plan steps. [Electricity providers](Electricity-Providers) · [Tariffs and time periods](Tariffs-and-Time-Periods)
2. Select your battery system. **Custom / external controller** opens a planner-only setup with Home Assistant entities. Other systems open the initial optimizer settings, including **Optimization mode**. [Optimization settings](Optimization-Settings)
3. Choose your battery connection and its telemetry sources. Follow any device, account or companion-integration steps offered on that route. Some Home Assistant-based routes finish after entity discovery. [Connection methods](Connection-Methods)

The electricity provider supplies rates. Battery telemetry and control can require a separate account or connection.

## HA optimiser access

Open **Settings > Devices & services > PowerSync > Configure > HA optimiser access** and follow the next step shown for this server. Pairing and any required resume step are covered in the [HA optimiser access guide](HA-Optimiser-Access).

## Verify Setup

1. Confirm fresh battery level, solar, grid, battery and home-load readings for the intended site. Check units and power direction. [Sensors](Sensors)
2. Verify current prices against your provider. To use Smart Optimization, configure your forecast, then check the action plan against your tariff and site limits. [Weather and solar forecasts](Weather-and-Solar-Forecasts) · [Dashboard](Dashboard-Setup)
3. Before enabling automatic control, check device support, access and which system owns dispatch. When checking the result, compare device readback with measured power. [Controls and automations](Controls-and-Automations) · [Troubleshooting](Troubleshooting)

## Field reference

### Electricity provider — initial setup

Choose **Other / Custom TOU** to enter rates manually when your provider is absent. The fresh form defaults to Amber. [Electricity providers](Electricity-Providers)
