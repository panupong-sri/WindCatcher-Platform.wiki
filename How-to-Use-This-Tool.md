*The design workflow, and what each tab is for.*

WindCatcher is organized as a left-to-right design workflow — pin a site, pick a turbine, then either check that one turbine’s output or lay out a whole farm and simulate wake effects between machines.

## Suggested order

1. **Single Turbine** — pin a location on the map or enter its coordinates, read its wind rose and Weibull climatology, pick a turbine (or build a custom one), and get an annual energy estimate for one machine.
2. **Wind Farm Design** — let the page find the best turbine and layout for a size in MW, or place turbines yourself. Choose a wake deficit model, and simulate the whole farm — yearly energy, when in the year it comes, and what wakes cost each turbine. Say if the farm is on land or at sea, and place its substation to see the cable route. The last step shows the same wake physics as a 3D flow field around the farm.
3. **Financial** — turn that farm into a build cost, a yearly running cost and a return, with a loan and tax, and take the sheets to Excel.

[![Fig. — What feeds what](images/WindWorkflowDiagram.png)](https://windcatcher-platform.vercel.app/wiki#w-how-to-use)

The wind resource (16 direction sectors, each with its own Weibull fit) and the turbine's power and thrust curves feed every result. Single Turbine adds them up for one machine. Wind Farm adds the layout and a wake model, and its last step draws the same wakes in 3D. Financial prices that farm. Onshore or offshore changes how long wakes last and what everything costs.

[Try it live →](https://windcatcher-platform.vercel.app/wiki#w-how-to-use)

| Tab | Input | Output |
| --- | --- | --- |
| Single Turbine | Location, hub height, turbine model | Wind rose, Weibull fit, annual energy, capacity factor, wind and power through the year, other turbines at the site |
| Wind Farm Design | Onshore or offshore, farm size in MW or your own layout, site point or outline, substation and grid point, wake model | Cable route, recommended turbine and layout, sensitivity charts, farm AEP, wind and power through the year, wake loss by turbine, month and direction, wake map, 3D wake volume with streaks and section planes |
| Financial | The simulated farm, unit costs, price, loan and tax | CAPEX and OPEX sheets, project and owners' IRR, NPV, LCOE, payback, loan cover, what changes the return, Excel file |
