*Where the wind climate actually comes from, and how it's turned into a wind rose.*

WindCatcher pulls historical hourly wind data from [Open-Meteo’s historical weather archive](https://open-meteo.com/en/docs/historical-weather-api) — a free, global weather API. For these years it holds ECMWF’s IFS weather model on a 9 km grid: model output, not measurements at the site. Both wind speed and direction are fetched at 10 m and 100 m, for every hour of 2021–2023, together with temperature and air pressure near the ground.

## Extrapolating to hub height

Wind speed increases with height above ground. The two model levels let WindCatcher fit a power-law shear exponent per timestep, then extrapolate to the turbine’s actual hub height:

```math
v(h) = v_\text{ref} \left(\frac{h}{h_\text{ref}}\right)^{\alpha}
```

- $`v_\text{ref}`$: model wind speed at the 10 m or 100 m reference height
- $`\alpha`$: shear exponent — fit from the 10m/100m pair, clamped to 0.05–0.4 to avoid noisy extrapolation

[![Fig. — From two measurement heights to hub height](images/ShearFigure.png)](https://windcatcher-platform.vercel.app/wiki#w-wind-climatology)

The same power law and clamp the backend uses (\_shear\_extrapolate): α is fit from the 10 m / 100 m pair and clamped to 0.05–0.4; heights ≥ 55 m extrapolate from 100 m, lower ones from 10 m. Push the 100 m speed far above the 10 m speed and the clamp kicks in — the profile then no longer passes through both measurements. Because power scales with v³, a modest speed gain at hub height is a large energy gain.

[Try it live →](https://windcatcher-platform.vercel.app/wiki#w-wind-climatology)

## Wind rose & Weibull fit

Every hourly reading is binned into one of 16 compass sectors (22.5° wide) by direction, and a Weibull distribution is fit to the wind speeds in each sector independently — this is the wind rose you see on the Single Turbine tab, and it’s exactly what feeds PyWake’s site model:

```math
f(v) = \frac{k}{a}\left(\frac{v}{a}\right)^{k-1} \exp\left[-\left(\frac{v}{a}\right)^{k}\right]
```

- $`a`$: Weibull scale parameter (m/s) — roughly the typical wind speed for that sector
- $`k`$: Weibull shape parameter — lower k means more variable wind, higher k means more consistently near the average

[![Fig. — Weibull distribution: how often vs how much energy](images/WeibullFigure.png)](https://windcatcher-platform.vercel.app/wiki#w-wind-climatology)

Blue: the share of hours at each wind speed. Orange: the share of the wind's kinetic energy carried at each speed (v³ × frequency, normalized). Energy sits well to the right of the typical speed — rare strong winds carry a large part of the yield — which is why a small change in A moves AEP so much, and why lower k (gustier wind) raises power density at the same mean.

[Try it live →](https://windcatcher-platform.vercel.app/wiki#w-wind-climatology)

[![Fig. — Wind rose → one Weibull per sector](images/WindRoseFigure.png)](https://windcatcher-platform.vercel.app/wiki#w-wind-climatology)

Mock climate with a dominant west-south-westerly. Each wedge's length is how often the wind blows from that sector; its colour bands split those hours by speed. Click a wedge: the right-hand chart shows that sector's own Weibull fit — exactly the (p\_i, A\_i, k\_i) triplet PyWake's UniformWeibullSite receives — against the all-direction mix.

[Try it live →](https://windcatcher-platform.vercel.app/wiki#w-wind-climatology)

> [!NOTE]
> Wind direction convention throughout WindCatcher is meteorological — 0° is wind blowing *from* the North, 90° from the East — matching PyWake’s own convention.

> [!WARNING]
> Open-Meteo doesn’t provide turbulence intensity, so WindCatcher assumes 10% on land and 6% at sea. Only the Larsen wake model uses it. You can change it when that model is chosen.

## Reading the year

After a calculation, both design pages show every day of 2021 to 2023 as a clock: one spoke per day, longer for more wind. Turn its hand to choose a month. The rose beside it shows where that month’s wind came from, and the dashed outline is the whole year. In the roses the *area* of a petal is its share, not its length, so a petal twice as long stands for four times as much.

The average day comes with a band that holds 8 of every 10 hours. A wide band means the wind is hard to predict from the hour alone. Hours are local solar time, so the sun is highest at about 12:00.
