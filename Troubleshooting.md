# Troubleshooting

Match the symptom to the battery connection, vehicle or provider you actually use. Check the event time and timezone against the data you share. For basic connection setup, start in [Configuration](Configuration) or the [battery directory](Battery-System-Setup).

## General

| Symptom | First check |
| --- | --- |
| PowerSync or its entities are unavailable | Check its entry under **Settings > Devices & services**, then check **Settings > System > Repairs** and the first relevant startup error. Review the current release notes and [update through HACS](Updates-and-Maintenance#update-manually) if you are on an older build. |
| Startup waits on network export checks | Review startup logs and confirm the network source is available. Slow plan solving can run in the background while export checks remain active. |
| Startup logs show `KeyError: 'power_sync'` or an entry-ID `KeyError` | Update through HACS and restart before troubleshooting this older startup-order error. Keep saved Powerwall restoration records and pairing. If it recurs, keep the first traceback. |
| A Tesla Fleet-dependent feature is unavailable | Check the Tesla Fleet entry for setup errors. PowerSync can load independently, but routes using Fleet still need its entities and authorization. |
| Provider token is invalid or tariff sync fails | Check the selected provider and site, reauthenticate through its normal flow if requested, and keep the relevant failed sync line. |
| GloBird portal sensors are missing or old | Allow a portal refresh. If sensors remain unavailable, check the credentials and log the refresh error. After changing provider, you can remove the old Pricing device from **Settings > Devices & services** once it is inactive. [GloBird](Provider-GloBird) |

### Connecting read-only support

For a one-ticket session, open **Support** in the PowerSync dashboard as a Home Assistant administrator. Leave **Allow ongoing support** off.

1. Paste the investigator's **Support invitation** from your private ticket. Use **Choose what to share** to review the selected feeds, history and duration. The default selects all six feeds for one hour without past history. HA Recorder history is a separate choice.
2. Select **Get pairing code**, then **Copy pairing code**, and send it in the same private ticket.
3. When **Review and approve** appears, check the investigator, reporter, ticket, matching phrase, scope and processing policy. Choose **Approve read-only access** only when they match. Complete approval within the displayed setup window.
4. Use **Cancel setup** before approval or **Stop support access** when finished. A Home Assistant restart or integration unload ends a temporary live session.

A pairing code prepares the review. Sharing starts only after you approve it. Keep codes in the private ticket and request a fresh invitation if the previous one is expired or used. [Home Assistant support](https://github.com/bolagnaise/PowerSync/blob/main/docs/remote-support.md#share-diagnostics)

### Battery grid charging blocked by retained EV headroom

`Cloud tariff charging cannot reserve shared EV headroom` can indicate PowerSync still reserves capacity because it cannot establish the outcome of an earlier EV command. Read the credit-use and no-wake limits for **Recover EV charging headroom** before using it. If recovery fails, the reservation remains. Share the result and time in your ticket. [Recover EV charging headroom](Services-Reference#ev-headroom-recovery)

## Optional read-only remote support

Use **Local diagnostics and recording** for a local download or to manage recording. Persistent recording is opt-in and can enter Home Assistant backups. A separately approved archive can remain readable for up to 24 hours even if Home Assistant is offline. Use **Revoke shared archive** to stop that access. **Cleanup pending** means local sharing has stopped and central cleanup still needs confirmation. The displayed policy covers copies that a recipient already received.

For ongoing support and optional private testing, use [Ongoing HA diagnostics](Ongoing-HA-Diagnostics).

## Tesla Powerwall

| Symptom | What to verify |
| --- | --- |
| No sites found | Reauthenticate in the PowerSync flow if using PowerSync sign-in. For Fleet or Teslemetry, check the companion integration and the Tesla account linked to it. |
| `token_revoked` or `reauth_required` | Complete PowerSync's reauthentication under **Settings > System > Repairs**. Use the new `psync_` token from that flow. A working PowerSync session or restart cannot renew revoked Tesla authorization. |
| Token is rejected | Check that the complete token was copied from the success page. After a region move, reauthentication can refresh the cached region. Keep tokens out of reports. |
| `native_capacity_unavailable` | Check whether the gateway supplies a fresh battery power rating. Share the existing `admission denied: reason=... diagnostics=...` log line. Avoid extra force tests for this check. |
| Force discharge failed and the toggle is still active | Check Battery Mode for `command_status: restore_pending` and `physical_effect: unverified`. Follow the restoration steps below. |
| `Gateway returned no DeviceControllerQuery data` | Check the gateway address and current router lease if Device, Firmware and Network also have no data. A missing reading is different from a rejected pairing key. |
| GloBird tariff has the wrong window or export value | For Tesla-managed tariff routes, check the Tesla plan and any stale Custom TOU fallback. Check the written GloBird plan, preset, base feed-in rate, premium allowance and control owner. [GloBird](Provider-GloBird) |

Use the [Tesla Powerwall setup guide](Battery-Tesla-Powerwall) for connection and pairing.

### Native Max recovery and Gateway pairing

Complete **Restore Normal** before re-pairing, unpairing or changing the gateway address. PowerSync can block these changes while cleanup is pending, including after a restart or if cleanup starts during pairing.

If the log says `Native Max cleanup belongs to another paired identity`, keep the saved recovery record. An expired native charge can release its reservation if the original owner is proven and current settings, tariff and physical readings confirm cleanup. Mode and reserve must already be released. Uncertain writes, missing ownership or failed readback keep recovery pending. Discharge requires its own matching pairing checks. Contact support if the warning persists. [Keep pairing settings during Native Max recovery](https://github.com/bolagnaise/PowerSync/blob/main/docs/powerwall-local-dispatch.md#keep-pairing-settings-during-native-max-recovery)

### Automatic discharge refuses with `native_export_rule_invalid`

Automatic can proceed when valid gateway and Tesla cloud responses omit the previous Grid Export preference. It still needs a confirmed export cap and explicit battery export permission. A malformed or unreadable response, or a write without confirmation, holds forcing. If no original preference was available, the accepted export selection stays in place. PowerSync still checks restoration of mode, reserve, tariff and temporary export limits.

### Pending restore after reload in Monitoring Mode

An unfinished restore can complete its already-owned cleanup after restart, even in Monitoring Mode. Ordinary tariff syncing and new optimization actions stay blocked while monitoring. Leave saved recovery data intact until restoration is confirmed.

### Max restore remains pending or changing the control method fails

A countdown at zero or a message saying settings were restored can still leave PowerSync waiting for physical settling. New commands and control-method changes wait for required verification. Keep the first restore or tariff upload error, any Repairs incident, Battery Mode attributes and measured Battery Power and Grid Power. Share logs from the original attempt through the settling period, including `Native Max restore was not confirmed` or `Unable to read tou settings payload` if present. Keep recovery records intact.

An explicit HTTP 429 can retry after the provider cooldown. A timeout after submission or an accepted write without matching readback remains unresolved. A request refused before submission has no uploaded tariff to verify.

### Automatic export stops during the control handoff

PowerSync requires fresh gateway readings and a confirmed limit before forcing export. If limit confirmation took too long, PowerSync refreshes the readings before continuing. A changed limit or unavailable reading keeps export blocked. For a report, include Battery Mode and about five minutes of logs on either side of the stop.

### Tesla tariff rate limiting

A Tesla or Teslemetry `429` means the tariff upload was rejected. Normal sync, forcing and restore share the site's provider cooldown. PowerSync checks that a deferred request still applies before retrying. Expired force commands stay expired. Verify tariff readback and measured power after any accepted upload. Other clients can consume the same tariff allowance, independent of your Amber API key. [Teslemetry API limits](https://teslemetry.com/docs/getting-started/api)

For Amber prices, check REST fetch results after a WebSocket fallback. For Tesla tariff retrieval, a `tariff_rate` 404 can be followed by a successful `site_info` fallback.

### Tesla integrations fail after a PowerSync update

If Fleet, Teslemetry or Tessie fails at startup with `cannot import name 'CurrentVehicleState' from 'tesla_protocol.command.vehicle_pb2'`, check **Settings > System > Repairs** for a shared Tesla library conflict. An old package can persist after a normal restart.

1. Update PowerSync through HACS and make a Home Assistant backup.
2. If Repairs confirms the conflict on Home Assistant OS, run `ha core rebuild` from **Terminal & SSH**. For Container, recreate it from the same official image and retain the configuration volume. For other installations, restore the Python environment appropriate to your Home Assistant version.
3. After startup, check the affected integration and its entities. If setup still fails, include the first full traceback and the Home Assistant and PowerSync versions in your report.

Avoid manually pinning shared Tesla and protobuf libraries across Core versions. A cleared repair verifies dependencies. Check authentication and controls separately.

### Native Max restoration stays pending

In PowerSync-managed Amber tariff sync, cleanup uses fresh Amber prices. It can retry a normal schedule when the readback still shows the same session's force tariff or a recognized normal Amber tariff. Unknown ownership, other tariff changes or unverified settings can keep the record pending. Let cleanup retry and capture the first matching startup error if it persists.

## Powerwall local charge or discharge is not acknowledged

Fixed-kW requests require acknowledged local dispatch. **0 / Max** can use a tariff fallback, so Max can operate even when fixed-power control is unavailable. A fresh reading at the SOC ceiling blocks further charge requests. Local power and site limits can reduce the achievable rate.

For a failed command, collect the matching `Battery dispatch ... gateway error` line if present, the target watts and duration, firmware and the restoration outcome. Compare live Battery Power and Grid Power. For `Local dispatch telemetry aged out before command` or `Fixed output telemetry aged out before submission`, collect the renewal error and exception. A short remaining dispatch window can time out and release control before another request is sent. [Troubleshooting renewal timing](https://github.com/bolagnaise/PowerSync/blob/main/docs/powerwall-local-dispatch.md#troubleshooting-renewal-timing)

For **Spread Import**, compare the target to total grid import including home and EV use, then check gateway charge input, site import limit, SOC cap and demand. [Total grid import during Spread Import](https://github.com/bolagnaise/PowerSync/blob/main/docs/powerwall-local-dispatch.md#total-grid-import-during-spread-import)

## Powerwall cannot switch from Local V1R back to Tariff

Selecting **Tariff** first attempts local restoration. When required, it can use Tesla access to restore grid-charging permission for the same paired gateway after outstanding local writes expire and local resume is acknowledged. Cloud recovery must read back the restored permission explicitly. Keep the debug log around the attempt, including whether local resume or permission confirmation failed. [Returning to Tariff after failed Local V1R setup](https://github.com/bolagnaise/PowerSync/blob/main/docs/powerwall-local-dispatch.md#returning-to-tariff-after-failed-local-v1r-setup)

## Grid Charging is On but Local V1R says disabled or unknown

A valid native configuration can omit the disallow flag when grid charging is allowed. An invalid or failed configuration read leaves permission unknown. Check the native permission and capture the refusal reason, such as `software_import_limit_requires_local_control`, `ev_demand_requires_local_control` or `charge_soc_limit_reached_or_unknown`. Keep site and EV limits in place while checking the cause. [Grid charging and fresh evidence](https://github.com/bolagnaise/PowerSync/blob/main/docs/powerwall-local-dispatch.md#grid-charging-and-fresh-evidence)

## Tesla BLE EV Charging

Check the configured provider, the exact paired bridge, **BLE Connection** and **BLE Status**. If a bridge exposes both connectivity statuses, PowerSync checks both when using BLE to confirm vehicle presence. A user-disabled BLE connection stays off. A disconnected bridge with the connection enabled may still wake the car. Both mode can use the exact native fallback when eligible. An uncertain Start or Stop retains its recovery hold.

Compare the timestamps for charging state, battery level and measured current or power. A fresh SOC, Wi-Fi connection or legacy **Last update** cannot renew stale charging power. A newer disconnect can invalidate old presence and charging reports. Smart Schedule can remain active while waiting or paused, so check the controller reason and measured draw. [Tesla BLE reliability](Tesla-BLE-Reliability) · [Charging-power freshness](https://github.com/bolagnaise/PowerSync/blob/main/docs/tesla-ble.md#tesla-ble-charging-power-freshness)

### Recovery times out after restarting a sleeping-car bridge

Use the procedure for your exact firmware family and available providers. Supported stock resets use restart proof and fresh independent vehicle settings. BLE-only recovery uses the compatible companion and requires the original binding, the entire affected vehicle inventory and fresh producer-correlated stopped, zero-current and zero-power proof. An HA update alone does not rebuild a bridge or clear a retained command. Keep the original identity, pairing and recovery records. [Tesla BLE command recovery](https://github.com/bolagnaise/PowerSync/blob/main/docs/ev-command-recovery.md#tesla-ble-stop-recovery)

If Stop recovery returns `retained_recovery_scope_changed` after a Start was proved never sent, update to PowerSync v2.12.1783 or later and restart Home Assistant. Run **Inspect BLE recovery status** to choose the action for the remaining history. Keep the existing bridge pairing and recovery records so PowerSync can match the saved proof.

For a persistent hold, share the refusal reason and logs around ordinary charging activity. The recovery route can depend on whether native readback is permitted and may use provider credits. A restart, fresh presence or accepted Wake by itself does not resolve an uncertain command. [Recovering uncertain charging commands](https://github.com/bolagnaise/PowerSync/blob/main/docs/tesla-ble.md#recovering-uncertain-charging-commands)

## Tesla Fleet and Teslemetry EV charging

From v2.12.1770, an active Smart Schedule can retry an interrupted charge when
fresh readings for the same Tesla show it has stopped and is drawing near-zero
current or power, even if another provider still has an older charging status.
Recent conflicting readings or continued draw keep the retry on hold. The
schedule, site limits and normal Tesla start confirmation still apply.

An uncertain command can hold new Start and current changes even when direct provider controls still work. PowerSync can still admit a cleanup Stop for the same bound vehicle after a session expires or reloads. An accepted Stop still needs fresh stopped readings to confirm its physical result. The original command and its finite deadline are retained for recovery. If provider commands fail, share the existing exception at its timestamp. [Native Tesla charge recovery](https://github.com/bolagnaise/PowerSync/blob/main/docs/ev-command-recovery.md#recover-native-tesla-charging-after-a-lost-response)

### Pedro BLE current setting accepted but charging remains held

For a Pedro bridge, **Current limit sample** can confirm an unchanged current setting when **Charging amps** has not changed. The sample must belong to the same ESPHome device as **Charging amps**. A unique sample with an added device-name prefix can also be matched. Update the original companion configuration following the BLE setup guide and keep its identity and keys. A general update timestamp or power reading cannot confirm this setting. Existing recovery holds still need the documented procedure. [Unchanged current settings on Pedro bridges](https://github.com/bolagnaise/PowerSync/blob/main/docs/tesla-ble.md#unchanged-current-settings-on-pedro-bridges)

## Tesla EV charging through Tessie

If a completed session keeps waking the car or battery preservation stays active, check fresh EV, battery and grid readings and the latest Tessie command result. Update an older integration if needed. An unresolved recovery hold cannot be cleared by a completed status alone. [EV charging](EV-Smart-Charging)

## Manual Hold SoC and EV battery preservation

A manual Hold SoC takes priority over optimizer actions, including EV battery preservation. Its expiry stays in effect during optimizer cleanup. The EV Battery Hold setting can remain enabled during the manual hold. [Controls and automations](Controls-and-Automations)

## Fronius simple-mode curtailment after restart

Fronius restart recovery checks the saved inverter identity, its previous normal setting and fresh registers before resuming price and battery decisions. A user cap or a missing restore record needs review before adopting control. Keep the saved record if restoration fails and verify measured output before treating a limit as active. [Fronius](Battery-Fronius) · [Curtailment](Curtailment)

## FoxESS

For a failed TCP connection, check the inverter IP, firmware, port and Modbus slave ID. H3 Smart can appear on your LAN as an Espressif device. Override the model at setup when detection chooses the wrong family. [FoxESS setup](Battery-FoxESS)

## Sigenergy

If direct Modbus is refused, check with the installer that local Modbus access is enabled. For a cloud connection that rejects authentication without a Device ID, follow the cloud connection instructions for that route. [Sigenergy setup](Battery-Sigenergy)

## GoodWe

- For direct connections, check the configured IP and matching port for the selected method. Some grid-only models provide no battery control. If a Wi-Fi dongle times out, check its network connection or consider a supported LAN connection. [GoodWe](Battery-GoodWe)
- For a Home Assistant connection that starts unavailable, check the upstream GoodWe sensors and EMS controls. Battery commands wait for both.
- If DC curtailment stays **Pending**, check fresh site meter data and the selected actuator. An accepted limit alone does not prove export is below the verification threshold. If an ESA still exports, ask the installer to verify the meter/CT and grid-connected power limit. [Curtailment](Curtailment)

## Sungrow

Check the enabled Modbus connection, IP, TCP port and slave ID for the selected profile. When separately controlling a Sungrow AC inverter, use the correct separate slave ID and connection. [Sungrow](Battery-Sungrow) · [AC inverter curtailment](AC-Inverter-Curtailment)

## Solax

Check the IP, Modbus TCP port and write permissions if a connection or restoration fails. For the Home Assistant entity route, confirm the SolaX Modbus integration and required entities are available. [Solax](Battery-Solax)

## SolarEdge

| Symptom | Check |
| --- | --- |
| Host or connection is missing | For direct inverter control, check the host, port, Unit ID, firmware and active-power permissions. Entity fallback needs the prefix for the writable power-limit entity. |
| Battery or site readings are stale | Check the original HA solar, grid, battery and load entities. Live flow requires reports within two minutes. A constant value can be fresh if the source keeps reporting it. |
| Overnight solar appears during discharge | Check SolarEdge inverter DC and battery DC power entities for all attached batteries. PowerSync uses them to separate PV from battery discharge. |
| Storage control or Hold SOC is unavailable | Verify writable storage mode and power-limit controls. A writable reserve setting is needed for reserve control. |
| Export continues after curtailment | Check fresh active-power-limit readback and site power. If the limit is at zero and export continues, check firmware, permissions and grid profile with your installer. |

[SolarEdge setup](Battery-SolarEdge) · [AC telemetry](SolarEdge-AC-Telemetry) · [Control recovery](SolarEdge-Control-Recovery)

## Neovolt / Bytewatt

Check the upstream telemetry and writable dispatch entities if setup or force control fails. A stack that stays at 0% or `unavailable` can have a lost upstream Modbus session. Recover that connection before balancing. With independent stack balancing, the higher-SOC stack can show **No Battery Charge** while the lower stack catches up. Reserve control needs a supported cutoff SOC entity. [Neovolt](Battery-Neovolt)

## Anker Solix

For X1 direct control, check Modbus TCP, LAN address and third-party control permissions. Parallel systems need a supported aggregate from the official Home Assistant bridge or can use the custom telemetry/planner route. The official bridge needs writable operating mode, battery power direction and setpoint entities for control. For the separate cloud bridge, check account/session freshness and the available owner presets. [Anker Solix](Battery-Anker-Solix)

## OCPP Chargers

Check that the OCPP integration is connected, the charger is available and the intended vehicle is bound. Set a battery-level sensor for a compatible single-charger setup whose vehicle level is unknown. With multiple chargers, PowerSync requires an unambiguous source.

A managed start needs an accepted transaction current limit. An idle number showing a saved setting does not confirm that the charger accepted a transaction limit. Failed current-limit attempts retry after a cooldown. Repeated Start or Stop failures can trigger a separate circuit breaker. Check current OCPP and PowerSync logs before retrying. [EV charging](EV-Smart-Charging)

## Octopus Energy

Check the account's tariff code and GSP region, then check the latest price data. For Saving Sessions, confirm Direct API account setup or the selected BottlecapDave entity is updating. If the log shows a BottlecapDave async thread error, check the installed PowerSync version and keep the matching traceback if it recurs after an update.

Tariff sync updates prices on Tesla. Smart Optimization owns separate charging decisions. For unexpected cycling, collect the exact slots, price, SOC, Battery Power, Grid Power and Battery Mode for one normal event. [Octopus Energy](Provider-Octopus)

## EPEX Day-Ahead

Check the bidding zone and day-ahead availability for missing or shifted prices. Check surcharge and tax for import prices. Use the configured fixed export rate or a suitable export price entity for export valuation. [EPEX Day-Ahead](Provider-EPEX)

## Smart Optimization

| Symptom | Check |
| --- | --- |
| Missing forecast or stale schedule | Verify the timestamp and availability of the tariff and forecast inputs. Use **Refresh Now** where offered in the connected mobile app. Check the next solve and source errors. |
| Plan exists but automatic control is inactive | Check **Monitoring Mode**, selected optimization mode, ownership, access and recovery status. |
| A force-mode cost looks unusual | See whether a temporary tariff or rate override is active and compare with the normal prices after cleanup. |
| GloBird planned charging conflicts with the written window | Compare the tariff schedule sensor and the actual configuration. For a Tesla-managed route, refresh the Tesla tariff baseline if stale. |
| Profit Max appears to have little effect | Check the base rates, premium allowance, solar/load forecast, SOC floor and site limits. |

[Optimization settings](Optimization-Settings) · [Dashboard](Dashboard-Setup)

### ChatGPT connection storage

PowerSync checks the optional ChatGPT connection at startup when that explanation provider is selected. It saves a new connection when you continue with ChatGPT. If `ChatGPT connection unavailable during setup: storage_unavailable` appears, share any matching Home Assistant storage errors. The warning can leave explanations unavailable while the integration loads.

## Optimiser access and recovery

Open **HA optimiser access** under the integration's **Configure** menu. Check pairing, refresh access and use **Resume optimisation** only when requested and restoration is complete. A rejected mobile enable request leaves the toggle unsaved. Cloud sign-in is separate.

When access ends, PowerSync pauses new automatic actions and restores controls it owns. If an old EV session remains active after a restart and ownership is uncertain, use the charger's normal manual stop. Keep the charger configured while recovery is pending. [HA optimiser access and recovery](HA-Optimiser-Access#optimiser-access-and-recovery)

## Configuration flow limitations

Check [configuration limitations](Known-Limitations) if a field is missing, a Tesla token edit opens an unexpected provider screen or a brand switch was closed before validation.

## Amber Smart Shift battery control

For a mismatched site, login failure, held command or pending restoration, use [Amber Smart Shift troubleshooting](Amber-Smart-Shift#troubleshooting). Existing external overrides can remain in effect during recovery.

## Mobile App

Check the active connection and server address. From the phone, verify that the same address can reach Home Assistant. If the token is invalid, generate a new Home Assistant long-lived access token and retest. [Mobile connection](Mobile-App#home-assistant-connection)

## Debug Logging

For a report, include the loaded PowerSync version, battery or EV route, provider plan and event timestamp with timezone. Collect about five minutes of logs before and after one normal occurrence. Compare device or vehicle state, command results and measured power at the same time. Remove tokens, keys and identifying network details before sharing.

To enable detailed PowerSync logging, add this under your existing logger configuration in `configuration.yaml` and reload with a Home Assistant restart:

```yaml
logger:
  logs:
    custom_components.power_sync: debug
```

On Home Assistant OS, use **Settings > System > Logs** or `ha core logs`. The log file path depends on your installation and logging setup. For a scheduled Tesla retry, include `Tesla Start withheld` and its reason if present. It describes a pre-command stop. A command already sent needs its result and follow-up readings. Turn debug logging back off after capturing the issue.

## Support diagnostic feeds

If reviewing an ongoing invitation fails, follow the displayed reason and keep the current setup identity. See [Ongoing HA diagnostics](Ongoing-HA-Diagnostics#revoke-access-or-get-help). If the Support card still shows `404: Not Found` after startup, share the support startup warning in your ticket.

**Recorded control observations** and **Structured diagnostic events** can include Tesla Fleet preparation, vehicle-binding checks and report timestamps while recording or an approved session includes those feeds. Use ordinary charging activity to gather this evidence. These reads do not wake the car or issue commands. [Support scopes and diagnostics](https://github.com/bolagnaise/PowerSync/blob/main/docs/remote-support.md)
