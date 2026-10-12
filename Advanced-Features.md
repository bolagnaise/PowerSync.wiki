# Advanced Features

## AEMO Spike Detection (All Battery Systems)

Automatic battery discharge during AEMO wholesale price spikes for VPP participation (Globird, AGL, Engie).

### Tesla Powerwall

When prices exceed your configured threshold (e.g., $300/MWh):
1. Saves your current tariff configuration and operation mode
2. Uploads a spike tariff to trigger battery export
3. Restores original operation mode and tariff when the spike ends

### All Other Battery Systems (Sigenergy, FoxESS, Sungrow, GoodWe, AlphaESS, Solax Hybrid, ESY Sunhome, SAJ H2/HS2, Fronius Reserva, Neovolt/Bytewatt, SolarEdge)

Works with any battery system that supports force charge/discharge:

1. Detects when AEMO price reaches your configured threshold (e.g. $3000/MWh)
2. Forces battery to discharge to the grid
3. Sends push notification when spike starts
4. Restores normal operation when spike ends
5. Sends push notification when spike ends

**Monitoring Frequency:** Checks AEMO prices every 1 minute.

### Turning spike detection off

From **v2.12.1380**, saving **Spike Detection → off** blocks new AEMO spike discharge commands immediately. Saving the enable switch, NEM region, or spike threshold also reloads PowerSync automatically so the running handler uses the saved settings. In the mobile app, tap **Save Changes** after editing the switch.

If PowerSync already started a spike event, disabling the feature restores the tariff and operation mode it saved before that event. Tesla recovery also runs after a restart when spike detection is off. Failed restoration stays pending and is retried; PowerSync does not return Tesla to autonomous mode while its spike tariff still needs restoration. If the saved tariff is missing or invalid, check the warning log and restore the correct tariff in the Tesla app.

Monitoring Mode blocks new hardware commands and preserves pending recovery until control is permitted again. AEMO spike detection is separate from Amber Spike Protection and Price Spike Alerts. Turning it off does not stop ordinary Tesla tariff behaviour, Smart Optimization, or a user-started discharge.

---

## Solar Curtailment

Prevents paying to export solar during negative or near-zero export-value periods.

| Battery System | Behavior |
|----------------|----------|
| **Tesla** | Sets export to "never", restores to normal when prices recover |
| **Sigenergy** | Sets the Modbus export limit to zero export |
| **FoxESS** | Limits inverter output to zero export, restores when export value recovers |
| **GoodWe** | Sets the hybrid inverter export limit to zero export |
| **AlphaESS** | Writes the Modbus export-limit register; requires firmware export control enabled |
| **AC-coupled inverter** | Uses the configured AC inverter controller, usually load-following when home-load data is available |

**Load-Following Mode (AC inverter controllers):**
- Solar continues powering the house
- Battery still charges from solar
- Only grid export is blocked during negative prices
- Sigenergy and AlphaESS DC curtailment are zero-export paths rather than dynamic load following

---

## Spike Protection (Amber Only)

Prevents your battery from charging from the grid during Amber price spikes. When wholesale prices spike, your battery may see an arbitrage opportunity and charge from grid — this feature stops that.

When Amber reports a potential or active price spike, buy prices are overridden to ensure charging from grid is unprofitable during the spike.

---

## Export Price Boost

Artificially increases export prices sent to your battery system to trigger exports at lower price points. Useful when Amber export prices are in the 20–25c range where the battery's algorithm may not trigger exports.

| Setting | Description | Default |
|---------|-------------|---------|
| Enable Export Price Boost | Toggle on/off | Off |
| Price Offset (c/kWh) | Fixed amount added to all export prices | 0 |
| Minimum Price (c/kWh) | Floor for export prices | 0 |
| Activation Threshold (c/kWh) | Boost only applies at or above this value | 0 |
| Boost Start Time | When to start applying boost | 17:00 |
| Boost End Time | When to stop applying boost | 21:00 |

**Anti-arbitrage guard (v2.4.2+):** Export Boost is capped to prevent the optimizer from importing electricity from the grid to charge the battery for later export at inflated prices. If real arbitrage is already profitable, the full boost applies.

---

## Chip Mode

Suppress battery exports during configured hours (typically overnight) unless the price exceeds a threshold.

| Setting | Description | Default |
|---------|-------------|---------|
| Enable Chip Mode | Toggle on/off | Off |
| Start Time | When to start suppressing exports | 22:00 |
| End Time | When to stop suppressing exports | 06:00 |
| Price Threshold (c/kWh) | Allow exports only above this price | 30 |

---

## AC-Coupled Inverter Curtailment

Control AC-coupled solar inverters directly during negative pricing periods. Works with **any battery system**.

### Supported Inverter Brands

