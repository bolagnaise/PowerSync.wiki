# Tesla BLE reliability

From v2.12.1652, PowerSync supplies separate optional raw-sample freshness packages for PedroKTFC and yoziru bridges. Choose the correct family in the [pinned setup guide](https://github.com/bolagnaise/PowerSync/blob/v2.12.1652/docs/tesla-ble-reliability.md). Preserve each bridge's device identity, VIN, BLE address, keys and pairing. Updating HA alone cannot add firmware entities. The example build binaries use dummy identities and must not be installed.

The Pedro package adds receipt timestamps and paired values for charge level, native power and charging state. The Pedro Stop-recovery companion includes it automatically. The yoziru package adds native power receipts using [PR287](https://github.com/yoziru/esphome-tesla-ble/pull/287); it does not add the Pedro recovery protocol. Both families were compile checked for ESP32 and ESP32-S3 with ESPHome 2026.10.2; physical firmware validation remains separate.

A paired value must agree with the displayed measurement before its timestamp can renew freshness. Invalid clocks, invalid measurements, missing data and stopped raw reports cannot renew power. The 90-second expiry remains in place.

After a single BLE write, PowerSync allows a finite 35-second confirmation budget and at most three exact-bridge read requests. It preserves ownership and request deadlines. Start requires fresh charging state and actual current or native power. A timeout remains uncertainty rather than a proven failure or permission to repeat the positive write.

Use [Inspect BLE recovery status](Services-Reference#inspect-ble-recovery-status) for read-only capabilities and hold reasons. The existing [BLE-only Stop recovery](Services-Reference#ble-only-stop-recovery) remains Stop-only. General recovery of an old uncertain Start, Rate or Limit is still an open requirement: retiring bridge queues and observing current zero draw do not establish that previously accepted vehicle work has completed or been cancelled. A separately qualified execution fence is needed before those liabilities can be released. Keep existing recovery files, pairing and holds intact.
