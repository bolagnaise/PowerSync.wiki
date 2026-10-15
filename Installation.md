# Installation

## Prerequisites

Home Assistant and [HACS](https://hacs.xyz/) must be running. Check the [battery connection reference](Battery-System-Setup) for device protocol, companion-integration and write-permission requirements, and the [provider reference](Electricity-Providers) for credentials and written tariff terms. Have fresh site telemetry and a supported [solar forecast source](Weather-and-Solar-Forecasts) for Smart Optimization.

## Install via HACS

1. In HACS, open **Custom repositories**.
2. Add `https://github.com/bolagnaise/PowerSync` as an **Integration** repository.
3. Download PowerSync and restart Home Assistant.

## Add the Integration

Open **Settings > Devices & Services > Add Integration**, search for **PowerSync** and add it. A duplicate installation is rejected; use the existing entry's Configure menu to edit settings.

## Configure

1. Select the electricity provider and complete its account/site, region, tariff or plan screens. Available choices are Amber, Localvolts, Flow Power, AGL Battery Rewards, GloBird, CovaU SolarMax, AEMO VPP, Octopus, EPEX, New Zealand TOU and Other / Custom TOU.
2. Select the battery system. **Custom / external controller** takes its own telemetry/planner-only path.
3. For other batteries, complete the initial optimizer settings. **Optimization mode** is part of this form, along with the applicable goals, reserves and limits; it is not a separate universal setup screen.
4. Select the connection method and source/sensor options. Integration-based monitoring, GoodWe HA and SolarEdge HA-only can finish after source discovery; other routes continue to their battery connection screens.
5. Complete any API/site, IP/serial, optional cloud or companion-integration details requested for that route.

Use [Connection methods](Connection-Methods) to choose ownership/capability, [Tariffs and time periods](Tariffs-and-Time-Periods) to enter rates, and [Optimization settings](Optimization-Settings) for field meanings. Provider account login, pricing discovery and battery control are separate steps and may require different credentials.

Later, **Settings > Devices & Services > PowerSync > Configure** opens the [configuration menu](Configuration). It has dedicated pricing, battery, optimizer, access, EV and Advanced entries. A section edit usually saves directly; it does not require continuing through every specialist screen. Review [current configuration limitations](Known-Limitations) before switching battery brand or saving existing blackout-window settings.

## HA optimiser access

Open **Settings > Devices & Services > PowerSync > Configure > HA optimiser access** to check access and pair this HA server with your PowerSync account.

The **free existing-user transition period** is separate from the seven-day trial offered with direct subscription signup. The dialog shows the transition deadline and whether this HA server is paired. Linking GitHub or Discord on the website does not complete HA server pairing: choose **Start pairing**, approve the displayed code on your account page, then return to HA and choose **Finish pairing**.

Follow the next step shown in the dialog. Use **Resume optimisation** only when requested, after access is available and recovery has completed. When it says no Resume action is needed, you can close the window. Access availability does not turn on Smart Optimization or turn off Monitoring Mode.

**Reset pairing** disconnects this HA server locally. Revoke the old installation in your account before pairing a replacement. Monitoring, dashboards, manual controls and recovery remain available.

## Verify Setup

Check fresh battery SOC, solar, grid, battery and household-load sensors for the intended site. Verify units and import/discharge signs. Check the current provider price/tariff schedule and source timestamps. An available plan in monitoring mode is not proof of control.

For dispatch, confirm the selected route supports it, access is available, the optimizer is enabled and ownership/Monitoring mode permits the intended action. Verify device readback and measured power separately from a successful save. Use [Troubleshooting](Troubleshooting) when required telemetry or source discovery fails.

## Field reference

The tables use the current form labels and help text. They list the conditional field union: a field can be hidden for a different battery, provider, route or available integration. The instructions above explain those conditions. Existing saved/discovered values take precedence over fresh fallbacks. Rate units follow the provider; check the displayed currency/energy unit.

### Electricity provider — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Electricity provider | If your retailer is not listed, choose Other / Custom TOU to enter rates manually. | Fallback amber |