| Brand | Connection | Models |
|-------|------------|--------|
| **Sungrow** | Local network | SG series (string), SH series (hybrid) |
| **Fronius** | Local network | Primo, Symo, Gen24/Tauro, Eco |
| **GoodWe** | Local network | ET, EH, BT, BH, ES, EM series (hybrid) |
| **Huawei** | Local network | SUN2000 L1, M1, M2 series |
| **Enphase** | Local network | IQ Gateway, Envoy-S (microinverters) |
| **Zeversolar** | Local network | TLC series, Zeversolair Mini/TL |
| **FoxESS** | Local network | H1, H3, H3-Pro, H3 Smart, KH |
| **Solax** | Local network or HA entity | All generations (GEN2-GEN6) |
| **Sigenergy** | Local network | Grid export limit control |
| **AlphaESS** | Local network | Export-limit control |
| **SolarEdge** | Local Modbus or HA entity fallback | Active-power limit control |

### Load-Following Mode (v2.5.0+)

Most supported AC inverter brands support **load-following curtailment**. Instead of curtailing to zero export, the inverter output is limited to match your current home load. Solar continues powering the house and charging the battery — only grid export is blocked.

Load-following is applied automatically when home load data is available. If load data is unavailable, it falls back to zero-export.

Some paths are zero-export or native-limit only. Sigenergy and AlphaESS use export-limit registers, Enphase may use grid-profile fallback, and SolarEdge uses active-power percentage control.

A fast 30-second update timer re-applies the limit as home load changes, keeping the inverter in step with consumption.

For full per-brand setup instructions see **[AC-Coupled Inverter Curtailment](AC-Inverter-Curtailment)**.

---

## Push Notifications (v2.5.0+)

PowerSync sends push notifications to the mobile app for key events:

| Event | Notification |
|-------|-------------|
| AEMO spike start | Battery discharging during price spike |
| AEMO spike end | Normal operation restored |
| Automation action failure | Service call failed (e.g. charger unreachable) |
| Force mode timeout | Force charge/discharge timer expired |

Notifications require the mobile app to be connected and push notifications enabled.

---

## Free Electricity Periods (v2.5.0+)

When your electricity provider offers free electricity windows (e.g. Contact Energy Good Weekends/Good Nights in NZ), the optimizer automatically detects 0 c/kWh import intervals and prioritises charging during these periods.

During free electricity periods:
- The optimizer prefers charging actions
- The schedule chart reflects the expected rapid state-of-charge increase

---

## Powerwall Off-Grid Control (v2.12.0+)

Direct off-grid and reconnect control for Tesla Powerwall from the PowerSync mobile app and automations. Supports both Powerwall 2 and Powerwall 3 — PW3 islanding is the first known third-party implementation.

### Setup

