# Tesla Powerwall

Choose your route in [Battery connection method & sensors](Connection-Methods). Edit connection details under **Configure > Tesla API connection**.

## Connection choices

When returning from Amber Smart Shift or another battery backend, complete **Configure > Change battery / control method > Tesla**, then choose your **Tesla energy site** from the connected account when prompted. The site must be saved before PowerSync reloads. For an entry already reporting a missing energy site, open **Configure > Tesla API connection** to select it again. Smart Shift mode control does not provide Tesla's Grid Export setting or Powerwall solar curtailment.

| Connection method | What this route provides |
| --- | --- |
| Configured Tesla provider | Telemetry and controls through the configured Tesla provider; API permissions and site capabilities still apply. |
| Home Assistant Powerwall integration — monitoring only | Monitoring and planning only; this route does not enable battery dispatch. |

For the hosted service, see the [PowerSync Cloud guide](https://powersync.cc/guide/).

Choose one of these providers for the **Configured Tesla provider** route.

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
1. In the **Tesla API connection** form, select **PowerSync (recommended)**.
2. Open the authorization link shown in the form. Sign in to Tesla and approve the energy scopes.
3. Paste the returned `psync_` token into the PowerSync setup form.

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

When TOU Sync is enabled, PowerSync sends signed import and export rates to Tesla. This includes negative retail rates from Amber, AEMO wholesale, and Flow Power after the selected plan's charges and adjustments. The PowerSync price sensors and cost tracking also show the signed rates instead of replacing them with zero.

Whether the Powerwall charges or exports in a particular negative-price period still depends on its operational mode, site permissions, backup reserve, and Tesla's own forecast and control decisions. Use Savings (Time-Based Control) if you want Tesla's optimiser to act on the synced tariff, and check the Tesla app and PowerSync tariff sensor after a price update.

### Powerwall Local Control Pairing

Pairing is separate from the Tesla provider choice above. The provider gives PowerSync access to your Tesla energy site; pairing registers a PowerSync RSA key with Tesla so Home Assistant can send signed Powerwall gateway commands and read the richer BMS data used for local control and per-pack battery health.

Pair with the configured Teslemetry, PowerSync or Tesla Fleet connection. Verification checks the key from the current attempt. Use the existing provider connection if you need to retry.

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

**Start pairing from either device.**

- In PowerSync Mobile connected to Home Assistant, open **Settings > Battery Setup > Local Control > Pair Gateway** and tap **Start Pairing**.
- In Home Assistant, open the PowerSync entities and press `button.power_sync_pair_powerwall_gateway`. Wait for its persistent notification.

When prompted, turn the Powerwall DC isolator **OFF**, wait 10 seconds, then turn it **ON** within the two-minute pairing window. On Powerwall 3, use the switch under the flap on the left. On Powerwall 2, the switch is on the right. Wait for **Paired** or a Home Assistant success notification, then check that `binary_sensor.power_sync_powerwall_local_paired` is on.

**Re-pairing and unpairing:**

- If the site is already paired, pressing **Pair Powerwall Gateway** once only arms a 30-second confirmation. Press it again within 30 seconds to generate and register a new key. The old key stays valid until the new key is verified.
- Press `button.power_sync_unpair_powerwall_gateway` twice within 30 seconds to clear the stored key and return commands to the Tesla cloud path.
- Unpair clears PowerSync's saved local key; it does not remove authorization records from Tesla or the gateway. If pairing has never succeeded, there is no saved PowerSync key to clear. Teslemetry exposes separate authorized-client listing and removal endpoints; PowerSync's Unpair button does not call them.
- If pairing times out, press **Pair Gateway** again and repeat the DC-isolator toggle.

---

## Local battery power dispatch

Paired Powerwalls with a configured LAN gateway use timed local battery power requests for Force Charge, Force Discharge and PowerSync optimiser dispatch. There is no extra switch. The existing Tesla control path remains the fallback when local access fails. After a possibly accepted local command, PowerSync requires the gateway to acknowledge a resume command before changing control paths; an uncertain release is reported as pending rather than starting competing controls.

Charging requests specify battery watts. Discharge requests target grid export, accounting for current home load and solar and respecting configured battery/site limits. Battery discharge can supply the house without exporting. Local dispatch does not rewrite the tariff, operating mode or permanent backup reserve. Monitoring Mode, external ownership, reserve, charge ceiling, grid-charge permission, demand protection and network export guards still apply.

Each hardware request lasts at most 30 seconds and is renewed only while Home Assistant has fresh local telemetry and control permission. Stop, normal-mode transitions, expiry and unload release dispatch. Restart recovery releases an old local command instead of replaying it. Check measured battery/grid power: a successful service response acknowledges a request and does not prove physical output. Availability depends on your gateway and firmware. For fixed watts, percentage targets and native site limits, see [Advanced Powerwall controls](Advanced-Powerwall-Controls).

## Editing API or vehicle tokens

A token change can continue into electricity-provider screens. Check the displayed provider before continuing, especially on a non-Amber plan. Do not submit Amber rates for a different retailer. Closing a connection flow does not guarantee earlier connection changes are undone; reopen **Electricity pricing & provider** to check the saved choice. See [current configuration limitations](Known-Limitations).

## Check the result

Check the energy site, live SOC and grid/battery power. If using LAN control, confirm pairing and the gateway connection before testing an action. See [connection verification](Connection-Methods#verify-the-connection).

## Field reference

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

Force-discharge prices are configured under [Smart Optimization > Dispatch behaviour](Optimization-Settings#tesla-force-discharge-prices).

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Powerwall API provider | Controls how PowerSync reads and writes your Powerwall TOU schedule. PowerSync.cc is free and handles OAuth for you. | Saved/detected value or the form’s shown fallback |
| Vehicle API provider | Only needed if you want PowerSync to send commands to a Tesla vehicle (e.g. start/stop charging). Choose None if you only have a Powerwall or use BLE. | Saved/detected value or the form’s shown fallback |
| Powerwall gateway IP address | Optional. Provides direct LAN access for live local polling and fast gateway writes — pairing handles authentication via RSA signing, no password required. | Saved/detected value or the form’s shown fallback |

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

Max discharge and larger-site optimiser export can start when the gateway explicitly reports an unset export limit. PowerSync first applies and verifies its configured export cap, retains that cap while discharge settles, then restores the original setting only if it still owns it. Missing, invalid or zero limits still block discharge. This does not increase the timed-command ceiling or guarantee a measured export rate.
