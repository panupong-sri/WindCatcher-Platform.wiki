*What a power curve means, and where the preset turbines come from.*

The catalog holds 11 turbines from [PyWake](https://topfarm.pages.windenergy.dtu.dk/PyWake/), the simulation library of DTU Wind. Four are real or published designs. The other seven have curves that PyWake calculates from rotor size and rated power.

| Turbine | Rotor and hub | Wind class | What it is |
| --- | --- | --- | --- |
| Vestas V80, 2 MW | 80 m, 70 m | I | The turbine of the Horns Rev 1 sea wind farm |
| Vestas V52, 850 kW | 52 m, 44 m | I | A small, older turbine |
| DTU 10 MW | 178 m, 119 m | I | A published research design for the sea |
| IEA 3.35 MW | 130 m, 110 m | III | A research design for layout studies. Never recommended: its simplified curve gives too little energy in weak wind |
| Low-wind 3.35 MW | 130 m, 110 m | III | Generic. The same size as the IEA turbine, with a realistic curve |
| Generic 2, 4 and 6 MW, large rotor | 106, 148 and 182 m, on 90, 110 and 125 m towers | III | For weak wind |
| Generic 2, 4 and 6 MW, small rotor | 88, 124 and 152 m, on 80, 95 and 110 m towers | II | For medium wind |

## Your own turbine

Paste the maker’s table of wind speed and power if you have it. With only headline numbers, PyWake estimates the curves from the rotor, rated power, cut-in and cut-out, so the rated wind speed is a result and not something you enter. We compared such estimates with the V80, V52 and DTU curves at a weak and a strong site: yearly energy was 1 to 10% off, usually too high.

## Reading a power curve

At a given air density, a turbine’s power depends on the wind speed. Three speeds matter most:

| Point | Meaning |
| --- | --- |
| Cut-in | Lowest wind speed at which the turbine makes power |
| Rated | Wind speed at which the turbine first reaches its rated (maximum) power output |
| Cut-out | Wind speed above which the turbine shuts down to protect itself from mechanical loads |

Power curves are given for standard air, 1.225 kg/m³. Warm or high sites have thinner air, so the same wind carries less energy. WindCatcher takes the mean air density at hub height and reads the curve at a corrected speed:

```math
v_\text{eq} = v \left(\frac{\rho}{1.225}\right)^{1/3}
```

Rated power stays the same: in thin air the turbine only needs a little more wind to reach it.

Between rated and cut-out, output holds flat at rated power via pitch control — this is why power curves have a distinctive S-curve-then-plateau shape rather than rising forever with wind speed.

## Thrust coefficient (Ct)

Alongside the power curve, every turbine also has a thrust coefficient curve — how much of the wind’s momentum the rotor extracts at each wind speed. Ct is what actually drives the wake deficit models: a turbine extracting more momentum casts a stronger wake behind it.

[![Fig. — Real PyWake power, thrust and efficiency curves](images/PowerCurveFigure.png)](https://windcatcher-platform.vercel.app/wiki#w-turbine-catalog)

Curves are a snapshot of four of the simulator's turbines. Top: power — zero below cut-in (region I), a roughly cubic climb (II), a pitch-controlled plateau (III), shut-down past cut-out (IV). Middle: thrust coefficient Ct, the input that drives every wake model — high in region II, shed by pitching in III. Bottom: power coefficient Cp = P ÷ (½ρAv³), the fraction of the wind's power captured, which can never exceed the Betz limit of 16/27. 'Show' adds the curves a custom turbine gets from the same rotor, rated power, cut-in and cut-out.

[Try it live →](https://windcatcher-platform.vercel.app/wiki#w-turbine-catalog)
