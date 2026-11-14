# AGL Battery Rewards

Open **Configure > Electricity pricing & provider** and select **AGL Battery Rewards**. Check the address-specific Energy Price Fact Sheet; the supported seasonal template is not a universal AGL tariff.

## Import tariff setup

**Import tariff setup** selects manual entry or the opt-in Ausgrid seasonal schedule. With the seasonal choice, enter the summer/winter peak and off-peak import rates from the offer. Peak import is 15:00–21:00 every day in November–March and June–August. April–May and September–October are all off-peak, using the April–October off-peak rate. With manual entry, continue into the shared [tariff editor](Tariffs-and-Time-Periods).

Configure **17:00–21:00 feed-in tariff** and **Off-peak feed-in tariff** from the written plan. The evening export window applies daily. AGL's manual tariff editor collects import periods; its export rates are applied separately. Rate selectors retain hundredths of a cent where shown, so do not round a written rate to a whole cent.

Daily/monthly supply fields belong to this provider model. For a Cost Neutral target, review **Smart Optimization > Core goals > Daily supply charge** separately. AGL VPP events are a different feature; choosing AGL pricing does not enroll PowerSync as a VPP controller.

The evening export reward retains your configured import prices. A peak import period continues through the reward window even when the tariff also has an all-day off-peak fallback.

Updating and restarting automatically repairs unchanged generated reward schedules using their saved import tariff and reward settings, along with unchanged older automatic calendars. Hand-edited schedules are preserved; review and save those through the tariff editor if their reward periods overlap incorrectly.

For a fresh setup, including reinstalling the integration, the tariff chosen
during setup replaces any tariff retained from an earlier installation.

## Verify

Check weekday/weekend and summer/winter import prices plus the evening export boundary against the account's fact sheet. Save provider settings and inspect the tariff schedule/current prices. Provider pricing is separate from [AEMO spike detection](Provider-AEMO-VPP) and battery connection permissions.

## Field reference

The tables use the current form labels and help text. They list the conditional field union: a field can be hidden for a different battery, provider, route or available integration. The instructions above explain those conditions. Existing saved/discovered values take precedence over fresh fallbacks. Rate units follow the provider; check the displayed currency/energy unit.

### AGL Battery Rewards — initial setup

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Import tariff setup | Automatic Ausgrid seasonal TOU uses 15:00-21:00 peak every day in November-March and June-August; April-May and September-October are all off-peak. Choose manual entry for a different offer. | Fallback manual |
| Summer off-peak import rate | Enter the cents/kWh rate from your configured AGL/Ausgrid offer (November through March). | Fallback 20.0; 0–200; step 0.01 |
| Summer peak import rate | Enter your daily 15:00-21:00 peak rate in cents/kWh (November through March). | Fallback 35.0; 0–200; step 0.01 |
| April-October off-peak import rate | Enter your off-peak rate in cents/kWh for April through October, including the all-off-peak April-May and September-October months. | Fallback 20.0; 0–200; step 0.01 |
| Winter peak import rate | Enter your daily 15:00-21:00 peak rate in cents/kWh (June through August only). | Fallback 35.0; 0–200; step 0.01 |
| 17:00-21:00 feed-in tariff | Total export rate, not a bonus added to the off-peak rate. AGL currently advertises 28c/kWh; confirm your offer. | Fallback 28.0; 0–200; step 0.01 |
| Off-peak feed-in tariff | Export rate outside 17:00-21:00. AGL currently advertises 3c/kWh; confirm your offer. | Fallback 3.0; 0–200; step 0.01 |
| Daily supply charge ($) | Fixed daily supply charge from your current AGL offer. This is also used by demand-charge cost tracking. | Fallback 0.0; 0.0–500.0; step 0.01 |
| Monthly supply charge ($) | Fixed monthly supply charge from your current AGL offer. Leave at 0 if your bill only has a daily charge. | Fallback 0.0; 0.0–500.0; step 0.01 |

### AGL Battery Rewards — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Import tariff setup | Automatic Ausgrid seasonal TOU uses 15:00-21:00 peak every day in November-March and June-August; April-May and September-October are all off-peak. Choose manual entry for a different offer. | Saved/detected value or the form’s shown fallback |
| Summer off-peak import rate | Enter the cents/kWh rate from your configured AGL/Ausgrid offer (November through March). | 0–200; step 0.01 |
| Summer peak import rate | Enter your daily 15:00-21:00 peak rate in cents/kWh (November through March). | 0–200; step 0.01 |
| April-October off-peak import rate | Enter your off-peak rate in cents/kWh for April through October, including the all-off-peak April-May and September-October months. | 0–200; step 0.01 |
| Winter peak import rate | Enter your daily 15:00-21:00 peak rate in cents/kWh (June through August only). | 0–200; step 0.01 |
| 17:00-21:00 feed-in tariff | Total export rate, not a bonus added to the off-peak rate. AGL currently advertises 28c/kWh; confirm your offer. | 0–200; step 0.01 |
| Off-peak feed-in tariff | Export rate outside 17:00-21:00. AGL currently advertises 3c/kWh; confirm your offer. | 0–200; step 0.01 |
| Daily supply charge ($) | Fixed daily supply charge from your current AGL offer. This is also used by demand-charge cost tracking. | 0.0–500.0; step 0.01 |
| Monthly supply charge ($) | Fixed monthly supply charge from your current AGL offer. Leave at 0 if your bill only has a daily charge. | 0.0–500.0; step 0.01 |
