# Tesla BLE reliability

PowerSync supplies separate optional raw-sample freshness packages for PedroKTFC and yoziru bridges. Choose the correct family in the [firmware setup guide](https://github.com/bolagnaise/PowerSync/blob/main/docs/tesla-ble.md#tesla-ble-charging-freshness-and-confirmation). Preserve each bridge's device identity, VIN, BLE address, keys and pairing. Updating HA alone cannot add firmware entities. The example build binaries use dummy identities and must not be installed.

The Pedro package adds receipt timestamps and paired values for charge level, native power and charging state. The Pedro Stop-recovery companion includes it automatically. The yoziru package adds native power receipts using [PR287](https://github.com/yoziru/esphome-tesla-ble/pull/287); it does not add the Pedro recovery protocol. Use the firmware-family and board instructions in the firmware guide.

A paired value must agree with the displayed measurement before its timestamp can renew freshness. Invalid clocks, invalid measurements, missing data and stopped raw reports cannot renew power. The 90-second expiry remains in place.

After a single BLE write, PowerSync allows a finite 35-second confirmation budget and at most three exact-bridge read requests. It preserves ownership and request deadlines. Start requires fresh charging state and actual current or native power. A timeout remains uncertainty rather than a proven failure or permission to repeat the positive write.

PowerSync can show EV charging power during a recovery hold when the connected bridge supplies fresh, matching native charging and power samples. Home Load excludes that measured EV draw. A held command still requires recovery before PowerSync can issue new charging commands.

PowerSync keeps the Bluetooth connection available during charging recovery.
An uncertain command pauses new charging writes while the bridge can still
report vehicle state. After successful recovery, a BLE-only Smart Schedule
uses fresh local readings before resuming. If the connection was already off,
check recovery status before changing the bridge switch.

Use [Inspect BLE recovery status](Services-Reference#inspect-ble-recovery-status)
for read-only capabilities and current blockers. The Stop-only compatibility
action remains available. PowerSync adds
[`power_sync.recover_ble_command_history`](Services-Reference#ble-charging-command-recovery)
for retained Start, Stop, current and limit commands.

Select the recovery adapter for your bridge. Pedro uses
the companion. Yoziru uses its persistent hold and correlated native
report callback in [component PR287](https://github.com/yoziru/esphome-tesla-ble/pull/287)
and [library PR126](https://github.com/yoziru/tesla-ble/pull/126). Immutable source
pins and build instructions are in the [setup guide](https://github.com/bolagnaise/PowerSync/blob/main/docs/tesla-ble.md#yoziru-recovery-adapter).

Recovery freezes producers, reboots into a read-only session, obtains advancing
native stopped/zero reports from the whole inventory, and durably finishes the
exact firmware commit. Historical unknown outcomes remain unknown; they cease
to block normal admission after operational reconciliation. This does not claim
a vehicle queue-drain guarantee. Preserve the journal, pairing and physical
inventory; an integration update cannot add missing firmware capability.

Charging-current confirmation also accepts the companion current-limit sample when Home Assistant has added a device-name prefix, such as `sensor.garage_teslablefbd_current_limit_sample`. The sample must remain uniquely associated with the same ESPHome device. Keep existing entity names when the current-limit sample is already present. Use the dedicated recovery action to reconcile any held command history.
