# Amber Forecast Confidence

[Configuration index](Configuration) · [Battery connections](Battery-System-Setup)

**Amber Forecast Confidence** is a Smart Optimization setting for Amber users. It is **on by default** (from v2.12.2152).

Amber often forecasts export price spikes that never happen. With this setting on, the optimiser relies on those future spikes less, so it exports at a good price now instead of holding charge for a spike that may not come. It can occasionally miss a real later spike. It changes planning only, not your tariff prices or safety limits.

If you turned it off before, it stays off. Installs that never changed it now have it on.

It is a scheduling heuristic, not a measured probability or a guarantee of better returns. Exporting earlier can miss a higher price later. It does not guarantee a partial export now or reserve a fixed percentage for each outcome.

## Check whether forecast spikes happen

The **Amber forecast accuracy** card on the PowerSync dashboard shows whether Amber's forecast export spikes actually settled for you. Available from v2.12.1846.

- **Forecast spikes**, **Happened**, **Didn't happen** and **Hit rate** count the last 7 days. A spike is a forecast export price above your usual settled export price plus a margin of at least 10 c/kWh. It counts as happened when at least half of the forecast rise above that level settled.
- **1 h before** and **4 h before** compare the forecast Amber gave that long before each half hour. PowerSync records the forecast it actually used, following your Amber forecast type setting.
- The chart shows the last 48 hours: the settled export price, the forecast drawn at the time it predicted, and a dot on each forecast spike (green happened, red didn't).
- After 2 days and at least 3 forecast spikes, the card suggests a choice. If most spikes didn't happen, keep this setting on. If most did, turning it off lets the plan hold energy for them.

Tracking starts after you update, so allow a few days of normal prices. The same figures are in `sensor.power_sync_amber_forecast_accuracy`; its state is the 1-hour hit rate in percent. The card and sensor are information only and never change the plan.

## Enable it

- In Home Assistant, open PowerSync's Smart Optimization **Battery & Forecast Inputs** settings, or use the **Amber Forecast Confidence** configuration switch on the Smart Optimization device.
- In PowerSync Mobile, open **Smart Optimization → Settings → Battery & Forecast Inputs** and use the **Amber Forecast Confidence** switch. The control appears when the connected Amber installation advertises support.

Changing the switch saves the preference and requests a new plan when Smart Optimization is enabled. It does not turn on Smart Optimization or override Monitoring Mode, manual controls, reserves, Charge By Time or site limits. The saved setting survives reloads.

For notifications about disagreement between import estimates, see the [Amber forecast confidence alert](Provider-Amber#amber-forecast-confidence-alert).

## What changes in the plan

The active interval, actual intervals, non-positive export prices and prices within the ordinary-price band retain their valuation. Future export prices above the ordinary band have only their excess premium reduced:

`decision value = ordinary band + (forecast price − ordinary band) × 2^(−hours ahead / 1.5)`

Each original Amber interval receives one weight. Its five-minute optimizer slices retain the same value; its timestamp determines how far ahead it is. Filled gaps carry adjusted values without moving the provider's interval boundaries.

The ordinary band uses a duration-weighted median plus the larger of **10 c/kWh** or **three median absolute deviations**, capped at **$1/kWh**. Samples come from covered original source intervals in the available next 24 hours, excluding padding, duplicate coverage, flagged spikes and prices above $1/kWh. At least two ordinary source intervals are required. The **90-minute premium half-life** and ordinary-band rules are provisional risk settings, not empirically calibrated probabilities.

For example, with ordinary prices of 5 c/kWh, the band is 15 c/kWh. A $24/kWh forecast two hours away is valued at about $9.62/kWh for planning. A current $10/kWh opportunity retains its valuation. A sufficiently larger later forecast can still be worth waiting for. Solar replenishment, home demand, battery efficiency and constraints also affect the chosen schedule.

Displayed tariff prices, settlement rates, daily costs and actual export earnings retain their original values. This setting changes optimizer valuation only.

## Other optimizer settings

- **Profit Max:** the same confidence weighting applies. Profit Max does not extend this feature's half-life to twelve hours.
- **Cost Neutral:** budget accounting and export eligibility continue using the original tariff rates. Future budget coverage remains a forecast, not realised credit.
- **Spread Export:** slices within one source interval keep equal decision values. Different source intervals can receive different weights and remain separate export windows.
- **Export Boost and saving-session overlays:** these intentional adjustments apply after confidence weighting. Chip-mode thresholds retain their original price reference.
- **Import prices and Spike Protection:** retain their existing behaviour. This feature does not permit charging during a protected spike.

When this feature can apply, it replaces the existing Amber **export** confidence decay; it is not applied twice. Turning it off restores the existing export-decay behaviour, including the six-hour or Profit Max twelve-hour horizon. It does not disable all existing confidence decay.

## Enabled versus applied

Missing source timestamps/types, custom export-price overrides, or insufficient ordinary-price samples cause an explicit fallback to the existing export-decay policy. The switch can be enabled while the accepted plan reports `used: false` and a reason.

The Optimizer Current Action sensor (`sensor.power_sync_optimization_status`) exposes `amber_forecast_confidence_enabled` for the saved preference and `amber_forecast_confidence` for the accepted plan's diagnostics. Diagnostics include `enabled`, `used`, `reason`, the ordinary band when available, half-life, policy version and adjusted interval count. A settings change can precede completion of the next plan; accepted-plan diagnostics continue to describe the last accepted solve.

These attributes prove the planning policy, not a hardware command, acknowledgement or physical export. Use measured grid flow and the actual tariff to assess the result.
