*How the Financial page turns a farm design into an IRR.*

PyWake gives the farm’s yearly energy after wakes. It knows nothing about money, so the rest is WindCatcher’s own yearly cash flow: everything is built in year 0 and sold from year 1.

## Energy sold

```math
E_y = AEP\,(1-\ell)\,(1-z\,\sigma)\,(1-a)^{\,y-1}
```

*Energy sold in year y*

- $`\ell`$: Other losses: repairs, cables, dirty blades
- $`\sigma`$: Uncertainty of the yearly energy
- $`z`$: 0 for P50, 0.67 for P75, 1.28 for P90
- $`a`$: Energy lost to ageing each year

## Build and running cost

Both totals start from IRENA’s averages for 2024, the same as on Wind Farm Design. NREL’s reference wind farms (2024 edition) give each part’s share of the build cost. On land the build cost is adjusted for turbine size, and the split of the running cost is our own estimate.

| Part | Grows with |
| --- | --- |
| Turbine, transport, foundation, installation, service | Number of turbines |
| Cables between turbines | Length of the circuits on the map |
| Roads (on land) | Length of the shortest network between turbines, plus 7D to the road outside |
| Line to the grid (on land) | Its length, at our own rough $150,000 per km |
| Export cables (at sea) | Distance to shore, times one cable for every 300 MW |
| Substation, development, management, finance, insurance, sea lease | MW |
| Land rent (on land) | Area of the farm with its setback |

Roads, cables and land match the average at 7 rotor diameters per turbine, which is our assumption. A wider farm loses less to wakes but pays more here.

## Farms at sea

IRENA’s 2024 average at sea is <span>$</span>2,852 per kW to build and <span>$</span>102 per kW a year to run, against <span>$</span>1,041 and <span>$</span>38 here on land. Foundations, subsea cables, the platform for the substation and work from ships make the difference. Turbines stand on the seabed down to 60 m. In deeper water they float, which costs 36% more to build in NREL’s study, but 20% less to run.

```math
f = e^{\,0.0182\,(d-34)}
```

*What water depth d, in metres, does to the cost of fixed foundations and their installation*

The formula is a fit to monopile prices by E. Rosenauer (University of Michigan, 2014) and is 1 at NREL’s depth of 34 m. The prices scatter widely, and an older European study found a steeper rise, so treat the effect of depth as rough. All turbine sizes cost the same per kW at sea, because the size study covers land only.

A small farm near the coast can skip the platform: choose the substation on shore, and the circuits run straight to land.

## An example

The page’s own calculation for a farm of about 30 MW, with every starting value left alone.

| Step | Value | From |
| --- | --- | --- |
| Farm | 9 × Low-wind 3.35 MW, 30.1 MW | Near Huai Bong, laid out by the optimizer, with 6.3% wake loss |
| Energy after wakes | 53.8 GWh a year | The simulation |
| Energy sold in year 1 | 49.5 GWh | 8% other losses taken off |
| Build cost | <span>$</span>30.1M (<span>$</span>999 per kW) | The CAPEX sheet, with 3.7 km of cable and no grid line |
| Running cost in year 1 | $1.0M | The OPEX sheet |
| Income in year 1 | $4.5M | ฿3.1014 less ฿0.01 per kWh, at ฿34 to the dollar |
| Project IRR after tax | 8.6% | No loan |
| Owners' IRR | 13.1% | 70% borrowed at 5.5% for 15 years |
| LCOE | ฿2.75 per kWh | A return of 7.1% a year, inflation included |

## Where the starting values come from

| Value | Start | Source |
| --- | --- | --- |
| Price | ฿3.1014 per kWh, fixed | Thailand's wind tariff for 2022 to 2030, made for land. We found none for the sea |
| Power Development Fund | ฿0.01 per kWh | A news report. Check it with the regulator (ERC) |
| Tax | 20%, after 8 years without | Thailand's company tax, and what BOI promotion can give. Check the current notice |
| Loan | 70% at 5.5% for 15 years | Our assumption |
| Other losses and ageing | 8%, then 0.5% a year | Our assumption, used at sea too, where repairs take longer |
| Uncertainty | 10% | Our assumption. It only matters for P75 and P90 |
| Inflation, exchange rate | 2%, ฿34 to the dollar | Our assumption |

## Returns

```math
0 = \sum_{y=0}^{N} \frac{CF_y}{(1+IRR)^y}
```

*The IRR is the yearly rate at which money out equals money back*

| Result | Meaning |
| --- | --- |
| Project IRR | Return on the whole build cost, as if there were no loan. Shown before and after tax |
| Owners' IRR | Return on the owners' own money, after the loan payments and tax. Also called equity IRR |
| NPV | What the project adds in today's money above the return you want, after tax |
| LCOE | The flat price that covers all costs before tax, including inflation |
| Loan cover (DSCR) | Cash of a year over that year's loan payment. Below 1, the farm can't pay |

All money includes inflation, because Thailand’s wind tariff stays at ฿3.1014 per kWh for 25 years while running costs rise. Tax is paid on income less running cost, loan interest and an equal yearly write-off of the build cost. Past losses lower later tax.

> [!WARNING]
> An early estimate, not financial advice. Left out: the line to the grid until you set it, taking a farm on land down at the end, carbon credits, cash within a year, Thailand’s 5-year limit on using past tax losses, and the limit on the BOI tax holiday (up to the amount invested). Loan terms, losses and write-off time are our assumptions.

See also [the farm optimizer](https://github.com/panupong-sri/WindCatcher-Platform/wiki/How-the-Farm-Optimizer-Chooses) and [Financial](https://windcatcher-platform.vercel.app/financial).
