# EV load management

Open **Configure > EV load management** to cap PowerSync-managed EV current using measured headroom on each phase. Set up the [vehicle or charger](EV-Smart-Charging) first.

1. Select your actual **Home electrical phases** and assign the matching grid-current sensor for each phase. Use readings in amps at the mains connection.
2. Enter the approved **Mains limit per phase** and keep a **Safety margin per phase** for measurement and command latency.
3. Turn on **Enable phase-aware EV load management**. Compare phase assignment, current signs, fresh timestamps and measured charging current after saving.

Missing, stale or invalid phase readings can pause managed charging. Check the sensor before raising a limit. PowerSync applies the lowest applicable charger, session and site ceiling, including for deadline charging. Keep the installation's certified breaker and EVSE protection in place.

## Field reference

### EV phase load management — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Home electrical phases | Single-phase homes only need the L1 sensor; three-phase homes need all three. | Saved/detected value or the form’s shown fallback |
| Enable phase-aware EV load management | When enabled, invalid, missing, or stale phase telemetry stops PowerSync-managed EV charging. | Saved/detected value or the form’s shown fallback |
| Mains limit per phase | Continuous current limit for each mains phase. Use the site-approved value. | 0–400 A; step 1 |
| Safety margin per phase | Headroom retained below the configured limit to allow for telemetry and command latency. | 0–100 A; step 0.5 |
| L1 grid current sensor | Sensor at the grid connection reporting L1 current in amps. | Saved/detected value or the form’s shown fallback |
| L2 grid current sensor | Sensor at the grid connection reporting L2 current in amps. Three-phase only. | Saved/detected value or the form’s shown fallback |
| L3 grid current sensor | Sensor at the grid connection reporting L3 current in amps. Three-phase only. | Saved/detected value or the form’s shown fallback |
