# Electricity Providers

## Supported Providers

| Provider | Country | Pricing Type | API Auth Required |
|----------|---------|--------------|-------------------|
| **Amber Electric** | Australia | Dynamic 5-min & 30-min | API Token |
| **Localvolts** | Australia | Dynamic 5-min (real-time wholesale) | API Key + Partner ID |
| **Flow Power** | Australia | AEMO Wholesale | No |
| **Globird / AEMO VPP** | Australia | Static + Spike Detection | No |
| **Octopus Energy** | UK | Dynamic 30-min | No for public price API; optional API key/account for Saving Sessions |
| **EPEX Day-Ahead** | EU (DE, AT, BE, NL, DK, SE) | Native 15-min in Belgium; hourly elsewhere | No (free API) |
| **NZ TOU** | New Zealand | Static TOU (3-tier) | No |
| **Other / Custom TOU** | Any | Manual import/export periods | No |

---

## Weather and Solar Forecast Dependencies

Electricity provider setup supplies import/export prices. Smart Optimization also needs solar forecast data to avoid price-only decisions that can import from grid shortly before solar is available.

Configure weather and solar forecasting under **Settings > Devices & Services > PowerSync > Configure > Weather & solar forecast**:

| Option | Purpose |
|--------|---------|
| Home Assistant weather entity | Optional temperature input for load forecasting |
| OpenWeatherMap API key | Optional weather conditions for weather-based automations |
| Solcast HA integration | Supported solar forecast source; PowerSync auto-detects it |
| Open-Meteo Solar Forecast HA integration | Supported solar forecast source; PowerSync auto-detects it and combines multiple configured arrays |
| Volcast HA integration | Supported solar forecast source; select Volcast in PowerSync to consume its aggregate multi-string forecast |
| Solcast API key and resource IDs | Direct fallback when a supported HA solar forecast integration is not installed |
| Solcast estimate type | Selects which Solcast estimate PowerSync uses for forecast sensors and optimization |

These settings do not replace provider pricing. They improve the load and solar side of the optimizer model.

---

## Amber Electric (Australia)

Dynamic pricing with 5-minute and 30-minute resolution. Current prices update every 5 minutes; forecasts are available at 30-minute resolution.

If Amber supplies a complete import forecast but no usable feed-in channel, PowerSync uses a conservative 0 c/kWh export schedule so the import tariff can still sync to Tesla. It does not invent export value. Partial schedules that still have too many unresolved periods after normal gap filling continue to preserve the last good tariff instead of uploading incomplete prices.

