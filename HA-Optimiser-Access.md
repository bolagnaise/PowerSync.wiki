# HA optimiser access

[Configuration index](Configuration) · [Battery connections](Battery-System-Setup)

## HA optimiser access

Smart Optimization runs in your Home Assistant installation. A qualifying GitHub sponsorship or a Home Assistant optimiser subscription provides access. View current prices, signup terms, and cancellation in the [HA optimiser guide](https://powersync.cc/ha-optimiser). Monitoring, dashboards and manual controls remain available with free HA access.

1. Open **Configure > HA optimiser access** and choose **Start pairing**.
2. Sign in on the [HA account page](https://powersync.cc/app/ha), select a payment option or link a qualifying GitHub sponsorship, and approve the temporary code shown by your own HA instance.
3. Return to the same Home Assistant dialog and choose **Finish pairing** within ten minutes. If you closed that dialog, start pairing again and approve the new code.
4. Check the state shown in the access dialog. After an access gap, follow the recovery steps below.

If you disconnected this HA server on the account page and want to reconnect it, choose **Reset pairing** on that server before starting again. This gives the server a new local pairing identity.

Use the billing portal or GitHub Sponsors to cancel.

## Optimiser access and recovery

Use integration options → **HA optimiser access** → **Refresh access** to verify account status. Offline permission can last up to seven days within the verified access period. Use the Home Assistant account pairing to verify access for this installation.

If access ends, new optimiser actions pause and PowerSync attempts to restore only controls it owns. Failed restoration remains pending for retry, including after restart. Manual controls remain available. A newer manual or Boost EV session is preserved. If HA restarted and EV ownership is uncertain, stop the old optimiser session with the charger's normal manual controls. Do not remove a charger configuration while its recovery is pending.

When the access dialog asks you to resume, complete recovery, verify access and choose **Resume optimisation** for the intended entry. This clears the retained plan and requests a fresh one. Check **Enable Smart Optimization** and **Monitoring Mode** separately. The 24-Hour Optimizer Plan shows expired access, disabled settings, pending recovery or Resume required when applicable. For pairing a replacement HA server, first disconnect the old installation on the HA account page; local Reset pairing does not release the hosted installation slot or reset trial history.

The authenticated status API is `GET /api/power_sync/licensing?entry_id=<entry>`. It exposes enforcement mode, access state, fixed validity times, pairing, recovery and Resume flags. Activation, refresh and Resume mutations require an HA administrator. Do not post `.storage/power_sync.ha_licensing`, pairing codes, account tokens or payment credentials in support tickets.

Link your Discord account in the HA account page to verify priority HA support. Unlinking queues role removal and does not cancel your subscription.

## Field reference

### HA optimiser access — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Action | Select an action and choose Submit. Resume optimisation is only needed when requested above. Reset pairing disconnects this HA server. | Fallback refresh |

## Refer friends

Open **HA optimiser access** in the integration options to see your account's
referral code and link. Administrators can also use the **Refer friends** card
on the PowerSync dashboard. The same code is available in **Referrals** on your
PowerSync account, including from Cloud settings.

Your friend can choose Home Assistant or Cloud and must add the code before
their first subscription payment. Only you earn a free month, after that payment
succeeds. Trial periods and free invoices do not earn rewards. If you already
subscribe through Stripe, your next full monthly renewal is free automatically.
If you subscribe to both products when your friend pays, both receive a free
renewal, including the current Cloud plan.

Free accounts can earn and bank rewards. Activate a banked reward for one
product from the referral page by verifying a card and agreeing to automatic
renewal. No initial payment is required; normal monthly billing starts after
the free month unless you cancel. GitHub sponsorship alone does not redeem
Stripe rewards.

You can earn up to 12 rewards each UTC calendar year across both products.
Unused rewards do not expire and cover successive renewals. Self-referrals,
detected shared payment identities and repeated paying accounts do not qualify.
A refunded or disputed referral payment can reverse unused rewards. New HA
optimiser trials need no card when the integration reports an eligible battery
system serial, with one HA trial per system and per Home Assistant; otherwise
they require card verification and are limited per account and detected payment
identity. PowerSync Cloud trials need no card: the free seven
days start once you link a battery system, car or Tesla account, with one Cloud
trial per system, car and Tesla account. Referral information being unavailable does not
change your existing optimiser access.

To enforce one trial per system, the integration sends your battery system
serials and a hashed Home Assistant instance ID with each licence refresh.
PowerSync stores only keyed hashes of them.

Minimal hashed account and payment-identity receipts are retained after account
deletion to enforce trial limits and first-payment eligibility. Full card details
stay with Stripe. Recovering earned rewards after deletion requires verification
of your PowerSync sign-in email. If separate legacy accounts share an identity,
contact PowerSync support to link them before claiming rewards.

When new rewards are unavailable, HA displays that status. Existing rewards
remain on your account and your optimiser access is unchanged.
