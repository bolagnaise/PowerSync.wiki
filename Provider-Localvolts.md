# Localvolts (Australia)

Select **Localvolts** in [Electricity pricing & provider](Electricity-Providers) and enter your Localvolts credentials and your meter's NEM region.

### Configuration

| Option | Description |
|--------|-------------|
| **API Key** | Your Localvolts API key (keep this secret) |
| **Partner ID** | Your Localvolts Partner ID |
| **NMI** | Your 10-digit National Meter Identifier. Use `*` for all authorized NMIs. |
| **NEM region** | Your meter's region. PowerSync uses it for AEMO dispatch-driven tariff sync when automatic detection is unavailable. Existing installations can select it in Localvolts settings. |

### How It Works

- PowerSync reads marginal import and export prices in five-minute intervals.
- The forecast covers up to about 24 hours. The optimizer uses the last known price for later slots.
- Pricing is available to Smart Optimization and supported tariff sync or curtailment routes.
- EV Smart Schedule uses the highest import price across the remaining five-minute intervals of each hour and leaves hours with missing prices out of the grid charging plan.

### Notes

- Localvolts does not include Amber's spike status field. For supported discharge during NEM price spikes, configure [AEMO Spike Detection](Provider-AEMO-VPP).
- If no import or export activity occurred in a forecast period, the price is treated as 0.0 c/kWh.
- Localvolts is a NEM provider, so PowerSync can still use AEMO dispatch events as the settlement trigger for schedule refreshes.

## Verify and save

Check the NMI, price interval and forecast coverage. See [verify the price source](Electricity-Providers#verify-the-price-source).

## Field reference

### Localvolts API credentials — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| API key | Contact Localvolts support to request your API key. Keep it secret -- treat it like a password. | Saved/detected value or the form’s shown fallback |
| Partner ID | Your Localvolts Partner ID, provided alongside the API key. | Saved/detected value or the form’s shown fallback |
| NMI | Your 10-digit National Meter Identifier (on your electricity bill). Enter * to authorize all NMIs on the account. | Saved/detected value or the form’s shown fallback |
| NEM region | Choose the NEM region where your meter is located. | Existing installations show the saved selection when available. |

### Localvolts settings — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| API key | Contact Localvolts support to request your API key. Keep it secret -- treat it like a password. | Saved/detected value or the form’s shown fallback |
| Partner ID | Your Localvolts Partner ID, provided alongside the API key. | Saved/detected value or the form’s shown fallback |
| NMI | Your 10-digit National Meter Identifier (on your electricity bill). Enter * to authorize all NMIs on the account. | Saved/detected value or the form’s shown fallback |
| NEM region | Choose the NEM region where your meter is located. | Existing installations show the saved selection when available. |
| Enable automatic TOU sync | Automatically upload TOU tariff schedules to your battery based on current prices. | Saved/detected value or the form’s shown fallback |
| Stop export below threshold | Stop battery from exporting when export earnings drop below the configured threshold. | Saved/detected value or the form’s shown fallback |
