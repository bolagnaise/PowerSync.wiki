# Other / Custom TOU

Choose **Other / Custom TOU** in [Electricity pricing & provider](Electricity-Providers) to enter your own flat or time-of-use tariff.

## Configure the tariff

Follow [Tariffs and time periods](Tariffs-and-Time-Periods) for flat rates, TOU periods, applicable days, seasons, default rates and editing/removal. Keep real import and feed-in rates; use optimizer restrictions for dispatch preferences rather than changing tariff truth.

For non-Tesla systems the tariff is normally an internal PowerSync price source; it does not itself program battery charge/discharge timers. For Tesla, an available stored Tesla tariff can remain the normal source depending on provider mode. Check the actual tariff schedule and [connection method](Connection-Methods) before assuming the custom entry overrides hardware pricing.

## Capped allowances

Use a provider’s dedicated settlement model when your plan caps free import or premium export. The [tariff editor guide](Tariffs-and-Time-Periods#supply-charges-and-capped-allowances) explains which allowances require separate configuration.

## Verify and save

Save the complete editor to activate **Other / Custom TOU**. The integration displays **PowerSync Custom TOU**. Verify pricing against your tariff at the current local time and the next boundary. See [verify the price source](Electricity-Providers#verify-the-price-source).