**Powerwall 3:**
1. **Pair your Powerwall** — go to Settings > Battery Setup > Local Control > Pair Gateway and complete the [pairing process](Battery-System-Setup#powerwall-local-control-pairing)
2. **Off-grid controls** appear in Settings > Battery Setup > Local Control

**Powerwall 2:**
1. **Enter gateway IP** in Settings > Battery Setup > Gateway Connection
2. **Off-grid controls** appear automatically — no pairing needed

Both versions support the `powerwall_go_off_grid` and `powerwall_reconnect_grid` automation actions.

### Off-Grid Curtailment

When enabled, PowerSync can automatically take your Powerwall off-grid during negative price periods to avoid paying to export. This uses the same physical off-grid command as the Tesla app.

Enable in Settings > Battery Setup > Local Control > Off-Grid Curtailment.

Safety gates:
- **Minimum SOC floor** — won't go off-grid below this battery level (default 20%)
- **Daily duration cap** — limits total off-grid time per day (default 6 hours)
- Automatic reconnection when prices recover

### HA Services

| Service | Description |
|---------|-------------|
| `power_sync.powerwall_go_off_grid` | Physically disconnect from grid |
| `power_sync.powerwall_reconnect_grid` | Reconnect to grid |

### Requirements

- Tesla Powerwall 2 or 3
- **PW3**: Completed gateway pairing + PowerSync proxy token or Fleet API token
- **PW2**: Gateway IP and customer password (no pairing needed)
- Gateway reachable on your local network

---

## Demand Charge Management

Some electricity plans (particularly network tariffs and commercial plans) bill for your **peak demand** — the highest grid import recorded during any 30-minute window in a billing period, multiplied by a $/kW rate. PowerSync tracks your peak, forecasts the cost, and actively programs the LP optimizer to avoid making it worse.

### Setup

**Configure → Pricing → Demand Charge**

| Setting | Description | Default |
|---------|-------------|---------|
| **Enable demand charge tracking** | Master toggle — enables tracking, sensors, and LP penalty | Off |
| **Demand charge rate ($/kW)** | Your network's rate for peak demand | $10/kW |
| **Peak window start** | Start of daily demand measurement window (HH:MM) | 14:00 |
| **Peak window end** | End of daily demand measurement window (HH:MM) | 20:00 |
| **Demand charge days** | Which days the window applies — All Days / Weekdays Only / Weekends Only | All Days |
| **Billing cycle reset day** | Day of month when peak demand resets (1–31) | 1 |
| **Apply demand charge to** | Whether demand charges apply to imports, exports, or both | Buy Only |
| **Allow grid charging during demand windows** | When **off**, the battery will not charge from the grid while the peak window is active — even if prices are cheap | Off |
| **Apply artificial price during peak (Tesla only)** | Adds a $2/kWh uplift to TOU import prices during the window, reinforcing that Tesla firmware also avoids importing | Off |

Fixed supply charges are not demand charges. Configure **Daily Supply Charge** under **Configure > Optimization > Core Goals**, directly below **Cost Neutral**. Provider-specific legacy fields, such as AGL's monthly supply charge, remain available in that provider's pricing settings for compatibility.

---

### How the LP Optimizer Avoids Peak Demand

When demand tracking is enabled, the optimizer runs several layers of protection:

#### 1 — Import Price Penalty

Before each LP solve, PowerSync injects a price penalty into every 5-minute interval inside the demand window:

```
penalty ($/kWh) = demand_rate / 10
```

Example: $10/kW rate → $1.00/kWh added to every import slot in the window. The optimizer treats these slots as expensive and strongly prefers discharging or self-consumption over grid imports during the peak period.

#### 2 — IDLE Override

If the LP suggests holding the battery idle during a demand window (which would leave the house load on the grid), the executor overrides the action to **self_consumption**. The battery discharges to serve home load, keeping grid import near zero.

#### 3 — Pre-Peak Charge Completion

The optimizer adjusts charge windows to finish **1 minute before the demand window starts**. This ensures the battery enters the peak window at its target SOC, ready to discharge rather than still pulling from the grid.

#### 4 — Grid Charging Block

**Allow grid charging during demand windows → OFF** is the physical enforcement layer. Regardless of what the LP calculates, while the demand window is active:

- The battery **cannot charge from the grid**
- Force charge commands issued during the window are rejected with a warning
- This is a hard block — it applies even if prices are temporarily low inside the window

For Tesla Powerwall, PowerSync pre-arms this grid-charging block **1 minute before** the configured start so API confirmation time cannot carry charging into the billed period. Demand sensors, peak tracking, and cost calculations still use the exact configured start and end times, so configure the utility window without adding manual padding.

Turn this **on** only if you want the LP to be able to opportunistically charge during cheap slots inside the peak window (accepting some demand charge risk for a price arbitrage gain).

#### 5 — Tesla TOU Uplift (optional)

For Tesla Powerwall users, **Apply artificial price during peak** pushes a $2/kWh rate into the TOU schedule uploaded to the Powerwall. This makes Tesla firmware independently refuse to charge from the grid during the window — a belt-and-suspenders approach on top of the LP penalty.

---

### Sensors

| Sensor | Unit | Description |
|--------|------|-------------|
| `sensor.power_sync_in_demand_charge_period` | — | `True` when the current time is inside the configured demand window |
| `sensor.power_sync_peak_demand_this_cycle` | kW | Highest grid import recorded so far this billing cycle |
| `sensor.power_sync_demand_charge_cost` | $ | Estimated demand charge for the cycle (`peak_kW × rate`) |
| `sensor.power_sync_daily_supply_charge_cost` | $ | Daily supply charges accumulated so far this month |
| `sensor.power_sync_monthly_supply_charge` | $ | Fixed monthly supply charge configured for the plan |
| `sensor.power_sync_total_monthly_cost` | $ | Demand charge + supply-charge estimate for the current cycle |

The `peak_demand_this_cycle` sensor only tracks **grid imports** (exports don't count unless Apply to includes "Sell Only" or "Both").

The supply-charge sensors use the shared saved supply-charge values; they do not make those charges part of peak-demand calculation. The daily value can also be used by Cost Neutral when calculating the amount of export credit needed to offset today's costs.

---

### Recommended Configuration

For a typical 14:00–20:00 demand window on a plan like Ausgrid Peak Smart:

1. Set **Rate** to match your network's $/kW charge (check your bill — usually listed under "Network capacity charge" or similar)
2. Set the **window** to match your plan's peak period exactly
3. Leave **Allow grid charging during demand windows** → **Off**
4. If you have a Tesla Powerwall, enable **Apply artificial price during peak** as an additional safeguard
5. Set **Apply demand charge to: Buy Only** unless your plan also charges for peak exports

The dashboard Demand Charge card shows your current peak and estimated cost in real time.
