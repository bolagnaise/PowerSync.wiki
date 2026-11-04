# Octopus Energy (UK)

[All providers](Electricity-Providers) · [Tariff periods](Tariffs-and-Time-Periods) · [Configuration index](Configuration)

Choose this provider during initial setup, or open **Settings > Devices & Services > PowerSync > Configure > Electricity pricing & provider** to change its settings. Use the written plan for your site and account; examples are not a substitute for your contract.

Use published Octopus electricity schedules and BottlecapDave's account-specific rate adjustments in PowerSync.

### Supported Products

| Product | Description |
|---------|-------------|
| **Agile Octopus** | Dynamic half-hourly pricing based on wholesale rates |
| **Octopus Go** | EV tariff with overnight rates from the active agreement |
| **Intelligent Octopus Go** | Smart EV tariff with dispatch-aware household rates |
| **Octopus Flux** | Solar/battery optimized import/export tariff |
| **Intelligent Octopus Flux** | Smart battery optimized tariff |
| **Octopus Tracker** | Daily wholesale price tracking |

### Features
- Half-hourly pricing
- Automatic tariff refresh for PowerSync display and optimization. Tesla sites can upload the TOU schedule to the Powerwall; Modbus systems use the tariff data inside PowerSync
- Regional pricing via GSP (Grid Supply Point) selection
- Negative price handling
- Export rates: use the selected actual export meter when available; unknown export prices do not create assumed revenue
- **BottlecapDave integration bridge (v2.4.1+):** When [HomeAssistant-OctopusEnergy](https://github.com/BottlecapDave/HomeAssistant-OctopusEnergy) is installed, PowerSync reads rates directly from it — avoiding double API calls and getting your actual export tariff automatically
- **Power Down / Saving Sessions auto-join:** Uses BottlecapDave's current or legacy join action when enabled. The retired direct Saving Sessions API is not used to claim a successful join.
- Saving Session sensors expose whether an event is active, the next known session, and the converted reward rate.

### Live rates and source selection

PowerSync listens to BottlecapDave rate events and entity/attribute changes during a half-hour. Intelligent Go rate revisions trigger a fresh guarded optimization and enabled tariff upload, including a second correction with unchanged interval timestamps. The half-hour sync remains a fallback; Octopus and upstream polling latency still apply.

Choose **BottlecapDave import meter** and **BottlecapDave export meter** in the Octopus settings when several meters are available. The selected source's actual agreement overrides the product preset, including published Cosy, Snug, Tracker and other interval schedules. Replaced meters and expired agreements are excluded. An unavailable export price is unknown, with no assumed export payment in optimization or live export price for curtailment. Select **Published tariff API (no Intelligent dispatches)** for the direct tariff path, or **No export tariff (unknown)** to clear the export selection.

The **Octopus source status** sensor exposes the selected binding, original/effective prices, adjustment/cap flags, upstream timestamps, dispatches, Power Up/Down events and related account entities. Available gas, standing-charge, consumption/cost, Home Mini/Home Pro, target and reward values retain their source timestamps and units. Delayed meter history is not live inverter telemetry or a reconciled bill.

A planned Intelligent dispatch does not prove the vehicle is charging. Rate adjustments follow BottlecapDave's configured planned/started policy, and provider limitations or manual-refresh settings still matter. PowerSync keeps billing periods separate from actual charging times and does not take over an Octopus-managed EV. A cheap rate causes reconsideration of the allowed action; SOC, grid-charge, force-mode and monitoring guards still apply. Intelligent Flux retains Octopus battery ownership and is monitoring only, including tariff uploads.

### Power Down and Power Up

The current Power Down join action is supported alongside legacy Saving Sessions. Legacy entity references resolve to the same account's Power Down entity when available. Auto-join is opt-in and remains pending until joined state is reported. Missing reward amounts do not create an assumed payment.

Power Up/Free Electricity events are visible as account evidence. Baseline-dependent credits do not replace the retail import price with zero. The REST fallback supplies published base tariffs; it cannot discover personal Intelligent charging adjustments.

### Configuration
1. Select **Octopus Energy (UK)** as your electricity provider
2. Choose your **product** (Agile, Go, Intelligent Go, Flux, Tracker)
3. Select your **GSP region** (A-P) — find this on your Octopus bill
4. (Optional) Configure Saving Sessions — choose Direct or Entity (Dave's integration) as source

### Saving Sessions

Saving Sessions can be configured after the main Octopus tariff under **Configure > Electricity pricing & provider > Octopus Saving Sessions**.

| Source | Required Details | Notes |
|--------|------------------|-------|
| Direct API | Octopus API key and account number | Retains supported direct event discovery; use BottlecapDave for current Power Down participation |
| Entity source | BottlecapDave/HomeAssistant-OctopusEnergy saving-session entity | Use this when that integration already tracks your sessions |

When enabled, PowerSync creates Saving Session sensors and treats joined saving-session windows as allowed export opportunities for Smart Optimization. Auto-join is optional. Reward rates are converted from Octopoints using the configured Octopoints-per-penny value.

### GSP Regions

| Code | Region |
|------|--------|
| A | Eastern England |
| B | East Midlands |
| C | London |
| D | Merseyside and North Wales |
| E | Midlands |
| F | North Eastern |
| G | North Western |
| H | Southern |
| J | South Eastern |
| K | South Wales |
| L | South Western |
| M | Yorkshire |
| N | South Scotland |
| P | North Scotland |

## Verify and save

Check the current import/export price and tariff schedule for the selected site and local time. On a menu-entered edit, saving provider settings can finish the flow directly; specialist settings remain under **Advanced settings**. Token/account success, an imported schedule and a hardware command are different outcomes. If rates or the site are wrong, reopen pricing rather than changing battery connection settings.

## Field reference

The tables use the current form labels and help text. They list the conditional field union: a field can be hidden for a different battery, provider, route or available integration. The instructions above explain those conditions. Existing saved/discovered values take precedence over fresh fallbacks. Rate units follow the provider; check the displayed currency/energy unit.

### Octopus Energy tariff — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Octopus product | Agile = half-hourly dynamic. Go/Intelligent Go = cheap overnight EV rates. Flux/Intelligent Flux = solar+battery optimised. Tracker = daily wholesale. | Fallback agile |
| GSP region | Your Grid Supply Point region (single letter A-P). Check your Octopus bill or account dashboard. | Fallback C |
| BottlecapDave import meter | Bind this household import source; its live tariff overrides the product fallback. | Select explicitly when several are available |
| BottlecapDave export meter | Bind the same account/property export source. | Unknown prices have no assumed export revenue |

### Octopus Energy settings — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Octopus product | Agile = half-hourly dynamic. Go/Intelligent Go = cheap overnight EV rates. Flux/Intelligent Flux = solar+battery optimised. Tracker = daily wholesale. | Saved/detected value or the form’s shown fallback |
| GSP region | Your Grid Supply Point region (single letter A-P). Check your Octopus bill or account dashboard. | Saved/detected value or the form’s shown fallback |
| Enable automatic TOU sync | Automatically upload TOU tariff schedules to your battery based on current prices. | Saved/detected value or the form’s shown fallback |
| Stop export below threshold | Stop battery from exporting when export earnings drop below the configured threshold. | Saved/detected value or the form’s shown fallback |

### Saving sessions settings — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Enable saving sessions | Enable automatic battery export during Octopus Saving Sessions. | Saved/detected value or the form’s shown fallback |
| Data source | Direct uses the Octopus GraphQL API (requires API key). Entity reads from Bottlecap Dave's Octopus integration. | Saved/detected value or the form’s shown fallback |
| Octopus API key | Your Octopus API key from the developer dashboard (not the same as your public tariff API key). | Saved/detected value or the form’s shown fallback |
| Account number | Your Octopus account number (e.g. A-12345678). | Saved/detected value or the form’s shown fallback |
| Bottlecap Dave entity ID | Entity ID of the Bottlecap Dave saving sessions event entity (e.g. event.octopus_energy_saving_sessions). | Saved/detected value or the form’s shown fallback |
| Auto-join available sessions | Automatically join available saving sessions. Works through the selected source; joined state is verified after the action. | Saved/detected value or the form’s shown fallback |
