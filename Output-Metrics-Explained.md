*What AEP, capacity factor, and wake loss actually mean.*

## Annual energy production (AEP)

AEP integrates the turbine’s power curve against the Weibull-fit wind speed distribution in every direction sector, weighted by how often the wind blows from that sector, then sums across a full year of hours:

```math
AEP = 8760 \sum_{i=1}^{16} p_i \int_0^\infty f_i(v)\, P(v)\, dv
```

- $`p_i`$: frequency of wind from sector i (from the wind rose)
- $`f_i(v)`$: that sector's Weibull wind speed distribution
- $`P(v)`$: the turbine's power curve

[![Fig. — AEP = frequency × power, integrated](images/AepFigure.png)](https://windcatcher-platform.vercel.app/wiki#w-output-metrics)

A single-sector version of the AEP integral (the app sums this over all 16 sectors, weighted by p\_i). Top: how many hours per year the wind blows at each speed. Middle: what the turbine produces at that speed. Bottom: their product × 8760 h — the energy each wind speed contributes. The area under the bottom curve is the AEP. Most energy comes from winds around 10.3 m/s here, well above the mean — so a turbine with a lower rated speed (IEA37) earns a much higher capacity factor at a moderate site.

[Try it live →](https://windcatcher-platform.vercel.app/wiki#w-output-metrics)

In practice the sum runs over every whole degree of wind direction and every whole m/s from 3 to 25, and the curve is read at the site’s air density. We compared this with the turbine’s power in each of 26,000 real hours, for eight turbines at three sites. The yearly energy was 0 to 4% lower than from the hours.

> [!NOTE]
> AEP here is after wakes only. Repairs, cable losses and dirty blades come off later, on the Financial page (8% unless you change it).

## Capacity factor

```math
CF = \frac{AEP}{P_\text{rated} \times 8760\,\text{h}} \times 100\%
```

The share of its full power a turbine makes on average. Wind farms on land finished in 2024 reach 34% on average worldwide (IRENA). Weak-wind sites such as most of Thailand give less, and a large rotor for the same rated power gives more.

## Wake loss

```math
\text{Wake loss} = \left(1 - \frac{AEP_\text{with wake}}{AEP_\text{no wake}}\right) \times 100\%
```

Computed both for the whole farm and per turbine — a turbine deep inside a farm, frequently downwind of others, shows a much higher wake loss than one on the upwind edge. This is the clearest sign that a layout is packed too tightly.

It also changes through the year. Turbines in a line shelter each other only when the wind blows along that line, and wakes cost most in medium wind: in strong wind even a slowed turbine still reaches full power. Wind Farm Design therefore shows the loss by month and by wind direction.

## Power hour by hour

The yearly energy comes from the smooth Weibull curve. To show when it comes, the page also works out the power of every turbine in each real hour of three years, wakes included. The two totals differ a little, so the monthly figures are scaled to match the yearly energy. Daily power is left as it is.
