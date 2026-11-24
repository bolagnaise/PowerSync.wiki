# Current configuration limitations

Look up the relevant menu in the [configuration index](Configuration) first. Which settings appear depends on your battery connection and electricity provider.

| When | What to check |
| --- | --- |
| You rely on existing grid-charge blackout windows | Before PowerSync v2.12.1815, the grouped **Smart Optimization** form could clear saved windows. In v2.12.1815 and later, use **Grid & site constraints** to view and edit them. |
| A Tesla token edit opens an unexpected pricing form | Check the displayed provider before submitting rates. Open **Electricity pricing & provider** to verify the saved provider. |
| The first Amber setup skips site selection | Check the NMI or site under the later Amber pricing options after connecting. |
| You change battery brand | Most brands are saved before their new connection is validated. Keep the previous connection details in case you need to switch back. Amber Smart Shift validates its account and site before replacing the connection. |
| The SolarEdge connection entry is unlabelled | The English options menu has no label for that entry. Check the route in the [SolarEdge setup guide](Battery-SolarEdge). |
| You need a positive grid-charge price cap at or below 1 c/kWh | The HA form can interpret that range in major currency units. Leave zero or blank only if you intend to disable the cap. Keep the actual tariff rates unchanged. |
| You need active flexible-export enforcement | **Network export limits / Flexible Exports** supports Off and Monitoring. Keep your approved export limiter in charge. [Network export limits](Network-Export-Limits) |

Spread Import and Spread Export require configured local dispatch on Tesla. Amber Forecast Confidence applies to Amber, and independent stack balancing applies to eligible Neovolt setups. [Optimization settings](Optimization-Settings) · [Neovolt](Battery-Neovolt)