**Setup:**
1. Get an API token from [app.amber.com.au/developers](https://app.amber.com.au/developers)
2. Select **Amber Electric** during PowerSync setup
3. Enter your API token
4. Select your Amber site

### Amber Forecast Type

Amber provides three price forecasts for each interval. PowerSync uses these to build the time-of-use schedule that gets sent to your battery and to plan the optimization schedule.

| Setting | Description | Effect on Optimizer |
|---------|-------------|---------------------|
| **Predicted** (Default) | Amber's best estimate of the actual price | Balanced — charges and exports based on most likely prices |
| **Low** | Lower bound estimate — prices expected to be low | Optimizer sees cheaper future prices. This can reduce the value of later export windows, so it is not a general "export now" switch |
| **High** | Upper bound estimate — prices expected to be high | Optimizer sees more expensive future prices and is more likely to hold charge for possible later value |

**When to change it:**

- If you use **Profit Maximisation Mode**, normally leave this on **Predicted**. Profit Max already makes the LP more willing to use stored energy for high-value export by reducing the terminal SOC value.
- Try **Low** only when you intentionally want the optimizer to assume cheaper prices. This can reduce charging urgency, but it can also make future export windows look less valuable.
- Try **High** when you intentionally want the optimizer to assume more expensive prices and hold charge for possible later value.
- If you're happy with how the optimizer behaves, leave it on **Predicted**.

Configure in: **Settings > Electricity Provider > Amber > Amber Forecast Type**

### Amber Spike Protection

Enable **Spike Protection** under **Settings > Electricity Provider > Amber** in PowerSync Mobile, or **Enable spike protection** in Home Assistant's **PowerSync > Configure > Amber Electric options**.

With Smart Optimization enabled, this blocks automatic grid battery charging in intervals Amber marks **spike** or **potential**. Starting with **v2.12.1376**, PowerSync keeps the selected real import prices for charts, charge-price limits and Cost Neutral accounting, and uses a separate charging restriction. A newly flagged live interval also stops an optimizer-owned Force Charge, including a cached action. Solar charging remains available. A Charge By Time target still respects this restriction; it may become unreachable if no permitted charging opportunity remains.

Spike Protection does not guarantee zero household imports: the home may still need grid power when the battery is at reserve or cannot cover the load. It does not take over a user-started **Force Charge**, guarantee export, or make a forecast spike certain.

Native tariff sync uses a price override to discourage the battery's own charging decisions. Tesla raises buy prices above the highest scheduled sell price. Sigenergy raises buy prices above 100 c/kWh toward an override above the highest scheduled sell price and never lowers an already higher buy price. These native tariff adjustments are separate from Smart Optimization's direct control.

Earlier releases could lower spike prices to 50 c/kWh in the optimizer and Sigenergy tariff sync. That could make expensive charging look cheaper, distort the optimizer chart/accounting, and undermine protection. Update through HACS and restart Home Assistant before evaluating the corrected behaviour.

### Amber Forecast Confidence Alert

**Amber Forecast Confidence** is a separate, opt-in Smart Optimization setting that reduces reliance on future export spikes. Enable it in **Battery & Forecast Inputs** on a supporting HA integration or mobile client. It changes planning valuation, keeps displayed and settlement rates intact, and may miss a later peak. See [Amber Forecast Confidence](Amber-Forecast-Confidence) for fallback behaviour and mode interactions.

**Enable Amber forecast confidence alert** compares Amber's **Predicted** and **High** import forecasts. The default average-difference threshold is **10 c/kWh**. An alert such as “forecasts differ by avg 14c/kWh” reports disagreement between estimates; it does not mean a spike will happen or that PowerSync charged the battery.

The alert does not change your forecast mode or charging permissions. **High** assumes higher prices and can encourage holding energy for later, so changing to High is an intentional planning choice, not a general way to stop imports. Leave **Predicted** selected when that matches your preference, and use Spike Protection or Smart Optimization's **Maximum grid-charge price** to restrict automatic battery charging.

For overnight battery holds, see [Disable Idle](Smart-Optimization#disable-idle) and [Confidence Decay](Smart-Optimization#confidence-decay-dynamic-pricing-only).

### Amber Usage Tracking

PowerSync can also track actual metered Amber usage costs when usage tracking is enabled. This creates sensors for yesterday's billed cost, yesterday's estimated battery savings, month-to-date billed cost, and month-to-date battery savings. These values come from Amber usage data rather than the live price forecast, so they are useful for reconciling the daily cost estimate against your bill.

### Switching Forecast Type via Automations

You can use PowerSync automations to switch the Amber forecast type automatically based on time of day, but this is optional advanced tuning rather than a requirement for Profit Maximisation Mode.

Be careful with time-based switches. The selected forecast type is used when PowerSync builds the Amber price schedule and optimization plan. For example, switching to **Low** before the evening peak can make the upcoming export prices look lower, which may remove the incentive to discharge into that window.

Use forecast-type automations only when you intentionally want PowerSync to plan from a different Amber forecast band at a specific time. If you are unsure, use **Predicted** and let Profit Max handle the export bias.

The forecast type change takes effect immediately. PowerSync triggers a schedule sync after updating the setting, so your battery receives the new pricing within seconds.

Action: **Automations > Add Action > Amber Forecast Type** → select Predicted, Low, or High

---

## Localvolts (Australia)

Real-time wholesale pricing with native 5-minute resolution. Localvolts provides marginal import and export prices with up to 24 hours of forward forecast data.

**Setup:**
1. Obtain your **API Key** and **Partner ID** from Localvolts
2. Select **Localvolts** during PowerSync setup
3. Enter your API Key, Partner ID, and NMI (National Meter Identifier)
4. Configure export boost and chip mode settings (optional)

### Configuration

| Option | Description |
|--------|-------------|
| **API Key** | Your Localvolts API key (keep this secret) |
| **Partner ID** | Your Localvolts Partner ID |
| **NMI** | Your 10-digit National Meter Identifier. Use `*` for all authorized NMIs. |

### How It Works

- Prices are fetched every 5 minutes from the Localvolts API
- All features work seamlessly: Smart Optimization, TOU schedule sync (where supported by your battery system), curtailment at negative prices, export boost, and chip mode
- Forward forecast is limited to ~24 hours (the optimizer pads beyond this with the last known price)
- AEMO spike detection can be configured independently for price spike exports

### Notes

- Localvolts does not include Amber's spike status field. To get automatic battery discharge during NEM price spikes, enable **AEMO Spike Detection** separately.
- If no import or export activity occurred in a forecast period, the price is treated as 0.0 c/kWh.
- Localvolts is a NEM provider, so PowerSync can still use AEMO dispatch events as the settlement trigger for schedule refreshes.

---

## Flow Power / AEMO (Australia)

Uses AEMO wholesale pricing directly — no API token required. Prices update every 5 minutes from the AEMO dispatch feed. You can optionally provide an Amber API token as an alternative price source.

### Price Sources

| Source | Description |
|--------|-------------|
| **AEMO Direct** (default) | Fetches wholesale prices directly from AEMO. No API key needed. |
| **Amber API** | Uses your Amber Electric API token for pricing data. |

### Supported Regions

| Region | Export Rate (Happy Hour) |
|--------|--------------------------|
| NSW1 — New South Wales | 45 c/kWh |
| QLD1 — Queensland | 45 c/kWh |
| SA1 — South Australia | 45 c/kWh |
| VIC1 — Victoria | 35 c/kWh |
| TAS1 — Tasmania | No Happy Hour |

### PEA (Price Efficiency Adjustment)

Flow Power bills using: **Final Rate = Base Rate + PEA**

PEA adjusts your rate based on when you consume relative to wholesale prices:
- **Cheap wholesale** (e.g. midday solar) → negative PEA → you pay less than the base rate
- **Average wholesale** → PEA near zero → you pay roughly the base rate
- **Expensive wholesale** (e.g. evening peak) → positive PEA → you pay more than the base rate

#### With Network Tariff (recommended)

When a network tariff is configured, PowerSync calculates PEA accurately using the current wholesale price, your network's time-of-use charge, the 30-day wholesale average (TWAP), and the 1.7 c/kWh benchmark adjustment (BPEA) — all including GST. This matches how Flow Power calculates your actual bill.

#### Without Network Tariff

If no network tariff is configured, PowerSync uses a simplified version based only on the wholesale price, TWAP, and BPEA. Less accurate but still gives the optimizer a useful price signal.

#### TWAP

PowerSync tracks the 30-day time-weighted average wholesale price automatically. On a fresh install it uses 8.0 c/kWh as a starting estimate until enough data is collected (about an hour). If you know your current TWAP from your Flow Power bill, you can set it manually in the options flow to skip the warmup period.

### Export Pricing (Happy Hour)

Flow Power accounts can use either a **5:30pm-7:30pm** or **5:30pm-9:30pm** Happy Hour window. In PowerSync setup or Flow Power options, set **Happy Hour plan end time** to the end time shown on your account's current plan or energy price fact sheet. Existing PowerSync installations remain on the 7:30pm end time until you change this setting. Outside the selected window, export is valued at 0 c/kWh.

The Happy Hour export rate is configured separately. Set **Happy Hour export rate** to the total fixed export value in c/kWh stated by your plan. The selected window and fixed rate are used by price sensors, tariff schedules, cost tracking, and Smart Optimization without replacing Flow Power PEA import pricing. If the value is 0, Happy Hour export is effectively disabled for optimizer planning.

Some current Flow Power offers publish daily export tiers or allowances. PowerSync currently applies one configured export rate across the selected Happy Hour window, so check your account-specific fact sheet rather than inferring the window or rate from your NEM region alone.

### Network Tariff Configuration

PowerSync can look up your network tariff rates automatically. This is used for:
- The v2 PEA formula (more accurate pricing)
- The Network Tariff sensor (shows current time-of-use network charge)
- The Amber Comparison sensor

During setup, select your DNSP (Distribution Network Service Provider) and tariff code:

| Region | Available DNSPs |
|--------|-----------------|
| NSW1 | Ausgrid, Endeavour, Essential |
| QLD1 | Energex, Ergon |
| SA1 | SAPN |
| VIC1 | Powercor, CitiPower, AusNet, Jemena, United |
| TAS1 | TasNetworks |

If your tariff isn't available, you can enter manual rates (flat or time-of-use) with peak/shoulder/off-peak periods and other fees.

### Portal Integration (Optional)

Connect your Flow Power kWatch portal account to get actual billing metrics directly from Flow Power. This requires your portal email, password, and SMS MFA verification.

Once connected, PowerSync creates sensors for your actual account PEA, LWAP, TWAP, demand, and DLF — updated every 30 minutes.

**Setup:**
1. In PowerSync options, select **Connect Flow Power Portal**
2. Enter your Flow Power portal email and password
3. Enter the SMS MFA code sent to your phone
4. Portal data will appear as sensors within a few minutes

Portal sessions persist across HA restarts. If the session expires, re-authenticate via the options flow.

### Amber Comparison Sensor

When network tariff is configured, PowerSync creates an Amber Comparison sensor showing what you would pay on Amber Electric for the same wholesale price. The default markup varies by region (NSW: 4.2c, QLD: 4.0c, SA: 4.2c, VIC: 4.0c) and can be customised in the options flow.

### Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| **NEM Region** | Your grid region (NSW1, QLD1, VIC1, SA1) | NSW1 |
| **Price Source** | AEMO Direct or Amber API | AEMO |
| **Network Tariff** | Your DNSP and tariff code | — |
| **Base Rate** | Your Flow Power base rate in c/kWh (from your plan) | 34.0 |
| **Happy Hour plan end time** | Select 7:30pm or 9:30pm to match your plan or fact sheet | 7:30pm |
| **Happy Hour export rate** | Fixed export value used throughout the selected window | Region default |
| **PEA Enabled** | Enable dynamic PEA pricing adjustment | Yes |
| **Custom PEA** | Override the calculated PEA with a fixed value from your bill | Auto |
| **TWAP Override** | Manually set TWAP instead of dynamic tracking (c/kWh) | Auto |
| **Amber Markup** | Markup used in Amber Comparison sensor (c/kWh) | Region default |
| **Manual Network Rates** | Enter flat or TOU rates manually instead of using the tariff library | Off |

### Sensors

#### Core Sensors

| Sensor | Unit | Description |
|--------|------|-------------|
| **Flow Power Import Price** | $/kWh | Current import rate (Base Rate + PEA) |
| **Flow Power Export Price** | $/kWh | Export rate — Happy Hour rate or 0 |
| **Flow Power TWAP 30-Day Average** | c/kWh | Rolling 30-day wholesale average |
| **Flow Power Network Tariff** | c/kWh | Current time-of-use network charge (v2 only) |
| **Flow Power Amber Comparison** | $/kWh | Equivalent Amber Electric price (v2 only) |

#### Portal Account Sensors (Optional)

These sensors are only available when the Flow Power portal is connected:

| Sensor | Unit | Description |
|--------|------|-------------|
| **Flow Power PEA (Actual)** | c/kWh | Your actual PEA from Flow Power billing |
| **Flow Power PEA 30-Day** | c/kWh | 30-day rolling PEA |
| **Flow Power BPEA (Benchmark)** | c/kWh | The benchmark PEA target |
| **Flow Power CPEA (Customer)** | c/kWh | Your customer PEA (LWAP - TWAP) |
| **Flow Power PEA Import** | c/kWh | Import-only PEA |
| **Flow Power LWAP** | c/kWh | Load Weighted Average Price |
| **Flow Power LWAP (Actual)** | c/kWh | Actual LWAP from billing period |
| **Flow Power TWAP (Portal)** | c/kWh | TWAP from portal (compare with dynamic TWAP) |
| **Flow Power Avg Spot Price** | c/kWh | Average Regional Reference Price |
| **Flow Power DLF (Site Losses)** | — | Distribution Loss Factor for your site |
| **Flow Power Avg Demand** | kW | Your average demand |
| **Flow Power Max Demand** | kW | Your maximum demand |

---

## Globird / AEMO VPP (Australia)

Static pricing with AEMO spike detection for VPP participation. No API token required. See [Advanced Features](Advanced-Features) for details on automatic discharge during price spikes.

The **AEMO VPP** provider is the generic version of this path for Australian plans that pay or require dispatch during NEM price spikes, including plans from retailers other than GloBird. Select the correct NEM region and spike threshold. Tesla sites can also use the Tesla tariff as their normal TOU source; non-Tesla sites use the PowerSync tariff schedule and custom TOU periods.

For Sungrow systems on a GloBird-style VPP, PowerSync also exposes a Sungrow-specific AEMO spike option that uses the $3000/MWh dispatch threshold. The spike manager forces discharge during the spike and restores normal operation afterward.

### GloBird FOUR4FREE

FOUR4FREE rates and time windows can differ by account, state, signup date, and offer version. Use the exact tariff in your GloBird Welcome Pack or bill rather than copying rates from another customer or a current public offer.

PowerSync provides two FOUR4FREE choices:

- **FOUR4FREE — automatic from tariff source** uses a complete tariff schedule already supplied to PowerSync. Tesla Powerwall is the usual zero-configuration source because Tesla exposes the site's stored tariff, but automatic mode is not Tesla-only: another integration or imported custom schedule can also supply it.
- **FOUR4FREE — manual/custom tariff** opens PowerSync's tariff editor so you can enter the exact import rates, export rates, periods, and applicable days from your own plan documents. Use this when no authoritative complete schedule is available or when the Tesla tariff needs to be overridden.

Both choices are ordinary account tariffs, not ZEROHERO settlement presets. PowerSync therefore does not apply ZEROHERO export caps, no-import credits, or ZeroCharge allowances to FOUR4FREE.

The selected tariff's import price is passed into every Smart Optimization slot. When the battery has usable energy, discharging to cover household load avoids that import cost; the optimizer continues to value avoided imports until constrained by the optimizer reserve floor, hardware reserve, power limits, forecast needs, or a cheaper upcoming charge opportunity. A brief grid import can still occur between control cycles or while the inverter is responding, so compare the timestamp with the decisions log and `sensor.power_sync_optimization_status` before treating it as a planned import.

### Globird ZEROHERO / Super Export

If you are on GloBird ZEROHERO / Super Export, check your current GloBird fact sheet and bill before entering rates. GloBird's public [ZEROHERO](https://www.globirdenergy.com.au/energy-saver/zerohero/) material currently lists the **ZEROHERO Window / Super Export Window** as **6pm-9pm local time every day**, with credits applying to the first **15kWh** exported in that window. GloBird's [VPP FAQ](https://www.globirdenergy.com.au/help-support/faq-vpp/) says the Super Export credit tops up the normal feed-in rate so the total is **15c/kWh** during the Super Export window.

Some older or plan-specific examples used shorter windows or different thresholds, so do not copy these example values blindly if your plan says something different.

The no-import daily credit is separate from the capped Super Export top-up. If grid import during the evening window exceeds the plan threshold, PowerSync marks the daily no-import credit as lost, but it still treats the remaining capped Super Export kWh as export revenue until that export cap is exhausted.

The ZeroCharge free-import allowance is tracked separately. PowerSync treats the configured kWh value as a daily average and multiplies it by the number of days in the local calendar month to form one monthly pool. Every site import during the configured ZeroCharge window consumes that pool, including household use and battery charging. A single day can therefore exceed the daily-average value while monthly capacity remains; once the pool is exhausted, PowerSync stops applying the free-import credit and stops scheduling discretionary ZeroCharge battery charging until the next month. Check the allowance and window against your own plan documents because retailer terms can differ between offers.

In PowerSync, export rates are also an optimizer signal. They tell the LP when it is worth spending battery energy for export, so configure the export periods intentionally:

1. Set your **Super Export / ZEROHERO window** to the boosted total export value shown on your plan, commonly 15c/kWh for 6pm-9pm.
2. Set your export/feed-in rates **outside** the Super Export window to **0c/kWh** unless you want PowerSync to discharge the battery for the ordinary low feed-in rate.
3. Keep your import rates accurate, including any free import or charge window such as 11am-2pm if your plan includes one.

This is important because the LP allows intentional battery-to-grid export only in periods with a positive export value. If you leave a normal 2c-5c feed-in rate outside the Super Export window, PowerSync may decide that low-rate battery export is still worthwhile, especially with Profit Max enabled. Setting those periods to 0c discourages battery export outside ZEROHERO while still allowing normal solar surplus export.

If you use Tesla Powerwall, put this same export-rate shape into the Tesla tariff before reloading PowerSync. If you use a non-Tesla battery or PowerSync custom tariff, create a dedicated Super Export period and set the default/off-peak export rate to 0c.

### Tesla Powerwall Setup

If you use Tesla Powerwall and select an automatic GloBird plan, configure the time-of-use tariff in Tesla before PowerSync can use it.

1. In the Tesla app, upload or select the correct Globird/TOU tariff for the Powerwall site.
2. Restart Home Assistant or reload the PowerSync integration so PowerSync fetches the Tesla tariff and caches it as the normal baseline.
3. Add or reconfigure PowerSync, choose **Globird** as the electricity provider and **Tesla Powerwall** as the battery system, then choose the automatic plan option. Choose the manual/custom FOUR4FREE option instead when you intentionally want PowerSync's tariff editor to override Tesla pricing.
4. Check `sensor.power_sync_tariff_schedule` after startup. It should show the period and price that match the Tesla tariff for the current time. Also check the export prices in the LP export forecast: only the Super Export window should be positive if you want to avoid low-rate battery export.

PowerSync does not upload a fresh Globird tariff to Tesla every 5 minutes. For Tesla + Globird, the Tesla tariff is the source of truth for normal TOU prices; PowerSync uses it for the tariff schedule sensor, Smart Optimization price inputs, EV planning, and restore-after-force-mode behaviour. If you change the tariff in Tesla later, restart Home Assistant or reload PowerSync again before trusting the optimizer.

If you previously configured a PowerSync custom tariff while testing, remove or update that stale tariff. It can be used only as a fallback when the Tesla tariff cannot be fetched, which makes troubleshooting harder.

---

## Other / Custom TOU

Use **Other / Custom TOU** when your retailer is not listed or when you need to model a plan manually. PowerSync stores the custom tariff internally and uses it for price sensors, the TOU schedule sensor, EV planning, and Smart Optimization.

For Tesla Powerwall systems, Tesla's tariff remains the hardware source of truth when PowerSync can fetch it. A PowerSync custom tariff is mainly a fallback or a non-Tesla pricing source. For Modbus/entity-based batteries, custom TOU does not upload a tariff to the battery; PowerSync uses it internally and sends live control commands when features such as Smart Optimization or force modes run.

### Configuration

1. Select **Other / Custom TOU** as the electricity provider.
2. Enter your custom tariff during setup, or skip it and add rates later from the integration options.
3. Add one or more tariff periods with import rate, export rate, start time, end time, and applicable days.
4. If you use Cost Neutral, set **Daily Supply Charge** later under **Configure > Optimization > Core Goals** so the daily target and fixed-cost sensors include it.
5. For plans with a capped free or discounted import allowance, enable **Daily
   Import Allowance** and enter its window, daily kWh cap, and price after the
   allowance.

### Tips

- Set export rates to 0c outside periods where you want PowerSync to intentionally spend battery energy for export.
- For special export windows such as GloBird ZEROHERO, make the boosted window positive and keep ordinary low FiT windows at 0c unless you deliberately want low-rate battery export.
- For free import windows, enter 0c import rates. Smart Optimization will prefer those windows, and **Spread import across window** can smooth the planned charge if your battery supports target charge power.
- A capped allowance is settled from the site's cumulative daily grid-import
  telemetry, with continuous grid-power integration as a fallback. PowerSync
  stops discretionary battery grid charging before the configured allowance is
  exhausted when that option is enabled; unavoidable household import is not
  interrupted.
- To stop an EV charger or run another restore action at the measured threshold,
  create an **Import kWh** automation with the same time window and daily kWh
  threshold.

### Ergon Energy Solar Sharer 12F

The **Ergon Energy Solar Sharer (12F) — 2026** template includes the daily
24 kWh import allowance from 11:00am to 2:00pm and the applicable time-of-use
periods. Review the template rates against your current bill and set your
applicable feed-in tariff before saving.

---

## New Zealand TOU

Static time-of-use pricing for NZ electricity retailers. No API token required — rates are entered during setup from your plan details. All rates in NZD cents per kWh.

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

Standard NZ TOU periods (used by most retailers):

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
5. If you use Cost Neutral, enter **Daily Supply Charge** under **Configure > Optimization > Core Goals** in NZD per day.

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
- Rates can be updated anytime via the integration options flow (Settings > Devices & Services > PowerSync > Configure)

### Notes

- **Electric Kiwi Hour of Power** is not modelled in the TOU schedule — select your free hour via the Electric Kiwi app as usual
- **Contact Good Weekends** uses a 0 c/kWh rate for all weekend hours — the optimizer will prefer weekend consumption
- **Contact Good Nights** uses a 0 c/kWh rate for 9pm-midnight — the optimizer may shift load to this window
- Template rates are approximate starting points — always verify against your actual plan rates

---

## EPEX Day-Ahead (Europe)

Day-ahead electricity pricing for European markets. Belgium uses native
15-minute market intervals; the other supported regions use hourly intervals.
Uses the free [EPEX Predictor API](https://epexpredictor.batzill.com) which
sources data from ENTSO-E and Energy-charts.info. No API key or account required.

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

1. Select **EPEX Day-Ahead (EU)** as your electricity provider
2. Choose your **bidding zone** (e.g. BE for Belgium, DE for Germany)
3. Enter your **surcharge** — fixed network fees, levies, and other per-kWh charges (ct/kWh)
4. Enter your **tax percentage** — VAT applied on top of the total price (e.g. 21 for Belgium, 19 for Germany)
5. Optionally set a **fixed export rate** — your feed-in tariff in ct/kWh. Leave it at 0 when unconfigured; exports then default to 0 ct/kWh unless an export price entity supplies values.

| Option | Description | Default |
|--------|-------------|---------|
| **Bidding Zone** | Your EPEX electricity market region | DE |
| **Surcharge** | Fixed additional charges per kWh (network fees, levies, etc.) | 0 ct/kWh |
| **Tax %** | VAT percentage applied to the total price | 0% |
| **Fixed Export Rate** | Feed-in tariff in ct/kWh (0 = unconfigured; exports default to 0 ct/kWh unless an export price entity supplies values) | 0 ct/kWh |

### How It Works

- Prices are fetched every 30 minutes from the EPEX Predictor API
- Surcharges and tax are included in the returned prices — no manual calculation needed
- Belgium's 15-minute intervals and other regions' hourly intervals retain
  their published boundaries and are expanded to 5-minute optimizer slots
- All features work seamlessly: Smart Optimization, TOU sync, curtailment at negative prices, export boost, chip mode

### Notes

- Day-ahead prices are typically published around 12:00-13:00 CET for the following day
- The API includes both published and predicted prices — predictions update as new data becomes available
- If you have a fixed feed-in tariff from your energy supplier, enter it as the **Fixed Export Rate** so the optimizer accurately values exports
- All prices are in **euro cents per kWh** (ct/kWh)
- This provider does not include AEMO spike detection (that is an Australian NEM feature)

---

## Octopus Energy (UK)

Full support for UK users with Octopus Energy dynamic tariffs.

### Supported Products

| Product | Description |
|---------|-------------|
| **Agile Octopus** | Dynamic half-hourly pricing based on wholesale rates |
| **Octopus Go** | EV tariff with cheap overnight rates (00:30-05:30) |
| **Intelligent Octopus Go** | Smart EV/battery tariff with dispatch-aware off-peak |
| **Octopus Flux** | Solar/battery optimized import/export tariff |
| **Intelligent Octopus Flux** | Smart battery optimized tariff |
| **Octopus Tracker** | Daily wholesale price tracking |

### Features
- Half-hourly pricing
- Automatic tariff refresh for PowerSync display and optimization. Tesla sites can upload the TOU schedule to the Powerwall; Modbus systems use the tariff data inside PowerSync
- Regional pricing via GSP (Grid Supply Point) selection
- Negative price handling
- Export rates: auto-discovered from your Octopus account, or uses Outgoing Octopus as default
- **BottlecapDave integration bridge (v2.4.1+):** When [HomeAssistant-OctopusEnergy](https://github.com/BottlecapDave/HomeAssistant-OctopusEnergy) is installed, PowerSync reads rates directly from it — avoiding double API calls and getting your actual export tariff automatically
- **Saving Sessions auto-join (v2.4.6+):** Works with both Direct API mode and BottlecapDave's integration
- Saving Session sensors expose whether an event is active, the next known session, and the converted reward rate.

### Configuration
1. Select **Octopus Energy (UK)** as your electricity provider
2. Choose your **product** (Agile, Go, Intelligent Go, Flux, Tracker)
3. Select your **GSP region** (A-P) — find this on your Octopus bill
4. (Optional) Configure Saving Sessions — choose Direct or Entity (Dave's integration) as source

### Saving Sessions

Saving Sessions can be configured after the main Octopus tariff under **Configure > Electricity pricing & provider > Octopus Saving Sessions**.

| Source | Required Details | Notes |
|--------|------------------|-------|
| Direct API | Octopus API key and account number | Lets PowerSync read sessions directly and auto-join when enabled |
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
