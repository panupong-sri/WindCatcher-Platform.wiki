*Why turbines downwind of each other produce less — and the four models WindCatcher offers.*

A turbine extracts kinetic energy from the wind, so the air leaving its rotor is slower and more turbulent than the free-stream flow — this is the wake. Any turbine placed downwind sees reduced wind speed and produces less power. Wake deficit models are the engineering equations that predict how much slower, and over what distance the wake recovers.

| Model | Approach | Notes |
| --- | --- | --- |
| Jensen (NOJ) | The wake is a cone with the same wind speed all across it | The oldest and simplest. The default |
| Bastankhah-Gaussian | A bell curve: slowest in the middle, fading to the sides | Closer to the measured shape of a wake |
| Larsen (GCL) | A smooth profile from turbulence theory, by Risø/DTU | The only one of the four that uses turbulence intensity |
| IEA37 Simple Gaussian | The bell curve with a fixed starting width | From the IEA Task 37 layout studies |

[![Fig. — One V80's wake under three models](images/WakeModelFigure.png)](https://windcatcher-platform.vercel.app/wiki#w-wake-models)

Top view, wind from the left. Jensen assumes a top-hat wake — the same deficit everywhere inside a straight-edged cone, nothing outside. At sea the cone widens more slowly, so the wake stays strong for longer. The two Gaussian models spread the deficit as a bell curve: deeper on the centreline, softer at the edges, and wider. Raise the wind speed and Ct falls (the turbine pitches its blades), so every wake weakens — which is why wake losses shrink in strong winds. These far-wake models aren't meant for the first \~2 D (grey band) — Bastankhah's formula even saturates to a full stop there. Formulas re-implemented from PyWake with the simulator's settings. Larsen (GCL) is not drawn here.

[Try it live →](https://windcatcher-platform.vercel.app/wiki#w-wake-models)

## How fast a wake widens

```math
\frac{\Delta v}{v} = \frac{1 - \sqrt{1 - C_t}}{(1 + 2k\,x/D)^2}
```

*Jensen: share of the wind speed lost, x metres behind a rotor of diameter D*

The wake decay k decides how soon the wind recovers. WindCatcher uses 0.075 on land, the default of [DTU’s WAsP](https://wasp.dtu.dk/software/wasp/wake-effect-model), and 0.05 at sea, where the air is calmer and wakes last longer. [Duc et al. (2019)](https://wes.copernicus.org/articles/4/287/2019/) give these two as the usual values, and WAsP advises no less than 0.04 at sea. PyWake’s own default is 0.1, which gives smaller losses. The other three models keep PyWake’s settings, on land and at sea.

## Adding wakes together

A turbine often stands in several wakes at once. Jensen and the two bell-curve models add the losses as the root of the sum of squares, so a second wake hurts less than the first. Larsen adds them directly, which makes it stricter for large, dense farms.

## The models disagree

The same 20 turbines of 3.35 MW, in 4 rows of 5, 7D between rows and 5D within them:

| Site | Mean wind | Jensen | Bastankhah | Larsen | IEA37 |
| --- | --- | --- | --- | --- | --- |
| Huai Bong, on land | 5.2 m/s | 11.3% | 12.3% | 11.5% | 10.2% |
| Gulf of Thailand | 5.3 m/s | 15.4% | 14.7% | 16.1% | 11.8% |
| North Sea, off Denmark | 9.6 m/s | 5.2% | 5.1% | 6.5% | 3.9% |

None of them is the right one everywhere. Treat the gap between them as part of the uncertainty. After choosing a design, Wind Farm Design can check your layout with all four.

## The wake map

The wake map in Wind Farm Design shows effective wind speed across the whole site for a chosen wind direction and speed — this is the same deficit calculation, evaluated on a grid instead of just at turbine hub locations, so you can see the wake “shadow” stretching downwind of each machine.
