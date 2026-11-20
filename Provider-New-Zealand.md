# New Zealand TOU

Choose **New Zealand TOU** for a New Zealand retailer template or custom manual rates. Use your written plan to enter NZD cents per kWh.

### Supported Retailers

| Retailer | Plan | Key Feature |
|----------|------|-------------|
| **Octopus Energy NZ** | Standard TOU | 3-tier peak/shoulder/off-peak with TOU export rates |
| **Electric Kiwi** | Standard TOU | 3-tier pricing (Hour of Power selected via Electric Kiwi app) |
| **Contact Energy** | Good Weekends | Free electricity on weekends |
| **Contact Energy** | Good Nights | Free electricity 9pm-midnight every night |
| **Contact Energy** | Good Charge | EV-focused with cheap overnight rate |
| **Custom NZ TOU** | Any plan | Enter your own rates for any NZ retailer |

### TOU Periods

Standard template periods. Plans with specific free or overnight rates use their own terms.

| Period | Weekdays | Weekends |
|--------|----------|----------|
| **Peak** | 7-9am, 5-9pm | — |
| **Shoulder** | 9am-5pm | 7am-9pm |
| **Off-Peak** | 9pm-7am | 9pm-7am |

### Configuration

1. Select **New Zealand TOU** as your electricity provider
2. Choose your **retailer** (or Custom for any NZ plan)
3. Select your **distribution zone** (Vector, Wellington, Orion, Powerco, Unison, Aurora, or Other)
4. Review and adjust the **pre-filled rates** for your plan (or enter rates manually for Custom)
   - Peak, Shoulder, Off-Peak import rates (NZD c/kWh)
   - Peak and Off-Peak export rates (NZD c/kWh)
5. If you use Cost Neutral, enter **Daily Supply Charge** under **Configure > Smart Optimization > Core Goals** in NZD per day.

### Distribution Zones

| Zone | Region |
|------|--------|
| Vector | Auckland |
| Wellington Electricity | Wellington |
| Orion | Canterbury |
| Powerco | Waikato / Taranaki / Manawatu |
| Unison | Hawke's Bay / Rotorua / Taupo |
| Aurora | Otago / Southland |
| Other | Any other network area |

### How It Works

- Rates are stored as a time-of-use tariff schedule
- The **Smart Optimizer** uses your TOU rates to calculate optimal charge/discharge schedules, with weekday-only peaks handled automatically
- If you have a Tesla Powerwall, the TOU schedule is synced to the Powerwall for native tariff-aware behaviour

### Notes

- **Electric Kiwi Hour of Power** is not modelled in the TOU schedule — select your free hour via the Electric Kiwi app as usual
- **Contact Good Weekends** uses a 0 c/kWh rate for all weekend hours — the optimizer will prefer weekend consumption
- **Contact Good Nights** uses a 0 c/kWh rate for 9pm-midnight — the optimizer may shift load to this window

## Verify and save

Compare the resulting NZD rates and weekday/weekend periods with the plan. See [verify the price source](Electricity-Providers#verify-the-price-source).

## Field reference

### NZ electricity retailer — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Retailer | Your NZ electricity retailer. Rates are pre-filled from the selected plan. | Fallback octopus_nz |
| Distribution zone | Your local network distribution zone. Check your electricity bill if unsure. | Fallback vector |

### NZ electricity settings — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Retailer | Your NZ electricity retailer. Rates are pre-filled from the selected plan. | Saved/detected value or the form’s shown fallback |
| Distribution zone | Your local network distribution zone. Check your electricity bill if unsure. | Saved/detected value or the form’s shown fallback |
| Peak rate | Weekday peak rate (typically 7-9am and 5-9pm). | 0–200; step 0.1 |
| Shoulder rate | Weekday daytime and weekend daytime rate. | 0–200; step 0.1 |
| Off-peak rate | Overnight rate (typically 9pm-7am). | 0–200; step 0.1 |
| Peak export rate | Export rate during peak periods. | 0–100; step 0.1 |
| Off-peak export rate | Export rate during off-peak periods. | 0–100; step 0.1 |
| Daily supply charge | Fixed daily supply charge from your retailer. | 0–1000; step 0.1 |
