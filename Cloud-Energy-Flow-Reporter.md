# PowerSync Cloud energy-flow reporter

This optional feature sends selected site readings from Home Assistant to PowerSync Cloud about every 30 seconds. It can supply readings for Cloud charge-on-solar decisions at sites without a Tesla energy site. [PowerSync Cloud guide](https://powersync.cc/guide/)

## Enable reporting

Your Cloud account needs access to the opt-in reporter beta. Home Assistant also needs an active Tesla sign-in through the PowerSync provider for the reporter to authenticate. Connecting a different Tesla provider or saving the reporting toggle alone leaves those requirements unmet.

Open **Configure > Advanced settings > PowerSync Cloud energy-flow reporter**. Enable **Report energy flow to PowerSync Cloud** and select the grid sensor. Add any optional live sensors you want to share. After saving, check Home Assistant's readings and sign conventions. If delivery fails, check the PowerSync log for unavailable readings, sign-in or account eligibility. Disable the reporting toggle to stop sharing.

## Field reference

### PowerSync Cloud energy-flow reporter — existing installation

| Field | What to select |
| --- | --- |
| **Report energy flow to PowerSync Cloud** | Sends the configured live readings when enabled. |
| **Grid power sensor** | Required. Select site power with positive import and negative export. |
| **Solar power sensor** | Optional live solar generation. |
| **Battery power sensor** | Optional live battery power with positive discharge and negative charge. |
| **Battery level (SoC) sensor** | Optional battery percentage from 0 to 100. |
| **Home load sensor** | Optional live household consumption. |
| **Invert grid sign** | Enable when the selected grid sensor reports positive export and negative import. |

Choose live power readings for power fields. Forecast and cumulative-energy sensors use different values.
