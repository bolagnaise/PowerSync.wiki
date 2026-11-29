# Amber Electric (Australia)

Choose **Amber Electric** in [Electricity pricing & provider](Electricity-Providers). Enter the API token from [Amber’s developer settings](https://app.amber.com.au/developers). When the site picker is shown, match the **Amber site** to your NMI. Current rates update every five minutes and forecasts are available in half-hour intervals.

For Tesla tariff sync, a complete import forecast with a missing feed-in channel uses a conservative 0 c/kWh export schedule. If too many intervals remain unresolved after gap filling, PowerSync keeps the last good tariff.

### Amber Forecast Type

Amber provides three price forecasts for each interval. PowerSync uses these to build the time-of-use schedule that gets sent to your battery and to plan the optimization schedule.

| Setting | Description | Effect on Optimizer |
|---------|-------------|---------------------|
| **Predicted** (Default) | Amber's best estimate of the actual price | Balanced — charges and exports based on most likely prices |
| **Low** | Lower bound estimate — prices expected to be low | Optimizer sees cheaper future prices. This can reduce the value of later export windows, so it is not a general "export now" switch |
| **High** | Upper bound estimate — prices expected to be high | Optimizer sees more expensive future prices and is more likely to hold charge for possible later value |

Use **Predicted** for Amber’s central estimate, including when using Profit Max. Choose **Low** or **High** when you want the optimizer to plan using that forecast band.

Configure in HA: **Configure > Electricity pricing & provider > Amber Electric**, then **Amber price forecast**. The mobile provider entry is separate under **Settings > Electricity Provider**.

<a id="spike-protection-amber-only"></a>

### Amber Spike Protection

In HA, enable **Enable spike protection** under **Configure > Electricity pricing & provider > Amber Electric**. Use [Mobile App](Mobile-App) for the separate client entry point; its layout depends on the connected integration.

With Smart Optimization enabled, this blocks automatic grid battery charging in intervals Amber marks **spike** or **potential**. PowerSync keeps the selected real import prices for charts, charge-price limits and Cost Neutral accounting, and uses a separate charging restriction. A newly flagged live interval also stops an optimizer-owned Force Charge, including a cached action. Solar charging remains available. A Charge By Time target still respects this restriction; it may become unreachable if no permitted charging opportunity remains.

Spike Protection does not guarantee zero household imports: the home may still need grid power when the battery is at reserve or cannot cover the load. It does not take over a user-started **Force Charge**, guarantee export, or make a forecast spike certain.

Native tariff sync uses a price override to discourage the battery's own charging decisions. Tesla raises buy prices above the highest scheduled sell price. Sigenergy raises buy prices above 100 c/kWh toward an override above the highest scheduled sell price and never lowers an already higher buy price. These native tariff adjustments are separate from Smart Optimization's direct control.

### Amber Forecast Confidence Alert

For planning that gives less weight to future export spikes, use the optimizer’s [Amber Forecast Confidence](Amber-Forecast-Confidence) setting.

**Enable Amber forecast confidence alert** compares Amber's **Predicted** and **High** import forecasts. The default average-difference threshold is **10 c/kWh**. An alert such as “forecasts differ by avg 14c/kWh” reports disagreement between estimates; it does not mean a spike will happen or that PowerSync charged the battery.

Use [Amber Spike Protection](#amber-spike-protection) or the optimizer’s **Maximum grid-charge price** to restrict automatic battery charging. The confidence alert is informational.

For overnight battery holds, see [Disable Idle](Smart-Optimization#disable-idle) and [Confidence Decay](Smart-Optimization#confidence-decay-dynamic-pricing-only).

### Price Spike Alerts

High import and export price notifications show the forecast price for the reported interval. Check the live price at dispatch time.

### Amber Usage Tracking

PowerSync can also track actual metered Amber usage costs when usage tracking is enabled. This creates sensors for yesterday's billed cost, yesterday's estimated battery savings, month-to-date billed cost, and month-to-date battery savings. These values come from Amber usage data rather than the live price forecast, so they are useful for reconciling the daily cost estimate against your bill.

### Switching Forecast Type via Automations

Choose **Automations > Add Action > Amber Forecast Type** and select **Predicted**, **Low** or **High**. PowerSync updates its price inputs and triggers a schedule sync. Switching to Low before an evening peak can reduce the expected export value and change the schedule.

## Site selection on an existing installation

If the initial setup skips site selection, open **Electricity pricing & provider > Amber Electric** after connecting your battery and confirm **Amber site**.

## Verify and save

Check the **Amber site** NMI, current import/export prices and selected forecast band. See [verify the price source](Electricity-Providers#verify-the-price-source).

## Export Price Boost

Export Price Boost can increase the price signal used to decide when to export. The retailer’s actual feed-in rate continues to determine earnings.

Set an active time window, an offset, a minimum floor and an optional activation threshold. See the [field reference](#amber-electric-options--existing-installation).

**Anti-arbitrage guard:** Export Boost is capped to prevent the optimizer from importing electricity from the grid to charge the battery for later export at inflated prices. If real arbitrage is already profitable, the full boost applies.

## Chip Mode

During the selected hours, Chip Mode suppresses battery export below the configured price threshold.

## Field reference

### Amber Electric API key — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| API token | Found in the Amber app under Profile > Developer > API key. Or visit [https://app.amber.com.au/developers](https://app.amber.com.au/developers). | Saved/detected value or the form’s shown fallback |

### Select your Amber site — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Amber site | Choose the NMI at this address. Closed sites will not receive price updates. | Saved/detected value or the form’s shown fallback |

### Amber Electric options — existing installation

Export price boost and chip mode settings are in their own collapsible sections on this form. Each opens when that feature is enabled.

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Update Amber API token | Paste a new Amber API token to rotate it. Leave blank to keep your current token. | Fallback blank (see retention/clear rules) |
| Amber site | Use the value or available choice shown in this form; existing saved/detected values take precedence. | Saved/detected value or the form’s shown fallback |
| Force mode toggle after sync | After uploading a new tariff, briefly toggle operation mode to force immediate recalculation. Tesla only, causes a ~5 second interruption. | Saved/detected value or the form’s shown fallback |
| Sync TOU schedule automatically | When enabled, PowerSync uploads a new TOU tariff schedule to your battery every 5 minutes based on current Amber prices. | Saved/detected value or the form’s shown fallback |
| Amber price forecast | Predicted is balanced. Low assumes cheaper prices (more aggressive charging). High assumes expensive prices (more conservative). | Saved/detected value or the form’s shown fallback |
| Enable spike protection | Block automatic Smart Optimization grid charging during Amber spike or potential-spike intervals. Keep real prices for charts and cost accounting. Native tariff sync raises protected buy rates to discourage charging. This does not block household imports or manual Force Charge. | Saved/detected value or the form’s shown fallback |
| Enable Amber forecast confidence alert | Send a mobile notification when Amber predicted and High (higher-price) forecasts diverge significantly. Indicates the forecast spread is large and conservative scheduling may be preferable. | Saved/detected value or the form’s shown fallback |
| Forecast confidence threshold | Average price difference between Amber predicted and High forecasts that triggers the alert. Default 10 in the selected price unit. | 0.0–100.0; step 0.1 |
| Enable export price boost | Artificially increase sell prices during configured hours to encourage battery export during high-value periods. | Saved/detected value or the form’s shown fallback |
| Offset to add | Amount added to the actual Amber export price. Example: Amber 18c + Offset 5c = battery sees 23c. | 0.0–50.0; step 0.1 |
| Minimum floor | Floor price after offset. Example: Amber 12c + Offset 5c = 17c, bumped to Floor 20c. | 0.0–100.0; step 0.1 |
| Boost start time (HH:MM) | Use the value or available choice shown in this form; existing saved/detected values take precedence. | Saved/detected value or the form’s shown fallback |
| Boost end time (HH:MM) | Use the value or available choice shown in this form; existing saved/detected values take precedence. | Saved/detected value or the form’s shown fallback |
| Only boost above | Only apply boost when the actual Amber price (before boost) is at or above this value. Use 0 to always boost. | 0.0–50.0; step 0.1 |
| Enable chip mode | Suppress exports during configured hours unless price exceeds threshold. The inverse of export boost. | Saved/detected value or the form’s shown fallback |
| Chip mode start (HH:MM) | Use the value or available choice shown in this form; existing saved/detected values take precedence. | Saved/detected value or the form’s shown fallback |
| Chip mode end (HH:MM) | Use the value or available choice shown in this form; existing saved/detected values take precedence. | Saved/detected value or the form’s shown fallback |
| Price threshold | Allow exports only when the price is at or above this value during chip mode hours. | 0.0–200.0; step 0.1 |

### Amber API token — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| API token | Found in the Amber app under Profile > Developer > API key. Or visit [https://app.amber.com.au/developers](https://app.amber.com.au/developers). | Saved/detected value or the form’s shown fallback |
