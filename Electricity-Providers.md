# Electricity Providers

## Supported Providers

| Provider | Country | Pricing Type | API Auth Required |
|----------|---------|--------------|-------------------|
| **Amber Electric** | Australia | Dynamic 30-min | API Token |
| **Flow Power** | Australia | AEMO Wholesale | No |
| **Globird / AEMO VPP** | Australia | Static + Spike Detection | No |
| **Octopus Energy** | UK | Dynamic 30-min | No (public API) |

---

## Amber Electric (Australia)

Dynamic 30-minute pricing. Prices update every 5 minutes.

**Setup:**
1. Get an API token from [app.amber.com.au/developers](https://app.amber.com.au/developers)
2. Select **Amber Electric** during PowerSync setup
3. Enter your API token
4. Select your Amber site

---

## Flow Power / AEMO (Australia)

Uses AEMO wholesale pricing directly — no API token required. Prices update every 30 minutes. You can optionally provide an Amber API token for enhanced pricing data.

---

## Globird / AEMO VPP (Australia)

Static pricing with AEMO spike detection for VPP participation. No API token required. See [Advanced Features](Advanced-Features) for details on automatic discharge during price spikes.

<p align="center">
  <img src="images/app-provider.png" alt="GloBird Provider Settings" width="250"/>
</p>

---

## Octopus Energy (UK)

Full support for UK users with Octopus Energy dynamic tariffs. No API token required — uses the public Octopus pricing API.

### Supported Products

| Product | Description |
|---------|-------------|
| **Agile Octopus** | Dynamic half-hourly pricing based on wholesale rates |
| **Octopus Go** | EV tariff with cheap overnight rates (00:30-05:30) |
| **Octopus Flux** | Solar/battery optimized import/export tariff |
| **Octopus Tracker** | Daily wholesale price tracking |

### Features
- Half-hourly pricing (same 30-minute resolution as Amber)
- Automatic TOU sync to Tesla/Sigenergy
- Regional pricing via GSP (Grid Supply Point) selection
- Negative price handling
- Export rates (Agile Outgoing and Flux)

### Configuration
1. Select **Octopus Energy (UK)** as your electricity provider
2. Choose your **product** (Agile, Go, Flux, Tracker)
3. Select your **GSP region** (A-P) — find this on your Octopus bill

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
