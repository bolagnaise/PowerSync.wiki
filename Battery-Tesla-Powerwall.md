# Tesla Powerwall

[Battery connections](Battery-System-Setup) · [Connection methods and sensors](Connection-Methods) · [Configuration index](Configuration)

Choose the battery during initial setup. Later, use **Settings > Devices & Services > PowerSync > Configure > Battery connection method & sensors** to choose its telemetry/control route. Edit connection details under **Configure > Tesla API connection**.

## Connection choices

When returning from Amber Smart Shift or another battery backend, complete **Configure > Change battery / control method > Tesla**, then choose your **Tesla energy site** from the connected account when prompted. The site must be saved before PowerSync reloads. For an entry already reporting a missing energy site, open **Configure > Tesla API connection** to select it again. Smart Shift mode control does not provide Tesla's Grid Export setting or Powerwall solar curtailment.

| Connection method | What this route provides |
| --- | --- |
| Configured Tesla provider | Telemetry and controls through the configured Tesla provider; API permissions and site capabilities still apply. |
| Home Assistant Powerwall integration — monitoring only | Monitoring and planning only; this route does not enable battery dispatch. |

Select one route for PowerSync. A second integration using the same device connection can cause conflicts; the companion-integration route is appropriate when that integration should own communications. See [source discovery and switching](Connection-Methods).

> **Don't want to run Home Assistant?** [PowerSync Cloud](https://powersync.cc/#cloud) is a fully hosted alternative ($4.99/month) for Tesla Powerwall users on Amber, GloBird, or Energy Locals. No local server needed — sign in with Tesla, pick your retailer, and PowerSync handles negative-price protection and AEMO spike export automatically. Includes iOS/Android apps and a real-time web dashboard.

PowerSync supports three methods for accessing your Tesla Powerwall via the Home Assistant integration. **Choose one** — you don't need all three.

### Option 1: PowerSync (recommended)

The easiest option. PowerSync is a registered Tesla Fleet API partner — when you sign in, Tesla authorizes PowerSync.cc to read your Powerwall data and send commands on your behalf. We never see your Tesla password.

| Pros | |
|------|---|
| **Managed energy API connection** | Uses the configured PowerSync Tesla provider |
| **Browser sign-in** | Open the URL shown by the setup form, approve Tesla consent and paste the returned token |
| **No Tesla developer account** | We're already a registered Fleet API partner |
| **No HA integration prerequisite** | Works without `tesla_fleet` installed |
| **Region discovery** | The provider detects the account region where a supported energy site is available |

**Setup:**
1. In Home Assistant, add the PowerSync integration. When asked which Tesla provider to use, choose **PowerSync (recommended)**.
2. Open this URL in any browser: https://api.powersync.cc/auth/start
3. Sign in with your Tesla account (Tesla shows a consent screen — approve the energy product scopes)
4. You'll get a token starting with `psync_` — copy it
5. Paste it back into the PowerSync setup form

The returned token authorizes this HA energy connection. Keep it private and use the provider/Tesla account security controls to revoke access when needed; deleting an HA entry alone is not proof of remote token revocation. Energy API access and the separate [HA optimiser access](HA-Optimiser-Access) are different requirements.

If your token gets invalidated for any reason (revoked, expired, etc.), Home Assistant will automatically prompt you to re-authenticate via the same flow.

### Option 2: Tesla Fleet API

Uses the Tesla Fleet integration and its configured developer/OAuth access. Check the upstream provider’s current requirements and pricing separately; this connection choice does not determine HA optimiser access.

**Setup:**
1. Install the official **Tesla Fleet** integration in Home Assistant
   - Settings > Devices & Services > Add Integration > "Tesla Fleet"
   - Follow the login flow (requires your own Tesla developer app)
2. PowerSync automatically detects your Tesla Fleet credentials
3. When PowerSync asks which provider to use, select **Tesla Fleet API**

### Option 3: Teslemetry

Third-party paid proxy. Use this if you prefer a managed service or already have a Teslemetry subscription.

**Setup:**
1. Sign up at https://teslemetry.com
2. Connect your Tesla account
3. Copy your API key
4. Choose **Teslemetry** in the PowerSync setup and paste your API key

