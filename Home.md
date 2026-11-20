<p align="center"><img src="images/logo-circle.png" alt="PowerSync" width="160"/></p>

# PowerSync Wiki

Set up and run PowerSync on your Home Assistant server. For the hosted product and its account setup, use the [PowerSync Cloud guide](https://powersync.cc/guide/).

## Getting Started

1. Check your battery connection and electricity plan before setup. [Battery directory](Battery-System-Setup) · [Electricity providers](Electricity-Providers)
2. Install through HACS and verify the site readings in Home Assistant. [Installation](Installation)
3. Review the settings and a fresh plan before letting PowerSync dispatch your battery. [HA optimiser access](HA-Optimiser-Access) · [Optimization settings](Optimization-Settings)

## Configure an existing installation

Use the [configuration index](Configuration) to find your battery, pricing, optimizer, EV and Advanced settings.

## Supported Battery Systems

Check the [battery directory](Battery-System-Setup) for your model and the [connection-method guide](Connection-Methods) to see what PowerSync can monitor or control with each route.

## Features

| I want to | Guide |
| --- | --- |
| Plan when the battery charges and exports | [Smart Optimization](Smart-Optimization) |
| Schedule EV charging or stay within site limits | [EV charging](EV-Smart-Charging) · [EV load management](EV-Load-Management) |
| Set up solar generation and weather forecasts | [Weather and solar forecasts](Weather-and-Solar-Forecasts) |
| Limit solar output or control a separate inverter | [Curtailment](Curtailment) · [AC inverter curtailment](AC-Inverter-Curtailment) |
| Monitor my network export envelope | [Network export limits](Network-Export-Limits) |

## Automation & Controls

Find the right control for manual operation, Home Assistant automations or PowerSync conditions and actions. [Controls and automations](Controls-and-Automations)

## Reference

[Dashboard](Dashboard-Setup) · [Sensors](Sensors) · [Services](Services-Reference) · [Technical optimizer reference](Optimization-Technical-Reference)

## Mobile App

Connect the iOS or Android app to your Home Assistant server to view live data and use supported controls. [PowerSync Mobile](Mobile-App)

## Support

Start with the [troubleshooting guide](Troubleshooting) or check [configuration limitations](Known-Limitations). In a [PowerSync Discord](https://discord.gg/eaWDWxEWE3) ticket, include your loaded PowerSync version, battery connection, tariff, event time and timezone. Share relevant diagnostics privately and keep credentials out of logs and messages. [Ongoing HA diagnostics](Ongoing-HA-Diagnostics)

## License

Commercial use requires permission. [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) · [Contact PowerSync](mailto:dev@powersync.cc)
