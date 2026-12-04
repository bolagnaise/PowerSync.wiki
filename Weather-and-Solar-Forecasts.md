# Weather and solar forecasts

Open **Configure > Advanced settings > Weather & solar forecast**. Forecasts are separate from provider credentials and real tariff prices. For sites with solar, Smart Optimization uses a usable solar forecast alongside household-load history and electricity prices. Battery-only sites can explicitly confirm that no solar is installed.

Choose **Solar forecast provider** and any requested supported integration/source. PowerSync can use supported Solcast, Open-Meteo Solar Forecast or Volcast integrations; the direct Solcast key/resource fields provide a separate fallback path. Select the appropriate Solcast estimate when used. Missing or disabled source entities must be resolved in the source integration; choosing a provider name is not proof that a valid forecast was loaded.

**Home Assistant weather entity**, weather location and **OpenWeatherMap API key** are optional weather inputs for the features that use them. A weather entity is not a substitute for solar production forecasts. Leave optional entity fields unselected to clear them; an empty string is not an entity ID.

For sites with multiple arrays, check the combined forecast covers all intended PV and does not double-count the same source. The [GoodWe whole-site solar sensor](Battery-GoodWe) is live site telemetry, distinct from forecast arrays. Historical household load is configured under **Smart Optimization > Battery & forecast inputs**.

After saving, inspect solar/load forecast sensors and current optimizer status. Check units, timestamps, timezone and plausible daily energy. Missing forecast/history can produce a conservative or unavailable plan; it does not by itself prove a battery command failed.

## Live solar forecast correction

**Live solar forecast correction** is off by default. Change it under **Configure > Advanced settings > Weather &
solar forecast**. With it off, a dip in live production does not reduce the
provider forecast used for battery planning. Disabling it clears any retained
live correction.

Enable it to adjust the planning forecast based on recent measured solar production. Production below 75%
of forecast can reduce the planning forecast, tapering back to the provider
forecast across the next six hours and recovering gradually as production
improves. This can bring grid charging forward. Reserve limits, Charge By Time
safety allowances, the selected provider estimate and curtailment rules still
apply independently.

The Solar Forecast sensor exposes `solar_nowcast_enabled` and
`solar_nowcast_derate`; a factor of `1.0` means no live reduction. Use the Home Assistant options form to change this setting.

## Sites without solar

Tick **No solar installed** under **Configure > Advanced settings > Weather & solar forecast**, then save. PowerSync reloads the integration and uses an intentional zero-solar forecast. The missing-solar-forecast warning is suppressed and PowerSync's built-in solar forecast polling is skipped. Household-load forecasting, electricity prices, battery limits and actual telemetry continue to apply. External forecast integrations are not disabled.

Saved provider settings and credentials are retained. Untick the option and save when panels are installed; normal provider lookups and missing/stale forecast warnings resume. Missing forecast data alone never enables this option. Solar forecast learning is skipped while no solar is confirmed.

In PowerSync Mobile, use **No solar installed** under **Solar** in the weather and solar forecast settings for your HA installation (under **Solar Forecast** before app version 1.0.21). Save the change to apply it. While ticked, forecast controls are hidden and a neutral **No solar installed** message is shown. In the Home Assistant form, saved forecast fields remain visible but are ignored while this option is ticked.

## Automatic Solcast quota fallback

To use Open-Meteo as a backup, install **Open-Meteo Solar Forecast** in Home Assistant, configure your PV arrays and leave **Solar forecast provider** set to **Solcast**. Use the solar integration for production forecasts and a weather entity for local conditions.

When Solcast reports that its daily quota is exhausted, PowerSync uses a usable Open-Meteo forecast on the next read or optimization cycle, even if Solcast has cached data. It returns to Solcast when the quota resets at **00:00 UTC**. PowerSync reads the integrations' saved values without spending extra calls to check the quota.

Check `forecast_status` on the LP solar forecast sensor for the preferred provider, active provider, fallback reason and quota status. If Open-Meteo lacks usable coverage, PowerSync keeps any usable Solcast cache. A missing-forecast status means neither source supplied a usable forecast.

## Sharing a Solcast quota through a proxy

