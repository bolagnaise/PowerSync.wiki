<p align="center"><img src="images/logo-circle.png" alt="PowerSync" width="160"/></p>

# PowerSync Wiki

This wiki covers the **PowerSync Home Assistant integration**. PowerSync Mobile connects to it as a client; the hosted PowerSync Cloud product has separate accounts and setup.

## Getting Started

1. [Install PowerSync and complete initial setup](Installation).
2. [Choose the battery and connection method](Battery-System-Setup).
3. [Select an electricity provider](Electricity-Providers) and [enter tariff periods](Tariffs-and-Time-Periods) when required.
4. [Configure Smart Optimization](Optimization-Settings), [check access](HA-Optimiser-Access) and verify fresh inputs before enabling dispatch.

## Configure an existing installation

The [Configuration index](Configuration) follows the actual HA menu, including conditional entries and Advanced settings. It is the starting point for finding any setting.

## Supported Battery Systems

The [battery directory](Battery-System-Setup) covers Tesla, Sigenergy, Sungrow, FoxESS, GoodWe, AlphaESS, ESY Sunhome, Solax, SAJ, Fronius, Neovolt, SolarEdge, Anker Solix and custom/external controllers. Capabilities depend on the selected connection route, not just the brand. Read [Connection methods and sensors](Connection-Methods).

## Features

- [Referral rewards](HA-Optimiser-Access#refer-friends)
- [Smart Optimization overview](Smart-Optimization) and [settings](Optimization-Settings)
- [EV charging](EV-Smart-Charging) and [EV load management](EV-Load-Management)
- [Weather and solar forecasts](Weather-and-Solar-Forecasts)
- [Curtailment](Curtailment) and [separate AC inverter control](AC-Inverter-Curtailment)
- [Advanced settings](Advanced-Features), including [network envelope monitoring](Network-Export-Limits)
- [Controls and automations](Controls-and-Automations)
- [Ongoing MCP diagnostics and private testing](Ongoing-HA-Diagnostics)

## Reference

[Sensors](Sensors) · [Services](Services-Reference) · [Dashboard](Dashboard-Setup) · [Troubleshooting](Troubleshooting) · [Current limitations](Known-Limitations) · [Technical optimizer reference](Optimization-Technical-Reference)

## Automation & Controls

Use the [control-surface guide](Controls-and-Automations) to distinguish HA configuration, entities/services and PowerSync automation actions. A plan, accepted command, device readback and measured physical result are different evidence levels.

## Mobile App

See [PowerSync Mobile](Mobile-App) for connection and verified navigation. [iOS TestFlight](https://testflight.apple.com/join/FhnUtSFy) · [Android Google Play](https://play.google.com/store/apps/details?id=com.powersync.mobile). Demo mode uses simulated data.

## License

[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). Commercial use requires permission; contact [dev@powersync.cc](mailto:dev@powersync.cc).

## Support

[PowerSync Discord](https://discord.gg/eaWDWxEWE3). For a report, include the loaded version, exact plan/connection route, event time with timezone and the relevant timestamped evidence. Keep credentials private.
