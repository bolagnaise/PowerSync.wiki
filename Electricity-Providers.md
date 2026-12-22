# Electricity Providers

Open **Settings > Devices & Services > PowerSync > Configure > Electricity pricing & provider**. Provider choice controls the price source and account-specific terms; choose your battery connection separately.

| Provider | Pricing source or plan |
| --- | --- |
| <a id="amber-electric-australia"></a><a id="amber-forecast-type"></a><a id="amber-spike-protection"></a><a id="amber-forecast-confidence-alert"></a><a id="amber-usage-tracking"></a><a id="switching-forecast-type-via-automations"></a>Amber Electric (Australia) | [Amber account and wholesale forecasts](Provider-Amber) |
| <a id="localvolts-australia"></a>Localvolts (Australia) | [Localvolts account and 5-minute rates](Provider-Localvolts) |
| <a id="flow-power--aemo-australia"></a><a id="price-sources"></a><a id="supported-regions"></a><a id="pea-price-efficiency-adjustment"></a><a id="with-network-tariff-recommended"></a><a id="without-network-tariff"></a><a id="twap"></a><a id="export-pricing-happy-hour"></a><a id="network-tariff-configuration"></a><a id="portal-integration-optional"></a><a id="amber-comparison-sensor"></a><a id="configuration-options"></a><a id="sensors"></a><a id="core-sensors"></a><a id="portal-account-sensors-optional"></a>Flow Power / AEMO (Australia) | [AEMO wholesale or Amber data, network adjustments and export windows](Provider-Flow-Power) |
| <a id="globird--aemo-vpp-australia"></a><a id="globird-four4free"></a><a id="globird-zerohero--super-export"></a><a id="tesla-powerwall-setup"></a>Globird / AEMO VPP (Australia) | [FOUR4FREE, ZEROHERO and account-specific tariffs](Provider-GloBird) |
| <a id="other--custom-tou"></a><a id="tips"></a><a id="ergon-energy-solar-sharer-12f"></a>Other / Custom TOU | [Manually entered flat or time-of-use rates](Provider-Custom-TOU) |
| <a id="new-zealand-tou"></a><a id="supported-retailers"></a><a id="tou-periods"></a><a id="distribution-zones"></a>New Zealand TOU | [New Zealand retailer templates and manual rates](Provider-New-Zealand) |
| <a id="how-it-works"></a><a id="notes"></a><a id="how-it-works-1"></a><a id="notes-1"></a><a id="epex-day-ahead-europe"></a><a id="supported-bidding-zones"></a><a id="how-it-works-2"></a><a id="notes-2"></a>EPEX Day-Ahead (Europe) | [European day-ahead prices by bidding zone](Provider-EPEX) |
| <a id="configuration"></a><a id="configuration-1"></a><a id="configuration-2"></a><a id="configuration-3"></a><a id="octopus-energy-uk"></a><a id="supported-products"></a><a id="features"></a><a id="configuration-4"></a><a id="saving-sessions"></a><a id="gsp-regions"></a>Octopus Energy (UK) | [UK published rates or Octopus Home Assistant entities](Provider-Octopus) |
| AGL Battery Rewards | [Manual import rates or an Ausgrid seasonal template](Provider-AGL) |
| CovaU SolarMax | [SolarMax tariff and metered allowances](Provider-CovaU) |
| AEMO VPP | [Australian tariffs with NEM spike response](Provider-AEMO-VPP) |
| Tesla Electric (Australia) | [Dynamic Plan rates with exports at 90% of the AEMO price; prices and monitoring only](Provider-Tesla-Electric) |

## Verify the price source

1. Match the tariff, account and meter to the same site as the battery. For manual plans, use the written rates and local times in the [tariff editor](Tariffs-and-Time-Periods).
2. After saving, check the current import/export prices and upcoming boundaries in the tariff schedule. If the provider uses a hardware-stored tariff, follow its reload instructions.
3. If a tariff is sent to the battery, check which one the device received. A tariff update and an actual charge or discharge are separate checks.

## Related references

- <a id="supported-providers"></a> [Find options by Home Assistant menu](Configuration).
- <a id="weather-and-solar-forecast-dependencies"></a> [Configure weather and solar forecasts](Weather-and-Solar-Forecasts).
- [Set display currency](General-Settings). Changing display currency leaves source prices unchanged.

## Field reference

### Electricity pricing — existing installation

| Field | Meaning / input |
| --- | --- |
| Electricity provider | Choose your current provider or choose Other / Custom TOU to enter rates manually. |
