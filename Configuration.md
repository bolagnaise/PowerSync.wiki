# Configuration

Open **Settings > Devices & Services > PowerSync > Configure** in Home Assistant. This page follows the v2.12.1411 menu. The choices shown depend on your battery, connection method and electricity provider. For a new installation, start with [Installation](Installation).

| Menu entry, in order | What to configure |
| --- | --- |
| [Display currency](General-Settings) | Currency labels used by clients; no conversion of tariff prices |
| [Electricity pricing & provider](Electricity-Providers) | Provider, account/site, rates and plan-specific settings |
| [Change battery / control method](Connection-Methods#changing-battery-or-connection) | Select a different battery system |
| [Battery connection method & sensors](Connection-Methods) | Direct, companion-integration or monitoring route; source and sensor selection |
| [Provider portal login](Provider-GloBird#provider-portal-login) | GloBird only: connect/refresh account and billing data |
| Selected battery connection | API, host, serial or companion settings; use the [battery directory](Battery-System-Setup) |
| [Smart Optimization](Optimization-Settings) | Planning mode, goals, reserves, inputs, limits, dispatch and AI explanation |
| [HA optimiser access](HA-Optimiser-Access) | Pair this HA server, refresh access or resume when requested |
| [EV charging](EV-Smart-Charging) | Vehicle/charger control connections |
| [EV load management](EV-Load-Management) | Phase-current inputs and per-phase limits |
| [Advanced settings](Advanced-Features) | Specialist features listed below |

The selected battery entry is **Tesla API connection**, **Sigenergy connection**, **Sungrow Modbus connection**, **FoxESS connection**, **GoodWe connection**, **AlphaESS connection**, **ESY Sunhome connection**, **SAJ H2 connection**, **Fronius GEN24 storage connection**, **Neovolt connection**, **Anker Solix connection**, **Custom external controller** or **Solax connection**. The SolarEdge entry is missing an English menu label in this version; see [Known limitations](Known-Limitations).

## Advanced settings

| Menu entry | Reference |
| --- | --- |
| Network export limits / Flexible Exports | [Network envelope monitoring](Network-Export-Limits) |
| AC inverter curtailment | [Separate AC inverter](AC-Inverter-Curtailment) |
| Curtailment settings | [Independent curtailment permissions and thresholds](Curtailment) |
| Additional solar accounting | [Include a separate array missing from Solar](Additional-Solar-Accounting) |
| Demand charge tracking | [Peak/billing settings](Demand-Charges) |
| Weather & solar forecast | [Forecast sources](Weather-and-Solar-Forecasts) |
| PowerSync auto-update | [Scheduled HACS updates and restart](Updates-and-Maintenance) |
| PowerSync Cloud energy-flow reporter | [Optional reporter](Cloud-Energy-Flow-Reporter) |
| Sungrow history relink | [History preview and migration](Sungrow-History-Relink), shown only for Sungrow |

**Back to PowerSync settings** returns to the main menu. Ordinary provider edits usually save their section and finish; you do not need to traverse every specialist page.

## Before changing settings

Connection saves normally reload the integration. Optimizer tunables can apply in place, while structural changes or a failed live update can require a reload. Existing values generally open from saved options, with legacy configuration and detected values as fallbacks. A successful save does not establish hardware behaviour.

Changing battery brand saves the new selection before its connection form is completed. Closing the flow does not guarantee rollback, and returning to the previous brand may require re-entering connection settings. Review [current limitations](Known-Limitations) before changing brands or saving a setup that uses grid-charge blackout windows.

These are HA configuration instructions. HA entities, HA services, [PowerSync automations](Controls-and-Automations) and the [mobile app](Mobile-App) are separate control surfaces.

## Amber Smart Shift connection and control owner

Configure native Amber battery login, the control owner, and permission to enable Smart Shift in the [Amber Smart Shift guide](Amber-Smart-Shift).
