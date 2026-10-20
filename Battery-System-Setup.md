# Battery System Setup

Choose your battery below, then select the appropriate connection method. Shared pricing and optimizer features are configured independently of the battery brand.

| Battery system | Connection reference |
| --- | --- |
| <a id="tesla-powerwall"></a><a id="option-1-powersync-recommended--free"></a><a id="option-2-tesla-fleet-api-free"></a><a id="option-3-teslemetry-4month"></a><a id="negative-prices-in-tesla-tariff-sync"></a><a id="powerwall-local-control-pairing"></a>Tesla Powerwall | [Connection choices, requirements and verification](Battery-Tesla-Powerwall) |
| <a id="force-chargedischarge-v250"></a><a id="sigenergy"></a><a id="connection-requirements"></a><a id="getting-cloud-api-credentials"></a><a id="force-chargedischarge-v250-1"></a><a id="sigenergy-configuration"></a>Sigenergy | [Connection choices, requirements and verification](Battery-Sigenergy) |
| <a id="sungrow-sh-series"></a><a id="ihomemanager--winet-s-telemetry-only-connection"></a><a id="dual-inverter-setup-optional"></a>Sungrow SH-series | [Connection choices, requirements and verification](Battery-Sungrow) |
| <a id="foxess"></a><a id="h3-smart-setup"></a><a id="foxess-cloud-optional"></a><a id="work-modes"></a>FoxESS | [Connection choices, requirements and verification](Battery-FoxESS) |
| <a id="connection-options"></a><a id="goodwe"></a><a id="connection-options-1"></a><a id="goodwe-setup"></a><a id="whole-site-solar-for-ac-coupled-arrays"></a><a id="modbus-tcp-gateway-setup"></a><a id="operation-modes"></a><a id="backup-reserve"></a>GoodWe | [Connection choices, requirements and verification](Battery-GoodWe) |
| <a id="connection-settings"></a><a id="alphaess"></a><a id="dc-curtailment-firmware-requirement"></a><a id="connection-settings-1"></a><a id="alphaess-configuration"></a><a id="troubleshooting-curtailment-enabled-but-export-continues"></a>AlphaESS | [Connection choices, requirements and verification](AlphaESS) |
| <a id="esy-sunhome"></a><a id="esy-sunhome-setup"></a><a id="extra-sensors"></a><a id="reconfiguring-the-esy-entry"></a>ESY Sunhome | [Connection choices, requirements and verification](Battery-ESY-Sunhome) |
| <a id="solax-hybrid-battery-system"></a>Solax Hybrid (Battery System) | [Connection choices, requirements and verification](Battery-Solax) |
| <a id="supported-models"></a><a id="supported-models-1"></a><a id="supported-models-2"></a><a id="supported-models-3"></a><a id="supported-models-4"></a><a id="saj-h2--hs2"></a><a id="supported-models-5"></a><a id="saj-h2-setup"></a><a id="battery-capacity"></a>SAJ H2 / HS2 | [Connection choices, requirements and verification](Battery-SAJ) |
| <a id="entities-used"></a><a id="reconfiguring"></a><a id="status"></a><a id="status-1"></a><a id="status-2"></a><a id="how-control-works"></a><a id="status-3"></a><a id="fronius-reserva"></a><a id="entities-used-1"></a><a id="how-control-works-1"></a><a id="reconfiguring-1"></a><a id="status-4"></a>Fronius Reserva | [Connection choices, requirements and verification](Battery-Fronius) |
| <a id="neovolt--bytewatt"></a><a id="required-entities"></a><a id="independent-stacks-without-bms-coordination"></a>Neovolt / Bytewatt | [Connection choices, requirements and verification](Battery-Neovolt) |
| <a id="features"></a><a id="features-1"></a><a id="features-2"></a><a id="prerequisites"></a><a id="features-3"></a><a id="setup"></a><a id="prerequisites-1"></a><a id="features-4"></a><a id="prerequisites-2"></a><a id="features-5"></a><a id="known-limitations"></a><a id="prerequisites-3"></a><a id="features-6"></a><a id="known-limitations-1"></a><a id="prerequisites-4"></a><a id="features-7"></a><a id="setup-1"></a><a id="known-limitations-2"></a><a id="prerequisites-5"></a><a id="features-8"></a><a id="setup-2"></a><a id="known-limitations-3"></a><a id="solaredge-home-battery--inverter-curtailment"></a><a id="prerequisites-6"></a><a id="features-9"></a><a id="setup-3"></a><a id="known-limitations-4"></a><a id="sungrow-with-globird-vpp"></a>SolarEdge Home Battery / inverter curtailment | [Connection choices, requirements and verification](Battery-SolarEdge) |
| <a id="anker-solix"></a><a id="path-1-direct-x1-modbus"></a><a id="path-2-official-anker-local-ha-integration"></a><a id="path-3-unofficial-cloud-ha-integration"></a><a id="control-capability-matrix"></a>Anker Solix | [Connection choices, requirements and verification](Battery-Anker-Solix) |
| <a id="custom--external-controller"></a><a id="behaviour"></a>Custom / External Controller | [Connection choices, requirements and verification](Battery-Custom-Controller) |

Read [Connection methods and sensors](Connection-Methods) before choosing direct control, companion entities or monitoring only. Use the [Configuration index](Configuration) to find existing-install settings, [Tariffs and time periods](Tariffs-and-Time-Periods) for prices, and [Smart Optimization](Smart-Optimization) for planning.


## Related references

| Reference | Use |
| --- | --- |
| <a id="at-a-glance"></a>[Configuration](Configuration) | Earlier detailed links lead to this reference. |
| <a id="solax-ac-coupled-inverter-curtailment"></a>[AC Inverter Curtailment](AC-Inverter-Curtailment) | Earlier detailed links lead to this reference. |

## Field reference

The tables use the current form labels and help text. They list the conditional field union: a field can be hidden for a different battery, provider, route or available integration. The instructions above explain those conditions. Existing saved/discovered values take precedence over fresh fallbacks. Rate units follow the provider; check the displayed currency/energy unit.

### Battery system — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Battery system | If you have multiple battery brands, choose the primary system that PowerSync should control. | Fallback tesla |

### Battery / control method — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Battery / control method | Choose the primary battery, inverter, or external controller PowerSync should use. | Saved/detected value or the form’s shown fallback |

## Amber Smart Shift

Choose **Amber Smart Shift — native cloud battery control** and the **PowerSync native Amber Smart Shift** profile. See [native Amber battery setup and operation](Amber-Smart-Shift).