### Negative prices in Tesla tariff sync

When TOU Sync is enabled, PowerSync sends signed import and export rates to Tesla. This includes negative retail rates from Amber, AEMO wholesale, and Flow Power after the selected plan's charges and adjustments. PowerSync Cloud's Tesla TOU Sync uses the same signed rates. The PowerSync price sensors and cost tracking also show the signed rates instead of replacing them with zero.

Tesla accepted and returned negative buy and sell rates in a short test on a configured Powerwall, then the original rate plan was restored. Whether the Powerwall charges or exports in a particular negative-price period still depends on its operational mode, site permissions, backup reserve, and Tesla's own forecast and control decisions. Use Savings (Time-Based Control) if you want Tesla's optimiser to act on the synced tariff, and check the Tesla app and PowerSync tariff sensor after a price update.

### Powerwall Local Control Pairing

Pairing is separate from the Tesla provider choice above. The provider gives PowerSync access to your Tesla energy site; pairing registers a PowerSync RSA key with Tesla so Home Assistant can send signed Powerwall gateway commands and read the richer BMS data used for local control and per-pack battery health.

For Teslemetry, update to v2.12.1480 or later before pairing. This fixes registration and verification through the selected Teslemetry connection; a separate Fleet API token or PowerSync broker connection is not required. Verification checks the key generated for the current attempt, so another registered client's verified key cannot complete it.

For PowerSync or direct Tesla Fleet API connections, use v2.12.1481 or later for the same current-key verification. An older registered client's state can no longer complete a new pairing attempt or hide verification of the new key. If affected, update PowerSync, restart Home Assistant and retry pairing using your existing provider connection.

Pairing is used for:

- Powerwall local control and gateway verification
- Off-grid / reconnect controls
- Off-grid curtailment
- Battery Health and per-pack capacity/SOC/SOH sensors such as `sensor.powerwall_1_capacity`
- Local gateway snapshots and faster local writes when a gateway IP is configured

**Before you start:**

- Finish the Tesla Powerwall setup using PowerSync, Tesla Fleet API, or Teslemetry.
- Make sure you can physically reach the Powerwall DC isolator.
- Optional: enter the Powerwall gateway IP during setup, or later in **Settings > Battery Setup > Gateway Connection** in the PowerSync mobile app. Pairing itself is cloud-based and does not need a gateway IP or customer password. The gateway IP enables LAN-only features such as live local polling, automated curtailment, and fast operation-mode writes.

**Pair from the PowerSync mobile app:**

1. Open the PowerSync app and connect it to your Home Assistant instance.
2. Go to **Settings > Battery Setup > Local Control**.
3. Tap **Pair Gateway**.
4. Tap **Start Pairing**.
5. Within the 2-minute pairing window, toggle the Powerwall DC isolator **OFF**, wait 10 seconds, then toggle it **ON** again.
   - **Powerwall 3:** the switch is on the left side of the unit, under the cover flap.
   - **Powerwall 2:** the switch is on the right side of the unit.
6. Wait for the app to show **Paired**. Home Assistant should also show `binary_sensor.power_sync_powerwall_local_paired` as on.

**Pair from Home Assistant:**

1. Open the PowerSync integration's entities in Home Assistant.
2. Press `button.power_sync_pair_powerwall_gateway`.
3. When the persistent notification asks for the physical-presence check, toggle the DC isolator **OFF**, wait 10 seconds, then **ON** again within the 2-minute window.
4. Wait for the success notification and confirm `binary_sensor.power_sync_powerwall_local_paired` is on.

**Re-pairing and unpairing:**

- If the site is already paired, pressing **Pair Powerwall Gateway** once only arms a 30-second confirmation. Press it again within 30 seconds to generate and register a new key. The old key stays valid until the new key is verified.
- Press `button.power_sync_unpair_powerwall_gateway` twice within 30 seconds to clear the stored key and return commands to the Tesla cloud path.
- Unpair clears PowerSync's saved local key; it does not remove authorization records from Tesla or the gateway. If pairing has never succeeded, there is no saved PowerSync key to clear. Teslemetry exposes separate authorized-client listing and removal endpoints; PowerSync's Unpair button does not call them.
- If pairing times out, press **Pair Gateway** again and repeat the DC-isolator toggle.