A Solcast hobbyist account allows only about 10 API calls a day, which is
usually only enough for one app. To share one account between PowerSync, the
Solcast Solar integration and other apps without extra Solcast accounts, run a
Solcast-compatible caching proxy, such as the
[Solcast Cloudflare proxy](https://github.com/autoSteve/solcast-cloudflare-proxy).
It runs free as a Cloudflare Worker, or locally in Docker. The proxy makes the
Solcast calls on its own schedule, and every app reads its cached forecasts.

There are two ways to use a proxy with PowerSync:

- **You use the Solcast Solar integration (v4.7.0 or later):** point that
  integration at the proxy using its advanced options. PowerSync reads the
  integration's sensors as before. Nothing changes in PowerSync.
- **You use PowerSync's built-in Solcast client:** enter the proxy address in
  **Solcast API URL (optional proxy)**, for example
  `https://solcast-proxy.example.workers.dev`, and keep the same Solcast API key
  and resource ID(s) the proxy uses. Save to reload PowerSync.

With a proxy, PowerSync:

- asks the proxy for the key's rooftop sites once when it starts, which also
  tells the proxy to collect forecasts for them;
- reads the cached forecast shortly after each collection in the proxy's
  schedule, and checks at least hourly. It does not count Solcast API calls
  itself, because only the proxy calls Solcast;
- follows the proxy's retry timing when a collection fails, and keeps using the
  last forecast meanwhile. When the proxy reports that the day's quota is used
  up, the [automatic quota fallback](#automatic-solcast-quota-fallback) applies
  as it does for a direct connection.

Leave **Verify the proxy's SSL certificate** on unless your self-hosted proxy
uses a self-signed certificate (the Docker version does by default). Calls to
Solcast itself are always verified.

If the address does not identify as a proxy (it does not send the
`x-solcast-proxy` header), PowerSync treats it as a plain Solcast endpoint and
keeps its own daily limit of 10 calls. Leave the field blank to call Solcast
directly. If the proxy rejects the key, PowerSync shows the error in the app
and keeps the last forecast; use the key the proxy is configured for.

PowerSync Mobile 1.0.21 and later can set the proxy address and show the
proxy, its next collection, the last successful collection and any proxy
problem in the weather and solar forecast settings for your HA installation.
This needs PowerSync for Home Assistant v2.12.1982 or later.

## Field reference

The source and installed integrations determine which fields appear.

### Weather & solar forecast — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| No solar installed | Explicitly confirm this property has no solar panels; use zero solar without missing-forecast warnings. | Off by default; saved forecast settings are retained |
| Live solar forecast correction | Reduce the planning forecast when live production is much lower than forecast; the adjustment tapers across the next six hours and can bring grid charging forward. | Off by default |
| Weather location | Suburb, city, postcode, or lat,lon coordinates (e.g. 'Melbourne', '3000', '-37.81,144.96'). Leave blank to auto-detect from timezone. | Saved/detected value or the form’s shown fallback |
| OpenWeatherMap API key | API key from openweathermap.org for weather-based automations (sunny, cloudy, rain, snow, and storm triggers). Leave blank to disable. | Saved/detected value or the form’s shown fallback |
| Solar forecast provider | Choose which solar forecast provider PowerSync tries first. If the selected provider has no complete usable forecast, PowerSync falls back through its supported providers. | Saved/detected value or the form’s shown fallback |
| Enable Solcast solar forecast | Enable PowerSync's built-in Solcast client, or select the installed Solcast, Open-Meteo Solar Forecast, or Volcast HA integration above. External providers need no API calls from PowerSync. | Saved/detected value or the form’s shown fallback |
| Solcast API key | Only needed if you do NOT have the Solcast HA integration. Check your account quota at toolkit.solcast.com.au. When using a proxy, enter the same key the proxy uses. | Saved/detected value or the form’s shown fallback |
| Solcast resource ID(s) | Only needed without the Solcast HA integration. For split arrays, enter comma-separated IDs (e.g. abc123,def456). | Saved/detected value or the form’s shown fallback |
| Solcast estimate | Choose which Solcast production estimate PowerSync uses for sensors and optimisation. | Saved/detected value or the form’s shown fallback |
| Solcast API URL (optional proxy) | Address of a Solcast-compatible caching proxy, so PowerSync shares one Solcast quota with other apps. Blank calls Solcast directly. See [Sharing a Solcast quota through a proxy](#sharing-a-solcast-quota-through-a-proxy). | Blank (Solcast directly); must be an http:// or https:// address without a query |
| Verify the proxy's SSL certificate | Turn off only for a self-hosted proxy with a self-signed certificate. | On; always on for Solcast itself |
| Home Assistant weather entity | Optional. Used for temperature-aware load forecasting if Home Assistant has a weather entity. Leave blank when using OpenWeatherMap. | Saved/detected value or the form’s shown fallback |
