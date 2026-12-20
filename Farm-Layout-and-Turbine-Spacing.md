*Why turbines can't be packed arbitrarily close together.*

Spacing is expressed in multiples of rotor diameter (D) rather than metres, since the right spacing scales with turbine size, not a fixed distance. The Wind Farm Design tab’s grid generator uses three parameters:

| Parameter | Common starting point | Why |
| --- | --- | --- |
| Row spacing (downwind) | 5–9 D | Gives the wake room to recover in speed before the next row |
| Column spacing (crosswind) | 3–5 D | Limits sideways wake overlap between neighbouring turbines |
| Row stagger | Optional, in D | Offsetting alternating rows can reduce direct wake alignment for a dominant wind direction |

[![Fig. — A V80 farm, its wakes, and the loss rose](images/FarmWakeFigure.png)](https://windcatcher-platform.vercel.app/wiki#w-farm-layout)

Layout from the app's own generateGrid() (rows along y, columns along x, stagger shifts alternate rows); wakes from the models above, superposed root-sum-square and cascaded turbine by turbine as PyWake does. Each label is that turbine's output as % of an unwaked V80. The lower chart spins the wind through 360°: spikes are directions where turbines line up behind each other — the 'streets' a stagger or rotation breaks up. A real AEP weights these by the site's wind rose and all wind speeds; this is one speed only.

[Try it live →](https://windcatcher-platform.vercel.app/wiki#w-farm-layout)

## Cables and the substation

One cable carries only so much power, so turbines are split into circuits that each run back to the substation. The page starts with a cable from every turbine and keeps joining turbines where that saves the most, until no circuit can grow without passing the limit (the Esau–Williams method). The result is close to the shortest route, but not always the shortest.

The limits of 30 MW on land and 40 MW at sea are our assumptions for 33 and 66 kV cables. The substation starts where the farm needs the least cable. Lines are straight, may cross, and ignore roads, slopes and the seabed. Moving the substation doesn’t change the wakes, so there is no need to simulate again.

> [!TIP]
> Tighter spacing fits more nameplate capacity onto a given site but increases wake loss — the Wind Farm Design tab lets you feel that trade-off directly: pack turbines closer, re-simulate, and watch farm AEP and wake loss move in opposite directions.

> [!WARNING]
> Layouts are capped at 60 turbines per simulation, to keep the wake calculation (run across a full wind speed × direction sweep) fast enough for an interactive “Simulate” button.