---

## Local battery power dispatch

Paired Powerwalls with a configured LAN gateway now use timed local battery power requests for Force Charge, Force Discharge and PowerSync optimiser dispatch. There is no extra switch. The existing Tesla control path remains the fallback when local access fails. After a possibly accepted local command, PowerSync requires the gateway to acknowledge a resume command before changing control paths; an uncertain release is reported as pending rather than starting competing controls.

Charging requests specify battery watts. Discharge requests target grid export, accounting for current home load and solar and respecting configured battery/site limits. Battery discharge can supply the house without exporting. Local dispatch does not rewrite the tariff, operating mode or permanent backup reserve. Monitoring Mode, external ownership, reserve, charge ceiling, grid-charge permission, demand protection and network export guards still apply.

Each hardware request lasts at most 30 seconds and is renewed only while Home Assistant has fresh local telemetry and control permission. Stop, normal-mode transitions, expiry and unload release dispatch. Restart recovery releases an old local command instead of replaying it. Check measured battery/grid power: a successful service response acknowledges a request and does not prove physical output. Firmware support varies; live charge/discharge and resume were verified on one Powerwall 3 site, not every Powerwall model or firmware.

Thanks to Scotty (`cool.scotty`) and Brett (Teslemetry). Scotty highlighted and tested the timed command. Sending solar to grid while charging only from otherwise clipped production is a useful further test scenario, not a verified outcome of this release.

## Editing API or vehicle tokens

In v2.12.1411 a token change can continue into older electricity-provider screens. Check the displayed provider before continuing, especially on a non-Amber plan. Do not submit Amber rates for a different retailer. Closing a connection flow does not guarantee earlier connection changes are undone; reopen **Electricity pricing & provider** to check the saved choice. See [current configuration limitations](Known-Limitations).


## Check the result

After saving connection changes, allow the integration reload to complete. Check fresh battery SOC, grid/solar/battery power and home-load readings for the selected site. Compare signs and totals with the vendor/upstream readings. Planning sensors can update on a monitoring route; that does not establish dispatch capability. Verify any permitted control separately using readback and measured power.

## Field reference

The tables use the current form labels and help text. They list the conditional field union: a field can be hidden for a different battery, provider, route or available integration. The instructions above explain those conditions. Existing saved/discovered values take precedence over fresh fallbacks. Rate units follow the provider; check the displayed currency/energy unit.

### Re-authenticate with PowerSync — reauthentication

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| PowerSync token | Use the value or available choice shown in this form; existing saved/detected values take precedence. | Saved/detected value or the form’s shown fallback |

### Re-authenticate Teslemetry — reauthentication

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Teslemetry API token | Use the value or available choice shown in this form; existing saved/detected values take precedence. | Saved/detected value or the form’s shown fallback |

### Tesla API connection — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Powerwall API provider | Controls how PowerSync reads and writes your Powerwall TOU schedule. PowerSync.cc is free and handles OAuth for you. | Fallback powersync |
| Vehicle API provider | Only needed if you want PowerSync to send commands to a Tesla vehicle (e.g. start/stop charging). Choose None if you only have a Powerwall or use BLE. | Fallback none |
| Force-discharge buy price ($/kWh) | Temporary Tesla import price during force discharge. Defaults to $0.55/kWh; this is a control signal, not your retail tariff. | Fallback 0.55; 0–99; step 0.01 |
| Force-discharge sell price ($/kWh) | Temporary Tesla export price during force discharge. Defaults to $25.00/kWh and must exceed the buy price; this is a control signal, not your feed-in tariff. | Fallback 25.0; 0.01–99; step 0.01 |

### Teslemetry API key — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| API token | Get a token from teslemetry.com. Paste the full token string. | Saved/detected value or the form’s shown fallback |

