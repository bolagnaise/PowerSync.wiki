# Electricity Providers

Open **Settings > Devices & Services > PowerSync > Configure > Electricity pricing & provider**. Provider choice controls the price source and account-specific terms; choose your battery connection separately.

| Provider | Reference |
| --- | --- |
| <a id="amber-electric-australia"></a><a id="amber-forecast-type"></a><a id="amber-spike-protection"></a><a id="amber-forecast-confidence-alert"></a><a id="amber-usage-tracking"></a><a id="switching-forecast-type-via-automations"></a>Amber Electric (Australia) | [Amber Electric (Australia)](Provider-Amber) |
| <a id="localvolts-australia"></a>Localvolts (Australia) | [Localvolts (Australia)](Provider-Localvolts) |
| <a id="flow-power--aemo-australia"></a><a id="price-sources"></a><a id="supported-regions"></a><a id="pea-price-efficiency-adjustment"></a><a id="with-network-tariff-recommended"></a><a id="without-network-tariff"></a><a id="twap"></a><a id="export-pricing-happy-hour"></a><a id="network-tariff-configuration"></a><a id="portal-integration-optional"></a><a id="amber-comparison-sensor"></a><a id="configuration-options"></a><a id="sensors"></a><a id="core-sensors"></a><a id="portal-account-sensors-optional"></a>Flow Power / AEMO (Australia) | [Flow Power / AEMO (Australia)](Provider-Flow-Power) |
| <a id="globird--aemo-vpp-australia"></a><a id="globird-four4free"></a><a id="globird-zerohero--super-export"></a><a id="tesla-powerwall-setup"></a>Globird / AEMO VPP (Australia) | [Globird / AEMO VPP (Australia)](Provider-GloBird) |
| <a id="other--custom-tou"></a><a id="tips"></a><a id="ergon-energy-solar-sharer-12f"></a>Other / Custom TOU | [Other / Custom TOU](Provider-Custom-TOU) |
| <a id="new-zealand-tou"></a><a id="supported-retailers"></a><a id="tou-periods"></a><a id="distribution-zones"></a>New Zealand TOU | [New Zealand TOU](Provider-New-Zealand) |
| <a id="how-it-works"></a><a id="notes"></a><a id="how-it-works-1"></a><a id="notes-1"></a><a id="epex-day-ahead-europe"></a><a id="supported-bidding-zones"></a><a id="how-it-works-2"></a><a id="notes-2"></a>EPEX Day-Ahead (Europe) | [EPEX Day-Ahead (Europe)](Provider-EPEX) |
| <a id="configuration"></a><a id="configuration-1"></a><a id="configuration-2"></a><a id="configuration-3"></a><a id="octopus-energy-uk"></a><a id="supported-products"></a><a id="features"></a><a id="configuration-4"></a><a id="saving-sessions"></a><a id="gsp-regions"></a>Octopus Energy (UK) | [Octopus Energy (UK)](Provider-Octopus) |
| AGL Battery Rewards | [AGL Battery Rewards](Provider-AGL) |
| CovaU SolarMax | [CovaU SolarMax](Provider-CovaU) |
| AEMO VPP | [AEMO VPP](Provider-AEMO-VPP) |

Enter manual rates using [Tariffs and time periods](Tariffs-and-Time-Periods). Configure forecasts under [Advanced settings](Advanced-Features), not in the provider account login. Display currency does not convert prices; see [General settings](General-Settings).


## Related references

| Reference | Use |
| --- | --- |
| <a id="supported-providers"></a>[Configuration](Configuration) | Earlier detailed links lead to this reference. |
| <a id="weather-and-solar-forecast-dependencies"></a>[Weather and Solar Forecasts](Weather-and-Solar-Forecasts) | Earlier detailed links lead to this reference. |

## Field reference

The tables use the current form labels and help text. They list the conditional field union: a field can be hidden for a different battery, provider, route or available integration. The instructions above explain those conditions. Existing saved/discovered values take precedence over fresh fallbacks. Rate units follow the provider; check the displayed currency/energy unit.

### Electricity pricing — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Electricity provider | If your retailer is not listed, choose Other / Custom TOU to enter rates manually. | Saved/detected value or the form’s shown fallback |
