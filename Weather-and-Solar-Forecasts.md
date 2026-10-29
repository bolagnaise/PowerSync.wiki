# Weather and solar forecasts

Open **Configure > Advanced settings > Weather & solar forecast**. Forecasts are separate from provider credentials and real tariff prices. For sites with solar, Smart Optimization uses a usable solar forecast alongside household-load history and electricity prices. Battery-only sites can explicitly confirm that no solar is installed.

Choose **Solar forecast provider** and any requested supported integration/source. PowerSync can use supported Solcast, Open-Meteo Solar Forecast or Volcast integrations; the direct Solcast key/resource fields provide a separate fallback path. Select the appropriate Solcast estimate when used. Missing or disabled source entities must be resolved in the source integration; choosing a provider name is not proof that a valid forecast was loaded.

**Home Assistant weather entity**, weather location and **OpenWeatherMap API key** are optional weather inputs for the features that use them. A weather entity is not a substitute for solar production forecasts. Leave optional entity fields unselected to clear them; an empty string is not an entity ID.

For sites with multiple arrays, check the combined forecast covers all intended PV and does not double-count the same source. The [GoodWe whole-site solar sensor](Battery-GoodWe) is live site telemetry, distinct from forecast arrays. Historical household load is configured under **Smart Optimization > Battery & forecast inputs**.

After saving, inspect solar/load forecast sensors and current optimizer status. Check units, timestamps, timezone and plausible daily energy. Missing forecast/history can produce a conservative or unavailable plan; it does not by itself prove a battery command failed.

## Live solar forecast correction

From v2.12.1537, **Live solar forecast correction** is **off by default**, including
after an upgrade. Change it under **Configure > Advanced settings > Weather &
solar forecast**. With it off, a dip in live production does not reduce the
provider forecast used for battery planning. Disabling it clears any retained
live correction.

Enable it to use the previous live-production adjustment. Production below 75%
of forecast can reduce the planning forecast, tapering back to the provider
forecast across the next six hours and recovering gradually as production
improves. This can bring grid charging forward. Reserve limits, Charge By Time
safety allowances, the selected provider estimate and curtailment rules still
apply independently.

The Solar Forecast sensor exposes `solar_nowcast_enabled` and
`solar_nowcast_derate`; a factor of `1.0` means no live reduction. The switch is
available in Home Assistant; the corresponding mobile app update is separate.

## Sites without solar

From v2.12.1450, tick **No solar installed** under **Configure > Advanced settings > Weather & solar forecast**, then save. PowerSync reloads the integration and uses an intentional zero-solar forecast. The missing-solar-forecast warning is suppressed and PowerSync's built-in solar forecast polling is skipped. Household-load forecasting, electricity prices, battery limits and actual telemetry continue to apply. External forecast integrations are not disabled.

Saved provider settings and credentials are retained. Untick the option and save when panels are installed; normal provider lookups and missing/stale forecast warnings resume. Missing forecast data alone never enables this option. Solar forecast learning is skipped while no solar is confirmed.

Mobile build 444 adds the same switch under the **Solar Forecast** section of the weather and solar settings screen when connected to a compatible Home Assistant integration. Save the change to apply it. While ticked, forecast controls are hidden and a neutral **No solar installed** message is shown. In the Home Assistant form, saved forecast fields remain visible but are ignored while this option is ticked.

## Field reference

The tables use the current form labels and help text. They list the conditional field union: a field can be hidden for a different battery, provider, route or available integration. The instructions above explain those conditions. Existing saved/discovered values take precedence over fresh fallbacks. Rate units follow the provider; check the displayed currency/energy unit.

### Weather & solar forecast — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| No solar installed | Explicitly confirm this property has no solar panels; use zero solar without missing-forecast warnings. | Off by default; saved forecast settings are retained |
| Live solar forecast correction | Reduce the planning forecast when live production is much lower than forecast; the adjustment tapers across the next six hours and can bring grid charging forward. | Off by default, including after an upgrade; enable explicitly to retain the previous behavior |
| Weather location | Suburb, city, postcode, or lat,lon coordinates (e.g. 'Melbourne', '3000', '-37.81,144.96'). Leave blank to auto-detect from timezone. | Saved/detected value or the form’s shown fallback |
| OpenWeatherMap API key | Free API key from openweathermap.org for weather-based automations (sunny, cloudy, rain, snow, and storm triggers). Leave blank to disable. | Saved/detected value or the form’s shown fallback |
| Solar forecast provider | Choose which solar forecast provider PowerSync tries first. If the selected provider has no complete usable forecast, PowerSync falls back through its supported providers. | Saved/detected value or the form’s shown fallback |
| Enable Solcast solar forecast | Enable PowerSync's built-in Solcast client, or select the installed Solcast, Open-Meteo Solar Forecast, or Volcast HA integration above. External providers need no API calls from PowerSync. | Saved/detected value or the form’s shown fallback |
| Solcast API key | Only needed if you do NOT have the Solcast HA integration. Get a free key from toolkit.solcast.com.au (10 calls/day on hobbyist tier). | Saved/detected value or the form’s shown fallback |
| Solcast resource ID(s) | Only needed without the Solcast HA integration. For split arrays, enter comma-separated IDs (e.g. abc123,def456). | Saved/detected value or the form’s shown fallback |
| Solcast estimate | Choose which Solcast production estimate PowerSync uses for sensors and optimisation. | Saved/detected value or the form’s shown fallback |
| Home Assistant weather entity | Optional. Used for temperature-aware load forecasting if Home Assistant has a weather entity. Leave blank when using OpenWeatherMap. | Saved/detected value or the form’s shown fallback |
