<p align="center">
  <img src="images/logo-circle.png" alt="PowerSync" width="160"/>
</p>

# PowerSync Wiki

Welcome to the PowerSync wiki. This is the detailed reference for setting up and configuring PowerSync.

## Getting Started

- [Installation](Installation)
- [HA optimiser access and subscriptions](HA-Optimiser-Access)
- [Electricity Providers](Electricity-Providers)
- [Battery System Setup](Battery-System-Setup)

## Supported Battery Systems

| System | Connection |
|--------|-----------|
| **Tesla Powerwall** | PowerSync.cc, Fleet API, or Teslemetry |
| **Sigenergy** | Cloud API + local Modbus TCP |
| **Sungrow SH-series** | Local Modbus TCP |
| **FoxESS** (H1, H3, H3-Pro, H3 Smart, KH + OEM rebrands) | Modbus TCP or RS485 |
| **GoodWe hybrid** (ET/EH/BT/BH/ES/EM/BP) | UDP or TCP (local), or Modbus TCP gateway via EMS mode |
| **AlphaESS** (SMILE/Storion) | Local Modbus TCP + optional Cloud API |
| **ESY Sunhome** (HM series) | Via ESY Sunhome companion integration (HACS) |
| **Solax Hybrid** (X1/X3 Gen4–Gen6, AC Retro-Fit) | Via Solax Modbus companion integration (HACS) |
| **SAJ H2 / HS2** | Via SAJ H2 Modbus companion integration (HACS) |
| **Fronius Reserva** | Via Fronius Modbus companion integration (HACS) |
| **Neovolt / Bytewatt** | Via Neovolt Modbus companion integration (HACS) |
| **SolarEdge Home Battery / inverter curtailment** | SolarEdge HA entities for telemetry and battery dispatch; local Modbus TCP or SolarEdge Modbus entity fallback for curtailment |
| **Anker Solix** | Direct X1 Modbus TCP, official local Anker HA integration, or unofficial cloud HA bridge |
| **Custom / external controller** | Existing Home Assistant entities for battery SOC, battery power, grid power, solar power, and home load |

See [Battery System Setup](Battery-System-Setup) for connection guides and capability details.

## Features

- [Smart Optimization](Smart-Optimization)
- [Amber Forecast Confidence](Amber-Forecast-Confidence)
- [EV Smart Charging](EV-Smart-Charging)
- [Advanced Features](Advanced-Features)
- [AC-Coupled Inverter Curtailment](AC-Inverter-Curtailment)

## Reference

- [Sensors](Sensors)
- [Services Reference](Services-Reference)
- [Dashboard Setup](Dashboard-Setup)
- [Troubleshooting](Troubleshooting)

## Automation & Controls

PowerSync exposes Home Assistant services for force charge/discharge, Hold SOC, backup reserve, Tesla off-grid/reconnect, AC inverter curtailment, and battery-health sync. It also creates control entities for common actions, including duration selectors, power targets, optimizer enable/disable, monitoring mode, auto-update, Away Mode, Profit Max mode, spread import/export controls, Tesla grid charging/export controls, and Powerwall local pairing/off-grid controls where supported.

The mobile app also includes PowerSync automation actions for optimizer toggles, AEMO spike handling, EV charging, and grid-status workflows.

## Mobile App

Remote monitoring and control via iOS and Android.

**iOS:** [Join TestFlight](https://testflight.apple.com/join/FhnUtSFy) | **Android:** [Google Play](https://play.google.com/store/apps/details?id=com.powersync.mobile)

New to PowerSync? Try **Demo Mode** in the mobile app to explore the interface with simulated data — no Home Assistant connection required.

<p align="center">
  <img src="images/app-hero.png" alt="Dashboard — live energy flow" width="200"/>
  <img src="images/app-optimization.png" alt="Smart Optimization summary" width="200"/>
  <img src="images/app-action-plan.png" alt="24-hour action plan" width="200"/>
</p>

## License

PowerSync is licensed under the [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) license. You are free to use, modify, and distribute the software for any noncommercial purpose. Commercial use requires separate permission from the author. To enquire about a commercial licence, contact [dev@powersync.cc](mailto:dev@powersync.cc).

## Support

- **Discord:** https://discord.gg/eaWDWxEWE3 — bug reports, feature requests, and support
