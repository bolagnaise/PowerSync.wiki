# Troubleshooting

[Configuration index](Configuration) · [Battery connections](Battery-System-Setup)

## General

### Connecting read-only support

Open **Support** in the PowerSync dashboard as a Home Assistant administrator.
From v2.12.1671, setup has three clear steps and refreshes automatically while
this card is open. Update through HACS and restart Home Assistant.

Paste the invitation from your private ticket into **Support invitation** and
select **Get pairing code**. Use **Copy pairing code** to send the code in that
same ticket. **Choose what to share** lets you change the selected categories,
history range and access duration before preparing the code.

When **Review and approve** appears, check the investigator, reporter, ticket,
matching phrase, sharing scope and expanded processing policy. Tick consent and
select **Approve read-only access**. Claiming a code alone grants no diagnostic
access. Pairing and approval must finish within 30 minutes of getting the code;
this is a time limit, not a required wait. An expired or already-used invitation
requires a fresh invitation from support. A failed preparation returns to the
invitation form so you can retry.

Use **Cancel setup** before approval or **Stop support access** after approval.
Optional local recording and downloads are under **Local diagnostics and
recording**. A separately shared archive has its own **Revoke shared archive**
button, which remains available after live access ends. The selected session
deadline still applies.

Older support captures can show power readings as unavailable even when HA has
a valid number. From v2.12.1665, diagnostics correctly handle HA's standard power
units. Update and collect a new capture before interpreting that older diagnostic
output as an equipment outage.

### Battery grid charging blocked by retained EV headroom

