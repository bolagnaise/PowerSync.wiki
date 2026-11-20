# AEMO VPP and spike detection

Select **AEMO VPP** in [Electricity pricing & provider](Electricity-Providers) for a plan that uses generic Australian NEM spike detection. For specific plan pricing, see [GloBird](Provider-GloBird) or [AGL](Provider-AGL). Enrol with your retailer separately if required.

Set **NEM region** and **Spike threshold** to the account terms and displayed units. The default threshold is $3,000/MWh. Configure ordinary [tariff periods](Tariffs-and-Time-Periods) for the rest of the day.

## AEMO spike detection and recovery

On a writable route, PowerSync can request discharge when the selected region reaches the threshold. It then attempts to restore state it still owns. The active route depends on the optimization mode. Check readback and measured grid power during the event and again after restoration.

### Tesla Powerwall

The applicable native/generic path can save the current tariff/mode and upload a spike tariff, then attempt to restore its saved state. A Smart Optimization path has separate planning/execution ownership. Verify the running path and device readback rather than assuming every mode uses one manager.

### Other supported writable routes

Supported adapters can request discharge and later restoration through their available controls. A monitoring-only route or an upstream integration exposing only telemetry cannot acquire dispatch merely because AEMO settings are visible. Start/end notifications and event status are not measured export.

### Turning spike detection off

Saving **Spike Detection → off** blocks new AEMO spike discharge commands immediately. Saving the enable switch, NEM region, or spike threshold also reloads PowerSync automatically so the running handler uses the saved settings. In the mobile app, tap **Save Changes** after editing the switch.

If PowerSync already started a spike event, disabling the feature restores the tariff and operation mode it saved before that event. Tesla recovery also runs after a restart when spike detection is off. Failed restoration stays pending and is retried; PowerSync does not return Tesla to autonomous mode while its spike tariff still needs restoration. If the saved tariff is missing or invalid, check the warning log and restore the correct tariff in the Tesla app.

Monitoring Mode blocks new hardware commands and preserves pending recovery until control is permitted again. AEMO spike detection is separate from Amber Spike Protection and Price Spike Alerts. Turning it off does not stop ordinary Tesla tariff behaviour, Smart Optimization, or a user-started discharge.

## Field reference

### AEMO spike detection — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Enable spike detection | Required for Globird and AEMO VPP plans that include spike export payments. Disable if your plan does not pay for spike exports. | Saved/detected value or the form’s shown fallback |
| NEM region | Your NEM region determines which AEMO price feed is monitored. Check your electricity bill if unsure. | Saved/detected value or the form’s shown fallback |
| Spike threshold | Battery exports when the AEMO wholesale price exceeds this value. Default 3,000 in the selected market price unit matches most Globird and VPP plans. Only change if your plan specifies a different threshold. | Fallback 3000.0; 0–20000; step 100 |
