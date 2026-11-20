# EPEX Day-Ahead (Europe)

Select **EPEX Day-Ahead (EU)** for rates from [EPEX Predictor](https://epexpredictor.batzill.com). It uses ENTSO-E and Energy-charts.info data and needs no account or API key.

### Supported Bidding Zones

| Code | Region |
|------|--------|
| DE | Germany |
| AT | Austria |
| BE | Belgium |
| NL | Netherlands |
| SE1 | Sweden (Zone 1) |
| SE2 | Sweden (Zone 2) |
| SE3 | Sweden (Zone 3) |
| SE4 | Sweden (Zone 4) |
| DK1 | Denmark (Zone 1) |
| DK2 | Denmark (Zone 2) |

### Configuration

Set **Bidding Zone**, per-kWh **Surcharge** and **Tax %** using your contract. Enter a **Fixed Export Rate** if you have a fixed feed-in tariff. An unconfigured export rate defaults to 0 ct/kWh unless an export-price entity supplies a value.

### How It Works

- Prices are fetched every 30 minutes from the EPEX Predictor API
- Surcharges and tax are included in the returned prices — no manual calculation needed
- Belgium's 15-minute intervals and other regions' hourly intervals retain
  their published boundaries and are expanded to 5-minute optimizer slots
- The resulting prices feed Smart Optimization and eligible tariff sync and curtailment routes.

### Notes

- Day-ahead prices are typically published around 12:00-13:00 CET for the following day
- The API includes both published and predicted prices — predictions update as new data becomes available
- All prices are in **euro cents per kWh** (ct/kWh)
- This provider does not include AEMO spike detection (that is an Australian NEM feature)

## Verify and save

Check the bidding zone, import charges and feed-in source. Compare a published interval with the effective price after surcharge and tax. See [verify the price source](Electricity-Providers#verify-the-price-source).

## Field reference

### EPEX day-ahead pricing — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Bidding zone | Choose a supported EPEX bidding zone: DE, AT, BE, NL, DK1, DK2, or SE1-SE4. | Fallback DE |
| Surcharge | Fixed network fees, levies, and other charges in ct/kWh. Added to the wholesale price before tax. | Fallback 0.0; 0–50 ct/kWh; step 0.1 |
| Tax | VAT percentage applied on top of the total price. Example: 21 for Belgium, 19 for Germany. | Fallback 0.0; 0–50 %; step 0.5 |
| Fixed export rate | Fixed feed-in tariff in EUR ct/kWh. Used when Fixed export rate is selected; leave at 0 if unconfigured. | Fallback 0.0; 0–50 ct/kWh; step 0.1 |
| Export valuation source | Choose Fixed export rate (the default), Raw EPEX wholesale forecast, or Custom export price sensor. Raw wholesale values are modelled EPEX Predictor EUR ct/kWh values: import surcharges, network fees, levies, and tax are excluded. Negative wholesale prices remain visible but do not create optimizer export revenue. | Fallback fixed_rate |
| Import price sensor | Optional Home Assistant sensor for actual import costs. Use ct/kWh or EUR/kWh; a price_values attribute can provide a forecast. | Saved/detected value or the form’s shown fallback |
| Export price sensor | Optional Home Assistant sensor for actual export earnings. Use ct/kWh or EUR/kWh; a price_values attribute can provide a forecast. | Saved/detected value or the form’s shown fallback |

### EPEX day-ahead settings — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Bidding zone | Choose a supported EPEX bidding zone: DE, AT, BE, NL, DK1, DK2, or SE1-SE4. | Saved/detected value or the form’s shown fallback |
| Surcharge | Fixed network fees, levies, and other charges in ct/kWh. Added to the wholesale price before tax. | 0.0–100.0 ct/kWh; step 0.01 |
| Tax | VAT percentage applied on top of the total price. Example: 21 for Belgium, 19 for Germany. | 0.0–100.0 %; step 0.1 |
| Fixed export rate | Fixed feed-in tariff in EUR ct/kWh. Used when Fixed export rate is selected; leave at 0 if unconfigured. | 0.0–100.0 ct/kWh; step 0.01 |
| Export valuation source | Choose Fixed export rate (the default), Raw EPEX wholesale forecast, or Custom export price sensor. Raw wholesale values are modelled EPEX Predictor EUR ct/kWh values: import surcharges, network fees, levies, and tax are excluded. Negative wholesale prices remain visible but do not create optimizer export revenue. | Saved/detected value or the form’s shown fallback |
| Import price sensor | Optional Home Assistant sensor for actual import costs. Use ct/kWh or EUR/kWh; a price_values attribute can provide a forecast. | Saved/detected value or the form’s shown fallback |
| Export price sensor | Optional Home Assistant sensor for actual export earnings. Use ct/kWh or EUR/kWh; a price_values attribute can provide a forecast. | Saved/detected value or the form’s shown fallback |
| Enable automatic TOU sync | Automatically upload TOU tariff schedules to your battery. | Saved/detected value or the form’s shown fallback |
| Stop export below threshold | Stop battery from exporting when export earnings drop below the configured threshold. | Saved/detected value or the form’s shown fallback |
