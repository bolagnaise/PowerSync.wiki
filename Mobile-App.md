# PowerSync Mobile

PowerSync Mobile can connect to your Home Assistant server or sign in to PowerSync Cloud. Check the active connection in **Settings > Connection** before changing settings. Use the Cloud guide for hosted account or site setup. [PowerSync Cloud](https://powersync.cc/guide/)

## Home Assistant connection

1. In Home Assistant, open your profile's **Security > Long-Lived Access Tokens** and create a token for the app.
2. In PowerSync Mobile, open **Settings > Connection** and choose **Connect Home Assistant**. If currently connected to Cloud, choose **Use Home Assistant instead**. To edit an existing Home Assistant connection, choose **Server and token**.
3. Enter the **Home Assistant URL** reachable from your phone and the **Long-Lived Access Token**, then select **Test Connection** and save. Keep the token private, and revoke it in your Home Assistant profile if you lose the phone.

For local addresses, check that your phone is on the right network. Use a secure address when connecting remotely. Demo mode shows sample data.

## Find controls

| In the app | More information |
| --- | --- |
| **Settings > Battery & site > Battery system** | [Battery connection requirements](Battery-System-Setup) |
| **Settings > Battery & site > Local gateway** | [Powerwall gateway pairing](Battery-System-Setup#powerwall-local-control-pairing) |
| **Settings > Optimizer > Optimizer settings** | [Optimization settings](Optimization-Settings) |
| **Settings > Energy & tariff > Electricity plan** | [Electricity providers](Electricity-Providers) |
| **Settings > Energy & tariff > Weather and solar forecast** | [Forecast setup](Weather-and-Solar-Forecasts) |
| **Settings > EV > EVs and chargers** | [EV charging](EV-Smart-Charging) |
| **Automations** | [Controls and automations](Controls-and-Automations) |

Menu entries depend on the connection and the capabilities Home Assistant reports. Use [Home Assistant Configure](Configuration) for settings exposed there.

## Check what the app shows

Verify the active server and the freshness of its readings. The Action Plan describes expected behaviour. To check a control, compare measured power and device readback. For chart meanings and billing estimates, see [Dashboard Setup](Dashboard-Setup#mobile-energy-summary).

[iOS TestFlight](https://testflight.apple.com/join/FhnUtSFy) · [Android Google Play](https://play.google.com/store/apps/details?id=com.powersync.mobile)

<a id="push-notifications-v250"></a>

## Push notifications

Enable app notifications and keep your Home Assistant connection configured. PowerSync can send events such as AEMO spike start or end, failed PowerSync automation actions and expired force timers. It can also ask whether an away car is coming home tonight, with **Before**, **After** and **Not tonight** buttons; see [Coming-home question](EV-Smart-Charging#coming-home-question).

## Client-only tariff allowance controls

For compatible tariffs, the custom-tariff editor offers **Daily Import Allowance**, its window and kWh limit, **Price after allowance**, and an option to stop discretionary battery grid charging at the allowance. The HA custom-tariff wizard does not expose these fields. Set the allowance to match the written plan. To stop EV charging or restore another mode at a measured threshold, use an **Import kWh** automation.