If charging reports `Cloud tariff charging cannot reserve shared EV headroom`,
an uncertain EV command may still have a conservative reservation. From
v2.12.1650, use the explicit
[Recover EV charging headroom action](Services-Reference#ev-headroom-recovery)
to request fresh proof instead of waiting for the cached car data to advance.
Read the credit-use and no-wake limits before running it. A failed response keeps
the safety reservation and identifies the next support question; send the
response and attempt time before collecting another diagnostic log.

### Native Max recovery and Gateway pairing

Finish **Restore Normal** before re-pairing, unpairing or changing the Gateway
address. PowerSync blocks those changes while Native Max cleanup is pending,
including a cleanup record retained after restart. Pairing also checks again
before saving a new key if recovery began during the handshake.

If the log already says `Native Max cleanup belongs to another paired identity`,
update through HACS and restart Home Assistant. An expired Native Max **charge**
record can now recover automatically when the separate saved site reservation
proves the original owner and fresh settings, tariff and physical readings
confirm that cleanup has finished. Mode and reserve must already be released.
This only releases the completed record and reservation: it sends no battery
commands and does not transfer the old settings to the new pairing.

Uncertain writes, remaining forced settings, missing site ownership or failed
readback keep recovery pending. Failed readback checks wait at least 30 seconds
before retrying. Discharge retains its existing pairing checks.
If the warning remains, keep the saved record and contact support; deleting it
or pairing again does not confirm restoration.

From v2.12.1633, force charge and discharge switches cancel their expired
countdown listeners. Repeated pending-restoration updates no longer accumulate
listeners or flood the log with expiry messages. The switch remains active
until restoration is confirmed; an expired countdown alone does not confirm
that settings or battery operation have returned to normal. Update through
HACS and restart Home Assistant to remove listeners left by an older version.

| Issue | Solution |
|-------|----------|
| Home Assistant reports startup waiting on PowerSync network export checks | Fixed in v2.12.1708. Update through HACS and restart Home Assistant. Slow optimization runs continue in the background while export safety checks remain in place |
| No sensors appearing | Check that the integration is enabled in Settings > Devices & Services |
| PowerSync fails to load after v2.12.1524 with `KeyError: 'power_sync'` or an entry-ID `KeyError` during settings startup | Update to v2.12.1525 or later through HACS and restart Home Assistant. This fixes the startup order and retains saved Powerwall settings recovery state. Re-pairing and deleting the integration are not needed for this error. |
| Home Assistant reports that PowerSync setup failed because `tesla_fleet` failed | Update to v2.12.1756 or later through HACS and restart Home Assistant. PowerSync can start even when Tesla Fleet fails to load. If your Powerwall connection or EV charging uses Tesla Fleet, check the Tesla Fleet setup error under **Settings > Devices & services** to restore those features. |
| Invalid API token | Verify tokens at Amber and Tesla provider (PowerSync/Teslemetry/Fleet) |
| TOU sync failing | Check Home Assistant logs for detailed error messages |
| GloBird account or billing sensors are unavailable after portal login | PowerSync retries a failed initial portal refresh and adds the account sensors when the portal recovers. If they remain unavailable, capture the GloBird refresh error with debug logging and confirm the portal credentials are valid |
| Old GloBird Pricing device remains after changing electricity provider | From v2.12.1489, update and restart Home Assistant, then remove the old GloBird Pricing device from Settings > Devices & services. Removal is available only after selecting another electricity provider; an active GloBird device remains protected. |

## Fronius simple-mode curtailment after restart

PowerSync remembers its own Fronius simple-mode curtailment across Home Assistant
restarts. It checks the saved device identity and fresh registers, then resumes
the existing price and battery decisions. Startup recovery itself sends no control
command. Status remains pending until physical curtailment is verified.

This requires a restore record saved before PowerSync changed normal output
(SunSpec limiting enabled at 100%). An older disabled setting without that record,
a changed inverter or a user power cap is not automatically adopted. Keep recovery
records when a restore fails; contact support instead of deleting them or forcing
a startup restore. Low SOC alone does not release an active limit during
uneconomic export; fresh battery charging with headroom remains an exception.

## Optional read-only remote support

The new HA Support card is available only to administrators. Local diagnostics
can be downloaded without enabling a remote session. The separate support broker
ships disabled; availability depends on its operator configuration and release.

When an investigator requests access in your private ticket, paste their
short-lived invitation into HA, choose the categories/time range, and send the
resulting pairing code through that ticket. Refresh status and review the named
investigator, reporter, ticket, scope and processing policy before approving.
Pairing by itself grants no diagnostic access. Revoke in HA after the session.

From v2.12.1672, investigator email identities and access receipts in the Support
card show the PowerSync support contact, `dev@powersync.cc`. This also applies
to saved receipts. Ticket details, matching phrases and sharing approvals still
identify the session you are reviewing. Update through HACS and restart HA.

This feature reads selected cached values and recorded events. It cannot change
energy settings, control devices, refresh hardware or provide AI chat. It needs
no native mobile setting and is independent of ChatGPT optimizer sign-in.
Missing timestamps or history remain explicitly unavailable. Command success
alone is not evidence of physical charging or export.

Local history recording is separately opt-in; persistent history may enter HA
backups. A separately approved incident archive can remain readable for up to
24 hours while HA is offline. Live revoke preserves that separate archive;
use **Revoke shared archive** to revoke retained copies. If HA reports central
revocation pending, access has stopped locally but central cleanup is not yet
confirmed. Restart never restores live consent. Copies already disclosed to
investigators/models follow the policy shown before approval.

See the integration repository's `docs/remote-support.md` for scopes, bounds,
retention, Recorder import and operational prerequisites.


## Tesla EV charging through Tessie

If a completed EV causes repeated stop/wake attempts or home battery preservation
stays active, update to v2.12.1649 or later through HACS and restart Home Assistant.
This release restores Tessie charging command compatibility. Check fresh EV power
and battery/grid readings after updating; unresolved command recovery holds remain
in place and must not be cleared from a completed status alone.

## Tesla Powerwall

| Issue | Solution |
|-------|----------|
| Expired force countdown and an old optimizer plan after an unsuccessful tariff-driven charge or discharge | Fixed in v2.12.1571. Update through HACS and restart Home Assistant. PowerSync now lets cleanup proceed after an optimizer-requested force setup fails partway through. Settings that cannot be confirmed still remain pending for recovery; retain any Repairs incident evidence rather than deleting saved state. |
| PowerSync stays on “Restoring normal operation” and Home Assistant startup stalls after a cancelled tariff charge or discharge | Fixed in v2.12.1581. Update through HACS and restart Home Assistant. Restoration can now continue after cancellation, including during startup. Unconfirmed settings still remain pending for recovery; do not delete saved recovery state. |
| Native Max export fails with `native_capacity_unavailable` after leaving Idle | Update to v2.12.1512 or later and restart Home Assistant. PowerSync now retains the recently reported battery power rating when reserve or mode changes refresh other site settings. Unknown or expired ratings still block admission. If it recurs, attach the timestamped `admission denied: reason=... diagnostics=...` log line; no extra forced-discharge test is needed. |
| Native Max says settings are restored but physical settling is pending | Settings readback and physical power verification are separate restore stages. From v2.12.1513 the optimiser reports this as pending without an error traceback; the recovery journal, ownership and retries remain active until verification completes. A tariff restore followed by settling checks does not itself show two competing force methods. Actual restore failures still report errors. |
| No Tesla sites found (PowerSync) | Sign in again at https://api.powersync.cc/auth/start and paste a fresh `psync_` token |
| No Tesla sites found (Fleet) | Ensure the Tesla Fleet integration is loaded and working |
| No Tesla sites found (Teslemetry) | Ensure your Tesla account is linked in Teslemetry |
| HA prompts to re-authenticate | Token was revoked or invalidated. Visit https://api.powersync.cc/auth/start, sign in again, and paste the new token into the reauth form |
| PowerSync reports Tesla API unavailable with `token_revoked` / `reauth_required` | Tesla authorization has expired or been revoked, even if your PowerSync session still works. Complete the PowerSync reauthentication prompt in Home Assistant Settings → Repairs, using the sign-in link in that form and pasting the new `psync_` token. Repeated polling or restarting cannot renew revoked Tesla authorization. |
| `psync_` token rejected as invalid | Tokens start with `psync_` followed by 43 characters. Make sure you copied the whole token from the success page |
| Live status returns wrong values | If you've moved between regions, revoking and re-authenticating will refresh the cached region |
| Older Tesla setup refuses Tariff charging with a Native Max policy error, or rejects the preferred control method | Update to v2.12.1576 or later through HACS and restart Home Assistant. Older saved Tesla sites are now recognized by control admission. A supervised cloud recovery keeps its incident record and leaves local settings suspended; updating does not clear unresolved settings or bypass other safety checks. |
| Force charge/discharge fails with `Gateway returned no DeviceControllerQuery data` | From v2.12.1494, PowerSync retries an empty paired-gateway telemetry reply once and reads gateway limits again. Continued missing data still blocks control. Check that Home Assistant can reach the configured gateway, then capture debug logs covering one failed attempt with its time, duration, and whether the target was Max or a kW value. Pairing-key rejection requires re-pairing; it is not retried |
| Force discharge fails and restoration is pending | The Battery Mode sensor description says that force discharge was not confirmed and saved settings are being restored. Its `command_status` is `restore_pending` and `physical_effect` is `unverified`. The force toggle remains active so cleanup can retry; this does not confirm battery export. Capture debug logging through the retry and final mode/reserve readings if restoration remains pending |
| Globird tariff schedule shows the wrong period/rate | Set the correct Globird/TOU tariff in the Tesla app, remove any stale PowerSync custom tariff fallback if present, then restart Home Assistant or reload PowerSync |
| Globird exports outside the ZEROHERO/Super Export window | Check the exact preset, real base FiT, remaining capped bonus, minimum battery export price and active controller. Do not replace real base rates with zero or the uncapped boosted total. See [GloBird](Provider-GloBird) |

### Automatic discharge refuses with `native_export_rule_invalid`

From v2.12.1544, Automatic supports native Max and scheduled discharge when the
gateway and a valid Tesla cloud response omit the original Grid Export
preference. PowerSync verifies the export cap and explicitly enables battery
export before forcing. Update through HACS and restart Home Assistant; changing
to Tariff is not required for this omission case.

The accepted export selection remains in place because its original value was
unavailable. Mode, reserve, tariff and temporary export limits retain their
normal restoration checks. An unreadable or malformed response, a rejected
write, or an unconfirmed write still blocks forcing. Pending writes retain
recovery state after restart. Verify measured Battery Power and Grid Power;
an accepted settings response does not prove physical battery export.

### Pending restore after reload in Monitoring Mode

From v2.12.1600, an unfinished Powerwall restore can finish its tariff cleanup
in Monitoring Mode after a restart, including when no force action remains active
or before a change from Local V1R to Tariff. Ordinary tariff syncs and new
optimizer controls remain blocked in Monitoring Mode.

This also fixes a remaining case in v2.12.1598–1599 where cleanup was allowed
but its tariff write was rejected as stale, leaving restoration pending.

Update through HACS and restart Home Assistant. A control-method change still
waits if restoration cannot be confirmed; leave the saved recovery state intact.

### Max restore remains pending or changing the control method fails

From v2.12.1611, restoring a saved Tesla tariff expands abbreviated time fields
using the same schedule defaults PowerSync already uses to read that tariff.
This addresses a restore-payload problem that can produce HTTP 400
`Unable to read tou settings payload` and block switching between Local V1R and
Automatic battery control. Saved prices and explicit time values are preserved.
Update through HACS, restart Home Assistant, and retry the control-method change.
Restoration must still succeed and be confirmed before switching; leave the
saved recovery state intact if another error remains.

From v2.12.1612, recovery also converts the configured Custom TOU tariff into
the same Tesla upload format used by normal tariff syncing, including the buy
and sell schedule. This covers unfinished restoration loaded after a restart,
where the configured tariff can take precedence over the cached Tesla tariff.
The shared recovery block can affect other controls in the Powerwall settings
box too. Update through HACS, restart Home Assistant, and retry the setting;
successful restoration and confirmation are still required.

From v2.12.1614, saved Custom TOU time periods are also converted into Tesla's
current upload format, including flat all-day tariffs. Buy and sell prices and
explicit schedule boundaries are preserved. Update through HACS and restart
Home Assistant before retrying the setting; failed restoration still retains
the recovery state and blocks conflicting changes.

An expired request can show `0 minutes` while PowerSync still holds its recovery
state. `Native Max restore was not confirmed` means a saved restore step is
unresolved; new commands and control-method changes wait for that cleanup.

From v2.12.1505, a single tariff upload explicitly rejected with HTTP 429 is
distinguished from a request that may have been accepted. A rejected restore can
retry after the provider's cooldown. Timeouts, unknown results, and unconfirmed
accepted writes still retain the recovery guard. Updating does not clear older
uncertain recovery records.

From v2.12.1507, a tariff request stopped by the final local policy check before
the first HTTP upload is also distinguished from an uncertain submitted request.
Max charging or export can finish normal cleanup instead of waiting indefinitely
for a tariff that was never sent, including when the caller was revoked during
that check. This does not automatically clear an older saved recovery record.

For a recurrence, retain the same-time log and the recovery journal's `phase`,
`cleanup`, `tariff_intent`, `last_error`, and `expires_at` fields. Leave the journal
unchanged; the expired countdown alone does not establish that cleanup is safe.
The original request window is needed, not only later cleanup retries. On Home
Assistant OS, retained Core logs normally come from `ha core logs` and the system
journal; `/config/home-assistant.log` exists only when file logging is enabled.

### Automatic export stops during the control handoff

From v2.12.1504, Automatic obtains fresh gateway readings if confirming an export
limit took longer than the earlier readings remained valid. This avoids
abandoning a correctly confirmed limit solely because that confirmation was
slow. The export limit is not written again, and missing readings or a changed
limit still block export.

Update through HACS and restart Home Assistant. If export still stops, retain
the debug log from about five minutes either side of the stop together with the
Battery Mode state and attributes. A confirmed tariff upload does not establish
physical export; compare Battery Power and Grid Power at the same time.

### Tesla tariff rate limiting

A Tesla or Teslemetry `429` means the tariff upload was rejected. PowerSync
shares the reported cooldown between normal sync, force and restore uploads for
the same site. From v2.12.1442, an upload waiting to retry also checks that a
newer force/restore command has not replaced it. An expired force tariff is not
retried or activated; cleanup remains responsible for restoring the prior state.
A deferred upload is not confirmation that the requested mode is active.

Teslemetry also limits time-of-use updates to [10 per 45 minutes per energy
site](https://teslemetry.com/docs/getting-started/api). Other API clients and
frequent force/restore transitions can consume that allowance. Changing an Amber
API key does not reset Tesla/Teslemetry's tariff allowance.

`Amber WebSocket did not provide a price; using REST API fallback` means PowerSync
is switching price sources. Check the following REST fetch and current-price
lines before concluding that pricing is unavailable. A `tariff_rate` 404 followed
by a successful `site_info` fallback likewise does not prove tariff retrieval
failed. Keep accepted upload, tariff readback and measured battery/grid power
separate when checking recovery.

### Tesla integrations fail after a PowerSync update

An affected upgrade can leave incompatible shared Tesla libraries installed.
One reported startup error is `cannot import name 'CurrentVehicleState' from
'tesla_protocol.command.vehicle_pb2'`. Tesla Fleet, Teslemetry or Tessie may
fail to load, leaving their entities and PowerSync dashboards unavailable.

PowerSync v2.12.1395 removed the shared Tesla protocol dependency. Updating
removes the requirement, but does not necessarily remove a previously installed
package. A normal restart can retain it. From v2.12.1403, PowerSync checks the
installed libraries after startup for enabled Tesla Fleet, Teslemetry and Tessie
entries. When their dependency requirements conflict, **Settings > System >
Repairs** shows the versions and recovery steps. This check does not change
shared packages or issue device commands.

1. Update PowerSync through HACS to **v2.12.1403 or newer**.
2. Create a Home Assistant backup.
3. On **Home Assistant OS**, open **Terminal & SSH** and run:

   ```bash
   ha core rebuild
   ```

4. Wait for Home Assistant to finish starting. Check the affected integration in
   **Settings > Devices & services** and confirm its entities are available.

Rebuilding restores Core's packaged environment while preserving its current
version and your configuration. For a **Container** installation, recreate the
container from the same official Home Assistant image and retain the
configuration volume. For other installations, restore the Python environment
appropriate to the exact Home Assistant version. Avoid manually pinning shared
Tesla or protobuf packages: different Core versions have different requirements.

The repair clears when a startup check confirms compatible packages. That does
not by itself verify authentication or hardware control. If setup still fails,
provide the first complete startup traceback after recovery, the exact Home
Assistant and PowerSync versions, and which Tesla integration failed. This
specific dependency conflict does not establish that every unrelated integration
failure has the same cause.

PowerSync accepts Amber current intervals of 5, 15 or 30 minutes while their
timestamps cover the current time. A stale interval is still rejected. Prices
displayed by a separate Amber integration do not establish which price response
PowerSync received.

When Tesla or Teslemetry rate-limits a tariff upload, PowerSync shares the
Retry-After cooldown across tariff sync, force charge/discharge and restore
uploads to that site through the same provider. Competing uploads are deferred
without queuing an old tariff. A force request may fail and need a later retry;
pending restore cleanup remains armed and waits for the known cooldown before
retrying. Other API clients can still consume the
provider's allowance, so this does not guarantee that all 429 responses disappear.

### Native Max restoration stays pending

From v2.12.1634, Amber sites managed by PowerSync with automatic tariff sync
build and upload a fresh Amber schedule during Native Max cleanup. Recovery no
longer replays stale Amber prices or waits for an old PowerSync force tariff to
match the saved tariff. Existing recovery records use this path after updating
through HACS and restarting Home Assistant; no reset or file deletion is needed.

From v2.12.1635, cleanup also handles an optimiser shortening a Native Max
charge's stop time. The same session can finish restoring even though its site
lease retains the original later deadline. Update through HACS and restart to
retry an already affected session; leave its saved recovery file unchanged.

From v2.12.1638, an unconfirmed normal Amber upload can retry with current
prices when readback still shows the same session's force tariff or a recognized
normal Amber tariff. This prevents a failed upload from leaving cleanup waiting
indefinitely for an older price snapshot. Interrupted retries also recover after
restart. Unknown or foreign readback and uncertain forcing commands stay pending;
the saved record is retained until tariff confirmation and settling complete.

If fresh Amber prices or Tesla confirmation are unavailable, cleanup continues
to retry. Pairing/site/session ownership and settings/physical-settling checks
still apply. Monitoring Mode and Amber SmartShift keep their existing control
ownership rules.

If Native Max cannot verify the restored tariff or physical settling, it retains
the saved recovery record and site ownership. Failed background cleanup waits at
least 30 seconds before retrying; an explicit restore or restart recovery can
still run immediately. A quieter log does not prove that restoration completed.

Leave the saved record unchanged. If restoration remains pending after updating
and restarting Home Assistant, capture the first five minutes of PowerSync debug
logging, including the startup cleanup error and your installed version. Do not
delete the record, re-pair the Gateway, or start another force test to clear it.

## Tesla BLE EV Charging

### Recovery times out after restarting a sleeping-car bridge

The v2.12.1673 companion fixes recovery treating an unknown sleep status after a
bridge restart as an awake car. Update both PowerSync references and rebuild the
existing bridge using the [BLE recovery guide](https://github.com/bolagnaise/PowerSync/blob/main/docs/tesla-ble-stop-recovery.md).
An HA-only update does not change bridge firmware or clear a retained command.
Keep pairing and history intact. The supported recovery action still requires
the complete affected-vehicle inventory and fresh stopped, zero-current and
zero-power readings before it releases a hold. A timeout leaves the hold in place.

**BLE-only retained Stops:** v2.12.1641 adds a supervised whole-inventory
recovery action with a pinned companion firmware update. This is separate from
the stock restart/native-provider route below. It requires exact original
bindings, operator confirmation of every affected physical vehicle, and fresh
producer-correlated stopped/zero-current/zero-power proof after reboot. Updating
PowerSync alone does not release the hold. Do not delete records, re-pair or
manually enable the radio to bypass a refusal. See the
[setup and recovery guide](https://github.com/bolagnaise/PowerSync/blob/v2.12.1644/docs/tesla-ble-stop-recovery.md).

From v2.12.1644, a retry of the same complete inventory can also recover when
another uncertain Stop was saved during an earlier interrupted attempt.
PowerSync checks that the added Stop belongs to the original bridges and
vehicles, preserves the previous scope, and requires new stopped/zero readings
from every bridge. Keep EV writers paused as directed in the recovery guide;
missing old records, changed bindings and non-Stop commands still require review.


If BLE is connected but the EV card reports stale telemetry, compare the car's
charging-state, battery-level and power report timestamps. Fresh repeated BLE
state or battery reports can update telemetry status while power stays
unavailable. Power expires independently after 90 seconds; fresh SOC, a
connection or a command acknowledgement cannot renew it.

The legacy bridge's **Last update** text has no timezone and may describe other
vehicle data. PowerSync does not use it to refresh charging readings. If it
stops advancing, inspect vehicle-data polling as well as the BLE connection.
Matching raw receipt entities, where supported by the bridge firmware, preserve
the original sample age across HA reconnects. Without them, PowerSync retains
the legacy HA timestamp fallback and cannot identify every cached replay.

From v2.12.1595, an ESPHome node being online over Wi-Fi does not make its
vehicle online over BLE. When both Status and BLE Status exist, both must be on
before BLE readings confirm the vehicle's plug or home presence. Older bridges
with just one status entity remain supported.

If the native cable sensor is unknown and its idle charging-state report has
expired, PowerSync shows unavailable status rather than assuming the car is
plugged in. An expired home location is also unconfirmed when native connectivity
is unknown. BLE disconnection alone does not establish an away location; compare
the native location timestamp, cable state and BLE Status. Known cable-on states
and fresh idle reports remain supported for sleeping cars.

From v2.12.1598, a newer disconnect from the explicitly paired BLE bridge also
invalidates older, expired Fleet cable-on, home and Charging reports. PowerSync
shows the vehicle as unconfirmed and keeps possible charging power unavailable
in EV/Home readings. Fresh repeated native reports remain valid; an expired
Wall Connector report cannot restore connection. New telemetry identifying the
exact vehicle can confirm it again. This does not declare the vehicle away or
prove that charging has stopped.

With Both provider mode, PowerSync tries the paired ESPHome BLE bridge first
and can use the configured Tesla Fleet or Teslemetry integration when BLE fails.
Check the bridge's **BLE Connection** switch as well as **BLE Status**. An off
or disabled connection control blocks BLE commands with an explicit diagnostic;
a disconnected status can still permit Wake while the connection control is on.
PowerSync does not automatically enable a user-disabled connection switch.
An uncertain Start keeps the charging plan pending within its original deadline;
it does not mean charging was confirmed. Recovery checks the exact car for
fresh charging state and measured draw before deciding whether another Start
is needed. Boost expiry and a manual Stop still cancel further starts.

If a bridge may retain an older command, PowerSync quarantines it. Supported
stock bridges can recover through a verified restart and fresh independent
vehicle settings; bridges with the explicit producer-fence protocol can use
its nonce-bound receipt. Presence, a reconnect or an accepted Restart request
alone does not resolve the command. The stock path requires the same exact
node to disconnect/reconnect and publish low, then advancing, uptime. It then
checks native requested amps, charge limit, charging state and measured power
through the configured Fleet or Teslemetry cloud client. It preserves the
historical unknown outcome separately from successful operational recovery.

When the car is asleep, recovery first waits for the ordinary BLE Wake. If
that fails and cloud fallback is configured, it can send one Wake through the
exact native cloud provider and wait up to 60 seconds for readiness. Fresh
charge-state readback is still required. BLE-only mode disables this paid
cloud Wake fallback.

Teslemetry's ordinary vehicle-data response can be cached. When cloud fallback
is allowed, recovery can request a bounded explicit refresh, which can consume
credits; a cached response or refresh acknowledgement alone does not qualify.
Failed recovery requests **BLE Connection** off and logs that containment
action. The incident and charging hold remain until recovery succeeds.

The initial reviewed stock profiles are project 2026.2.0 / ESPHome 2026.1.5
and project 2026.8.0 / ESPHome 2026.6.5 for
`PedroKTFC.esphome-tesla-ble`, with HA 2026.10.4 / `aioesphomeapi` 46.6.0.
Other profiles need qualification or the explicit producer-fence mechanism.
An unsupported profile, missing uptime, changed identity or failed persistence
keeps recovery pending. This recovery does not require re-pairing or flashing
firmware. Keep the exact recovery reason when reporting a held state.

PowerSync checks the bridge's vehicle communication before sending a new BLE
command. If that check fails before a mutation is sent, Both mode can use the
exact car's configured Fleet fallback. Fresh wake status alone is insufficient.
BLE wake waits up to two minutes for a fresh vehicle response before considering
fallback. If the same bridge reports the car still asleep after the first
request, PowerSync can retry Wake once within that original timeout. Stop,
cancellation and the original
charging deadline remain effective throughout the wait. This does not require
a bridge firmware upgrade.
Recovery records and finite stop deadlines are stored separately from the
legacy automation projection and loaded before charging callbacks. If an older
build already removed those original records, an evidence-loss incident retains
the surviving facts and missing fields. Recovery needs confirmed coverage of
all plausible command producers; it never treats an empty projection as proof
that an old command was cancelled. Do not delete recovery records to unblock
charging.

Automatic Fleet polling can stay disabled. Recovery may make bounded explicit
vehicle reads and permitted Fleet fallback commands, which can incur provider
charges. Native Teslemetry keeps its own BLE-first/cloud-fallback routing;
separate modern command-only Bluetooth entities also support local commands.
Command acceptance, live vehicle state and physical charging are separate
results.

Before Fleet control, PowerSync refreshes the exact vehicle so an old Online
cache cannot suppress the provider's wake-up. A separate Wake button is not
required for charging-only permissions. Native Fleet and Teslemetry commands
also retain uncertain outcomes across reload; cleanup Stop remains available
after an expired charging deadline or failed metadata refresh. A successful
fallback stays with the exact selected provider for that charging session,
including current changes and cleanup. A later session prefers BLE again when
the previous session and any uncertain work have finished.
After restart, resumed charging keeps the same provider and vehicle binding.
Restoring an expired session permits cleanup only and does not restart charging.

Finite manual charging keeps its original stop time while Wake, Start and
current changes are pending. The stop obligation is saved before a positive
command, restored after restart, and remains separate from the HTTP request.
Manual Stop revokes further charging work before waiting for its provider.
Boost expiry can stop its own car while another car's Start is still waiting
for a provider response. Existing ownership and native solar holds still apply
to automatic cleanup.

From v2.12.1587, fresh stopped or disconnected vehicle data can finish an
expired Boost or manual session without sending another Stop. When BLE data
is stale, permitted native readback can supply that confirmation. A completed
cleanup Stop also releases its old route for subsequent commands without a
reload; a failed journal save or unresolved command keeps the hold in place.

From v2.12.1588, a charging attempt made while its current setting was
unavailable can finish reconciling when the same control producer recovers.
The original provider's fresh setting, or fresh settings from its remembered
Fleet/Teslemetry fallback, must confirm the exact car is stopped. Two fresh
samples and the existing ownership, pending-command and recovery checks still
apply; missing or ambiguous readback keeps the hold in place.

From v2.12.1589, starting native Powerwall charging offers inactive retained
EV reservations fresh readback even when native site limits already permit
battery and EV charging together. A still-selected BLE route can use its exact
remembered native producer for this read-only check; this does not change the
provider used for later controls. Active ownership and uncertain commands keep
their existing protections.

From v2.12.1590, this read-only check also handles reservations that remember
only their original BLE producer. It requires one uniquely matched native
vehicle source, or the exact provider and device pinned by a valid cleanup
Stop route. Two fresh stopped readings must confirm zero current and power.
An unresolved transport recovery, active owner or ambiguous source still
keeps the reservation in place. Ordinary status updates do not start paid
vehicle polling.

From v2.12.1613, passive EV reservation recovery checks cached vehicle and
local meter evidence frequently enough to catch fresh reports arriving between
the normal control updates. This can release an inactive reservation with EV
rate controls off, allowing cloud Tariff charging to proceed. It does not wake
the vehicle, request paid refreshes or increase the charging command rate.
Two fresh, matching stopped/zero-current/zero-power observations are still
required; sleeping or stale sources, active owners and unresolved commands
continue to hold the reservation. Update through HACS and restart Home Assistant.

A stopped Tesla can report a small standby voltage before charging starts.
From v2.12.1589, a fresh report showing stopped, zero current and zero power can
use the configured charging voltage and phases to reserve prospective demand.
Missing electrical settings, stale data, conflicting phases or invalid active
readings still prevent Start. Update through HACS and restart Home Assistant.

Retained BLE Charging/power must not overwrite a newer Fleet stopped report.
During bridge quarantine, the car's identity, battery level and plug information
can remain visible while charging power is unknown. Bridge status or battery
updates do not renew an old charging measurement.

Smart Schedule can own an active charging controller while the car is paused or
waiting for sustained solar. Its internal `is_charging` flag alone does not prove
that the car is drawing power. Compare the vehicle's charging state and measured
current or power with the controller's reason and target amps.

From v2.12.1314, BLE-only vehicles reporting fresh `Stopped` and `0 A` can recover
an interrupted Smart Schedule session even if the bridge exposes no charging
power sensor. Recovery still follows the selected window, available surplus,
optimizer limits and normal start confirmation. A writable current limit or a
stale reading does not establish physical charging or stopping.

From v2.12.1522, a previous start without a usable current reading no longer
causes later Tesla BLE or Tesla API starts and current changes to fail with
`NoneType.lower`, including after a restart. Update through HACS and restart
Home Assistant before retrying. Wake and fresh charging confirmation remain
required.

For a BLE start failure, retain the log through the physical confirmation and
retry, not just the wake command. Capture about five minutes either side of the
attempt, including charging state, measured current, target amps and the decision
reason. A wake acknowledgement does not establish that charging started.

## Tesla Fleet and Teslemetry EV charging

An uncertain native charging command can keep new Start and current-setting
requests on hold even when direct provider controls work. A later accepted Stop
does not clear that uncertainty or prove the vehicle physically stopped.

Stop remains available to the same exact native vehicle after its PowerSync
session expires, changes or reloads. If an older version refuses Stop after a
session change, update through HACS and restart Home Assistant. Leave recovery
storage unchanged. For an unresolved provider error, retain the existing full HA
exception at its timestamp; an extra charging attempt is not needed.

### Pedro BLE current setting accepted but charging remains held

With PowerSync v2.12.1681, an unchanged current setting can be confirmed from the bridge's native **Current limit sample**, even when HA suppresses an identical **Charging amps** update. Update PowerSync through HACS and restart HA, then rebuild the original Pedro bridge YAML with the v2.12.1681 freshness or stop-recovery package references in the [BLE recovery guide](https://github.com/bolagnaise/PowerSync/blob/main/docs/tesla-ble-stop-recovery.md). Keep the existing identity, keys and pairing. The Current limit sensor and Current limit sample must keep their default entity IDs and belong to the same ESPHome device as Charging amps.

An HA-only update does not add the sample, and publication does not prove the bridge is updated. Existing held command history still needs the documented complete-inventory recovery action, with stopped-vehicle proof and its normal prerequisites. A stale number, a general Last update timestamp, or power alone cannot confirm a current-setting command. This addition applies to Pedro firmware, not yoziru.

## FoxESS

| Issue | Solution |
|-------|----------|
| Cannot connect via TCP | Verify IP address — H3 Smart appears as "espressif" on your network |
| Connection test fails | Ensure inverter firmware is up to date; check port 502 is accessible |
| Model detection failed | No response from inverter — check network connectivity and slave ID (default: 247) |
| Wrong model detected | You can override the model during setup (H3-Pro vs H3 Smart) |

## Sigenergy

| Issue | Solution |
|-------|----------|
| Connection refused | Local Modbus access must be enabled by your installer |
| Auth fails without Device ID | Try leaving Device ID blank first — it's usually not needed. If auth fails, find it via browser dev tools (see [Battery System Setup](Battery-System-Setup)) |

## GoodWe

| Issue | Solution |
|-------|----------|
| Cannot connect (UDP) | Verify IP address and that port 8899 is accessible. Ensure the WiFi dongle is online |
| Cannot connect (TCP) | Verify IP address and that port 502 is accessible. Requires a LAN dongle |
| "No battery support" error | Your inverter is a grid-only model (DT/MS/XS series) — these don't have battery control |
| Model detection failed | Check network connectivity and ensure the inverter is powered on |
| Timeout errors | WiFi dongles can be unreliable — consider a LAN dongle for more stable connections |
| HA-backed GoodWe status stays unavailable after restart | From v2.12.1543, PowerSync keeps retrying while the GoodWe integration's sensors load. Update through HACS and restart Home Assistant, then check that the upstream GoodWe sensors and EMS controls become available. Battery commands remain deferred until both are ready; a Smart Optimization toggle is no longer needed for this startup race. |
| DC curtailment stays Pending after an accepted limit | Direct control also requires fresh site export below 250 W before reporting Active. Check the native meter/CT selection and grid-connected power-limit configuration with the installer if an ESA still exports. An entity-only profile without an export-limit actuator remains Pending. |

Automatic GoodWe price and timer callbacks serialize curtailment and restore
transitions. A newer callback evaluates the state after the current write
finishes. An interrupted write stays Pending and retains its retry backoff.
PowerSync does not use GoodWe Off-grid mode as an automatic curtailment fallback.

## Sungrow

| Issue | Solution |
|-------|----------|
| Cannot connect | Check IP, port 502, slave ID. Ensure Modbus is enabled on inverter |
| Modbus conflict | Sungrow battery and AC inverter can't use the same slave ID |

## Solax

| Issue | Solution |
|-------|----------|
| Cannot connect via Modbus | Verify IP address and port 502. Ensure Modbus TCP is enabled on the inverter |
| Curtailment not restoring | Verify Modbus write permissions are enabled on the inverter |
| Using HA entity fallback | Ensure the [homeassistant-solax-modbus](https://github.com/wills106/homeassistant-solax-modbus) integration is installed and entities are available |

## SolarEdge

| Issue | Solution |
|-------|----------|
| Setup says SolarEdge host is required | Enter the inverter IP address, or enter an HA entity prefix for entity fallback |
| Setup cannot connect | Enable Modbus TCP and active-power control in SetApp or the LCD menu. Also check port 502, slave ID, firmware support, and grid profile permissions |
| Entity fallback is not found | Confirm the SolarEdge Modbus HA integration exposes a writable active power limit number entity, then enter the prefix used by that entity |
| Battery level or live-flow data is unavailable | Confirm Home Assistant exposes SolarEdge battery/site telemetry entities such as battery state of energy/charge, battery power, grid power, and solar power. PowerSync reads these from HA entities; direct Modbus curtailment alone is not enough to create battery telemetry |
| PowerSync shows export after SolarEdge reports that output has been limited | Compare the source HA solar, grid, battery and load entities at the same time as the inverter app. PowerSync requires the sources used for its live flows to have reported within two minutes; rereading an old value does not make it current. Stale or missing source timestamps make live-flow sensors unavailable and pause telemetry-dependent control and energy accounting until fresh reports arrive. Values can stay unchanged if HA continues reporting them. Check the upstream SolarEdge integration's connection and polling health if reports stop |
| Solar generation appears overnight while the battery discharges | Confirm the SolarEdge HA integration exposes available inverter DC (`i1_dc_power`) and battery DC (`b1_dc_power`, plus each additional battery channel) entities. PowerSync uses those HA entities to separate PV from battery discharge; the configured inverter Modbus port is for curtailment/control rather than energy telemetry |
| Force charge/discharge fails with missing control entities | Confirm Home Assistant exposes writable SolarEdge storage-control entities for control mode, command mode, charge power limit, and discharge power limit. Telemetry can work without these entities, but dispatch cannot |
| Backup reserve or Hold SOC fails | Confirm the SolarEdge integration exposes a writable backup reserve or minimum SOC number. Without it, Hold SOC falls back to best-effort command idle only when the dispatch controls are present |
| Curtailment triggers but export continues | PowerSync checks the current active-power limit while it owns curtailment and reapplies a lost limit after an inverter reset. If the limit cannot be read, curtailment stays Pending until a later check can verify it. Entity fallback requires a successful fresh update of the selected active-power-limit entity. If the limit remains at 0% while export continues, check firmware/grid-profile enforcement and installer permissions; the setting alone does not prove zero export |
| Curtailment error says `run_external_mutation() got an unexpected keyword argument 'determinate'` | Fixed in PowerSync v2.12.1374. This is a PowerSync coordinator interface error before the inverter write. Update through HACS, restart Home Assistant, and verify curtailment and restoration with logs, inverter state, and grid power |

## Neovolt / Bytewatt

| Issue | Solution |
|-------|----------|
| Setup aborts with missing entities | Confirm the Neovolt Modbus integration is installed and exposes dispatch mode, dispatch power, dispatch duration, charge target SOC, discharge cutoff SOC, battery power, battery SOC, grid power, load, and solar sensors |
| Force charge/discharge fails | Check that the Neovolt `dispatch_mode` select accepts `Force Charge`, `Force Discharge`, and `Normal`, and that the dispatch number entities are writable |
| One stack stays at 0% SOC or `unavailable` | The upstream Neovolt integration has lost that inverter's Modbus session. Recover the EW11A/Modbus connection or reload the Neovolt entry before expecting PowerSync to balance the stacks |
| Higher-SOC stack is set to `No Battery Charge` | Expected on independent stacks without BMS coordination. PowerSync parks the higher-SOC stack while force-charging the lower-SOC stack until the SOC gap is inside the configured tolerance |
| Backup reserve write fails | The upstream Neovolt integration must expose `discharging_cutoff_soc_default` or `discharging_cutoff_soc`; otherwise PowerSync logs the call as unsupported |

## Anker Solix

| Issue | Solution |
|-------|----------|
| Direct Modbus setup cannot connect | Confirm Modbus TCP is enabled in the Anker app or installer settings, use TCP port `502`, check the X1 IP address, and confirm no other client is monopolising the Modbus session |
| Force charge/discharge fails on direct X1 Modbus | Confirm third-party control is enabled. PowerSync writes the X1 operating mode to third-party control and then writes a signed battery power setpoint |
| Setup works but controls are unavailable through the official HA bridge | Confirm the official Anker integration exposes writable `operating_mode`, `battery_power_direction`, and `battery_power_setpoint` entities. Telemetry can work without these entities, but dispatch cannot |
| Cloud bridge data is stale or unavailable | Reload the Anker cloud integration, check account login/session status, and confirm the Anker app account has not invalidated the integration token |
| Cloud bridge controls fail | Use the owner Anker account where possible and confirm writable preset entities are exposed. If they are missing, PowerSync treats the system as monitoring-only |
| Parallel X1 system behaves incorrectly | Direct X1 Modbus parallel systems are not supported by the current Anker PDF. Use the official HA bridge if it exposes a supported aggregate device, or configure PowerSync as Custom / external controller |

## OCPP Chargers

| Issue | Solution |
|-------|----------|
| Charger not responding | Verify the OCPP HA integration is connected and the charger is online |
| Native EV battery level is unknown on a single AC charger | Configure the EV battery-level sensor in PowerSync. Version 2.12.1702 fixes discovery when the HACS OCPP session-current-limit entity was mistaken for another charger. Global EV sensor fallback remains disabled when multiple chargers make the vehicle binding ambiguous |
| Start charging fails | Check charger state — some chargers require a specific connection state before starting |
| OCPP current-limit attempt failed | From v2.12.1703, PowerSync retries current control after a one-minute cooldown. A managed start still requires an accepted transaction limit; an idle number showing a saved value does not prove that control is available. This release does not add start-before-limit or persistent default-profile control |
| A generic EV battery warning remains after switching to OCPP | From v2.12.1703, price forecasts ignore the inactive `generic_ev` profile when generic control is disabled and OCPP is selected. Saved profile and schedule settings are preserved |
| Repeated start/stop failures | A circuit breaker activates after 3 consecutive failures with a 5-minute cooldown |

## Octopus Energy

| Issue | Solution |
|-------|----------|
| Prices not loading | Verify GSP region code (A-P) matches your Octopus bill |
| Wrong product | Ensure product code matches your actual tariff |
| Limited price data | Octopus publishes next-day prices after 4pm UK time |
| Saving Sessions not appearing | Check whether Direct API mode has an Octopus API key/account number, or whether the BottlecapDave entity source is selected and the source entity is updating |
| BottlecapDave updates report `octopus_bridge.py` / `hass.async_create_task` thread errors | Update to v2.12.1630 or later through HACS and restart Home Assistant. Rate, entity, startup and boundary updates now refresh on the Home Assistant event loop |

Tariff auto-sync uploads prices to Tesla. Smart Optimization can separately request
charging through your selected Powerwall control method, including local gateway
dispatch when configured and permitted. A cheap rate alone does not guarantee
charging. If charging cycles unexpectedly, retain debug logs covering about ten
minutes around one switch, exact slot times/timezone, and matching import price,
SOC, Battery Power, Grid Power and Battery Mode attributes. The price-update fix
does not establish the cause of physical cycling.

## EPEX Day-Ahead

| Issue | Solution |
|-------|----------|
| Prices are shifted or missing | Confirm the selected bidding zone matches your market and that the EPEX Predictor API has published data for the day |
| Import prices look too low | Check surcharge and tax percentage in the provider settings; both are applied on top of the day-ahead wholesale price |
| Export value is wrong | Set your feed-in tariff as the fixed export rate, or configure an export price entity. An unconfigured 0 value defaults export valuation to 0 ct/kWh unless an export price entity supplies values |

## Smart Optimization

| Issue | Solution |
|-------|----------|
| "Missing forecast data" | Ensure price data is configured and the selected supported solar forecast source is available, such as Solcast, Open-Meteo Solar Forecast, or Volcast |
| Schedule not updating | Tap **Refresh Now** in the mobile app; check logs for errors |
| Optimizer not starting | Try restarting Home Assistant; check logs for dependency errors |
| Smart Optimization reports an access error after switching it off or changing back from Native, even though HA optimiser access is available | Update PowerSync via HACS. Reloaded entries can now enable Smart Optimization again. If access is still denied, check the access summary and pairing status under **HA optimiser access** |
| Incorrect cost during force mode | Expected — force modes use temporary rate overrides; costs recalculate when mode ends |
| Globird optimizer plans grid charge during a known peak window | Check `sensor.power_sync_tariff_schedule`. If it does not match the Tesla app tariff for the current time, reload PowerSync or restart Home Assistant so the Tesla tariff baseline is refreshed |
| Profit Max has little effect on Globird | Check the real tariff, matching ZEROHERO model, remaining allowance, reserve/site limits and forecast. Profit Max changes valuation; it does not change the account rates or cap. See [Optimization settings](Optimization-Settings) |

### ChatGPT connection storage

ChatGPT plan explanations are optional. From v2.12.1421, startup reads ChatGPT storage only when ChatGPT is the selected explanation provider. This also avoids checking registration-only files left by earlier versions when another provider is selected. A new connection's details are saved only when you choose **Continue with ChatGPT**.

If `ChatGPT connection unavailable during setup: storage_unavailable` appears while ChatGPT is selected, include any Home Assistant storage errors from the same startup when reporting it. Selecting ChatGPT restores a saved connection, but does not repair an underlying storage problem. The warning does not prevent PowerSync from completing setup.

## Mobile App

| Issue | Solution |
|-------|----------|
| Connection failed | Ensure your HA URL is correct and accessible from your phone |
| Connection timeout | Check that your phone can reach HA (same network for local URLs) |
| Invalid token | Generate a new Long-Lived Access Token and try again |

## Debug Logging

Add to your `configuration.yaml`:

```yaml
logger:
  logs:
    custom_components.power_sync: debug
```

This enables detailed logging for all PowerSync components including optimization, battery control, and price coordination.

On v2.12.1741 or later, a scheduled Tesla retry can log `Tesla Start withheld`
with the reason it stopped before sending Start. If the scheduled retry fails
during normal use, share a short PowerSync debug excerpt around that time,
including the withheld line if present, the failed retry line, the time and
timezone, and your PowerSync version. Leave the charging setup as it is.

## Optimiser access and recovery

Use integration options → **Optimiser access** → **Refresh access** to verify account status. Licence permission can last up to seven days offline, capped by its source deadline; failed verification cannot extend a trial or expired permission. The phone's Cloud login does not grant HA access.

From v2.12.1463, enabling Smart Optimization in mobile settings returns an access error immediately when HA optimiser access is unavailable, recovery is pending, or Resume is required. The rejected request does not save the enable toggle. Open **HA optimiser access** in the PowerSync integration options to check pairing and access, then choose **Resume optimisation** when required and recovery is complete. This update does not grant access or change its expiry.

If access ends, new optimiser actions pause and PowerSync attempts to restore only controls it owns. Failed restoration remains pending for retry, including after restart. Manual controls remain available. A newer manual or Boost EV session is preserved. If HA restarted and EV ownership is uncertain, stop the old optimiser session with the charger's normal manual controls. Do not remove a charger configuration while its recovery is pending.

Once recovery is complete and subscription access is verified, explicitly choose **Resume optimisation** for the intended entry. PowerSync clears the old plan and requests a fresh one. For pairing a replacement HA server, first disconnect the old installation on the HA account page; local Reset pairing does not release the hosted installation slot or reset trial history.

The authenticated status API is `GET /api/power_sync/licensing?entry_id=<entry>`. It exposes enforcement mode, access state, fixed validity times, pairing, recovery and Resume flags. Activation, refresh and Resume mutations require an HA administrator. Do not post `.storage/power_sync.ha_licensing`, pairing codes, account tokens or payment credentials in support tickets.

## Configuration flow limitations

For a missing control, an unexpected provider screen after a Tesla token edit, or a brand switch that was closed before validation, check [current version-specific limitations](Known-Limitations). Do not assume closing a flow rolls back earlier persistence or that every declared field is rendered.

## Amber Smart Shift battery control

For sign-in, site mismatch, blocked commands, unconfirmed writes or pending cleanup, follow [Amber Smart Shift troubleshooting](Amber-Smart-Shift#troubleshooting). Pending commands are reconciled or allowed to expire; external Amber-app overrides are preserved.

## Powerwall local charge or discharge is not acknowledged

From v2.12.1502, Home Assistant startup resumes an unfinished Tesla restore even when its force-mode record has already been cleared. This prevents a pending restore from indefinitely blocking native Max charging after a restart. Optimisation waits for the existing restore checks; failed writes or readback keep recovery pending rather than granting new control.

A fixed kW target requires an acknowledged local battery-dispatch command. If that command fails, PowerSync attempts to resume normal operation and reports any unconfirmed restoration; tariff control cannot enforce a selected kW target. Selecting **0 / Max** can instead allow the existing tariff fallback, so charging at Max does not by itself prove that local battery dispatch worked.

From **v2.12.1476**, a typed gateway error also records `Battery dispatch ... gateway error` with the error code and a short message. Include that line, the requested watts and duration, and the following restoration result in a log capture around one occurrence. Also provide the installed PowerSync version, gateway firmware and gateway pairing status; hide keys, tokens and identifying network details. Do not re-pair solely because this generic acknowledgement error appears: other signed local commands may still work.

Successful dispatch on one Powerwall model does not establish support on another. One four-Powerwall 2 site on firmware 26.34.0 demonstrated 10 kW charging and 10 kW grid export. Its gateway rejected charging above a reported 10 kW timed-command ceiling despite a configured 20 kW combined rating. This does not establish a universal Powerwall 2 cap. From v2.12.1477 PowerSync learns the matching charge ceiling and permits one guarded retry after the gateway acknowledges the resume request. A command acknowledgement alone also does not establish physical charging or export; compare battery power and grid flow at the same time.

For Spread Import charging below its displayed target, compare the target basis first: from v2.12.1478 a paired local Powerwall follows total grid import, including home and EV use. Battery input will therefore differ from the grid target. Check the reported gateway charge ceiling, site import limit, SOC ceiling and current home/EV demand. The old forecast-only EV reservation could leave headroom unused; update before reproducing that variant.

Direct local dispatch does not require switching between Self-Powered (`self_consumption`) and Time-Based Control (`autonomous`). A bounded owner PW3 comparison reached about 10 kW grid import and 500 W grid export in both modes, with settings restored. This is one gateway's physical evidence, not a firmware-wide guarantee. Legacy tariff fallback still relies on autonomous/TOU behaviour.

From v2.12.1479, a fresh paired-gateway SOC reading at the charge ceiling, including 100%, suppresses repeated optimiser attempts to apply a cached charge. PowerSync restores normal operation once and can charge again below the ceiling. Failed, stale or invalid local readings do not establish a full battery. The command retains its separate SOC safety check. Charge logs explicitly label requested watts; the accepted local target and measured power can be lower.

From v2.12.1501 the full-SOC check also covers paired native tariff charging, including Automatic when it selects that route. Here `0W` requests Tesla-managed Max rather than physical zero output. Native admission errors now include a reason: `software_import_limit_requires_local_control` means the gateway's own import cap cannot enforce the configured PowerSync cap; `ev_demand_requires_local_control` means a PowerSync EV reservation requires local headroom control; `charge_soc_limit_reached_or_unknown` identifies the SOC check. Include that reason from one recurrence rather than removing a cap or taking over another controller.

`Gateway returned no DeviceControllerQuery data` is a separate missing-telemetry failure before dispatch. If the Device, Firmware and Network diagnostics also have no usable response, check the configured gateway address against its current router lease. These messages alone do not prove a rejected pairing key or that re-pairing will repair it.

If a renewal reports `Local dispatch telemetry aged out before command` or `Fixed output telemetry aged out before submission`, the reading exceeded the five-second freshness limit. From v2.12.1755, fixed-output renewals can use the same single fresh reread when the reading becomes stale immediately before submission. If a renewal still stops during normal use, use [Troubleshooting renewal timing](https://github.com/bolagnaise/PowerSync/blob/main/docs/powerwall-local-dispatch.md#troubleshooting-renewal-timing) and include the matching renewal error and its exception.

If the remaining fixed-power dispatch window is too short to fit another signed request, PowerSync releases the lease. From v2.12.1764, this pre-command stop is reported as a timeout.

For paired Powerwalls on v2.12.1755 or later, the Force Power slider has a stable range. Current charge input and grid export limits remain available in the entity attributes and still apply during operation.


## Powerwall cannot switch from Local V1R back to Tariff

From v2.12.1520, selecting **Tariff** can recover a failed Local V1R grid-charging
permission setup through Tesla cloud access if local configuration restoration
cannot be verified. PowerSync first tries local restoration and only changes the
control preference after the original permission has been confirmed for the
same gateway. This does not replay the failed charging command.

Update through HACS, restart Home Assistant, then retry selecting **Tariff**.
Outstanding signed local writes must expire and local resume must be
acknowledged before cloud recovery. Cloud access must identify the paired
Powerwall and explicitly report its grid-charging permission. If these checks
fail, cleanup stays pending. A grid-charging restoration error is distinct from
an unconfirmed local resume; retain the debug log around the attempt when
reporting either error.

From v2.12.1521, if the initial cloud response identifies the correct gateway but
omits the current permission, PowerSync can attempt to restore its saved **Grid
Charging Off** setting once. It still requires an explicit restored-setting
readback afterward; an omitted field or an accepted request alone does not
complete cleanup. Update and restart Home Assistant before retrying **Tariff**.

## Grid Charging is On but Local V1R says disabled or unknown

The native gateway configuration omits the charge-from-grid disallow flag when it is false. From **v2.12.1553**, PowerSync correctly reads that native default across firmware versions for manual V1R, native Max, scheduled charging and restoration. The firmware restriction introduced in v2.12.1552 has been removed.

Update through HACS and restart Home Assistant. A failed native configuration read or explicit invalid permission value is still reported as unknown. Check battery power/SOC to confirm the result of charging and restoration.
## Manual Hold SoC and EV battery preservation

Manual Hold SoC takes priority over optimizer actions, including EV battery-preservation requests. Optimizer cleanup must leave an active manual hold and its expiry timer intact. The EV Battery Hold setting can remain enabled while a manual hold is active; toggling the EV setting does not cancel the manual hold.

## Support diagnostic feeds

If **Review invitation** fails during ongoing support setup, the Support card
explains recognized problems such as an expired invitation, a different setup
identity, an invalid authority key or pending revocation. Keep the current setup
identity and follow the displayed next step. For a different-identity message,
share the identity already displayed under **Ongoing support setup** in your
private ticket so support can replace the invitation. Review alone grants no
access; the permissions still need your separate approval in Home Assistant.

From v2.12.1726, a temporary ongoing-support connection failure waits for the
previous connection to end before reconnecting. PowerSync also verifies saved
connection state before allowing diagnostic reads. If support confirms an
authorization is already inactive, review the fresh invitation in Home Assistant;
the update preserves the approval requirement.

From v2.12.1725, if support initialization times out during a busy Home Assistant
startup, PowerSync retries once after HA finishes starting. A temporary session
still needs approval again after a restart. If the Support card keeps returning
`404: Not Found`, attach the PowerSync support startup warning from the HA log to
your existing ticket; repeated pairing attempts do not repair a missing endpoint.

The PowerSync dashboard's **Support** card selects all six diagnostic feeds by
default: versions and safe settings, energy readings and timestamps, optimizer
plan and constraints, recorded control observations, structured diagnostic events,
and selected diagnostic history. Review **Choose what to share** before getting
a pairing code; you can deselect feeds. Access still requires approval of the
named investigator and displayed scope in Home Assistant. HA Recorder history
is a separate choice, and the default session does not share past history.

For Tesla Fleet command refusals, recorded control observations and structured
diagnostic events include the preparation result, source-binding check, vehicle
state and charge-data timestamps before and after the existing refresh. These
records are collected while an approved session includes either feed or local
recording is enabled. They do not wake the car or issue commands, and a successful
preparation check does not prove charging started. Use normal charging activity;
there is no need to force additional failures just to produce diagnostics.