### Sign in with PowerSync — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| PowerSync token | Open the authorization URL displayed by the setup form in a browser, sign in with Tesla, and copy the psync_ token. Your Tesla credentials are never shared with PowerSync. | Saved/detected value or the form’s shown fallback |

### Select your sites — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Tesla energy site | The Powerwall or Solar site that PowerSync will control. If you have multiple Tesla sites, choose the one at this address. | Saved/detected value or the form’s shown fallback |
| Powerwall gateway IP address | Optional. Provides direct LAN access for live local polling and fast gateway writes — pairing handles authentication via RSA signing, no password required. | Fallback blank (see retention/clear rules) |
| Sync TOU schedule automatically | When enabled, PowerSync uploads a new TOU tariff schedule to your battery every 5 minutes based on current Amber prices. | Fallback On |
| Amber price forecast | Predicted is balanced. Low assumes cheaper prices (more aggressive charging). High assumes expensive prices (more conservative). | Fallback predicted |
| Enable battery export curtailment | Stop battery export when earnings fall below the configured threshold (negative earnings by default). This controls the battery/Tesla path only; supported DC solar curtailment has its own opt-in. | Fallback Off |
| Amber site | If you have multiple Amber NMIs, select the one associated with this Powerwall. | Saved/detected value or the form’s shown fallback |

### Tesla API connection — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Powerwall API provider | Controls how PowerSync reads and writes your Powerwall TOU schedule. PowerSync.cc is free and handles OAuth for you. | Saved/detected value or the form’s shown fallback |
| Vehicle API provider | Only needed if you want PowerSync to send commands to a Tesla vehicle (e.g. start/stop charging). Choose None if you only have a Powerwall or use BLE. | Saved/detected value or the form’s shown fallback |
| Powerwall gateway IP address | Optional. Provides direct LAN access for live local polling and fast gateway writes — pairing handles authentication via RSA signing, no password required. | Saved/detected value or the form’s shown fallback |
| Force-discharge buy price ($/kWh) | Temporary Tesla import price during force discharge. Defaults to $0.55/kWh; this is a control signal, not your retail tariff. | 0–99; step 0.01 |
| Force-discharge sell price ($/kWh) | Temporary Tesla export price during force discharge. Defaults to $25.00/kWh and must exceed the buy price; this is a control signal, not your feed-in tariff. | 0.01–99; step 0.01 |

### Tesla Powerwall settings — legacy token continuation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Electricity provider | Use the value or available choice shown in this form; existing saved/detected values take precedence. | Saved/detected value or the form’s shown fallback |
| Tesla Energy API provider | Use the value or available choice shown in this form; existing saved/detected values take precedence. | Saved/detected value or the form’s shown fallback |
| Tesla EV API provider | Use the value or available choice shown in this form; existing saved/detected values take precedence. | Saved/detected value or the form’s shown fallback |

### PowerSync token — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| PowerSync token | Open the authorization URL displayed by the setup form in a browser, sign in with Tesla, and copy the psync_ token. Your Tesla credentials are never shared with PowerSync. | Fallback blank (see retention/clear rules) |

### Teslemetry API token — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| API token | Get a token from teslemetry.com. Paste the full token string. | Fallback blank (see retention/clear rules) |

Paired LAN systems expose **Force Power** in kW on the generated dashboard and battery device. Zero selects the configured maximum. Charge kW is battery input; discharge kW is an export target, subject to the gateway battery ceiling and live home load/solar. Entity renames are supported.

A gateway can enforce a lower timed-dispatch limit than its nameplate rating. PowerSync learns a lower ceiling only from a matching typed out-of-range response, acknowledges resume, and retries once with fresh safety checks inside the original time window. If an explicit kW request still fails, PowerSync reports the failure rather than substituting a tariff that cannot enforce the selected power. Other local-access failures can use the existing fallback after confirmed release.

From v2.12.1487, Max discharge and larger-site optimiser export can start when the gateway explicitly reports an unset export limit. PowerSync first applies and verifies its configured export cap, retains that cap while discharge settles, then restores the original setting only if it still owns it. Missing, invalid or zero limits still block discharge. This does not increase the timed-command ceiling or guarantee a measured export rate.
