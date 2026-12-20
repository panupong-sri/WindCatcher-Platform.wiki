*What “the best design” means here, how it is searched, and what it leaves out.*

Give Wind Farm Design a size in MW and it compares turbines and layouts for your site. Choose a single point if land is no limit, or draw the site as a polygon if it is.

## The rule

1. For each turbine, take the layout that needs the least land while its wake loss stays under your limit (8% unless you change it).
2. Across turbines, take the lowest cost per kWh after wakes. If others come within 2% of it, take the one that needs the least land.
3. Leave out turbines that are not built for the site’s wind, miss your MW by more than 10%, or need more than 60 machines.

## The search

| Choice | What is tried |
| --- | --- |
| Layout type | Square, staggered, two stretched grids with rows 1.5 and 2 times further apart, and a single row |
| Spacing | 3D to 10D in steps of 0.5D. It is the side of the square of land each turbine gets |
| Angle, open land | Every degree |
| Angle, drawn site | Every 5°. A quick formula ranks them, and the wake model decides between the best five |
| Position, drawn site | The grid is shifted, and if too many turbines fit, those furthest from the middle are dropped |

On a drawn site not every angle gets a full calculation. We tried all 36 angles in full for 33 layouts: the angle the search picked lost 0.03 points more than the best one on average, and 0.4 at worst. The result is a very good layout, not a proven best one.

## What power costs here

```math
c = \frac{CAPEX \cdot \dfrac{r}{1-(1+r)^{-n}} + OPEX}{E}
```

*Cost per kWh: the build cost spread over n years at discount rate r, plus a year's upkeep, over a year's energy after wakes*

On land the build cost per kW changes with the turbine’s size, rotor and tower. At sea it changes with water depth, and every size costs the same per kW, because the size study covers land only. This cost is for comparing designs. It uses average amounts of cable and road, no price rises and no other losses, so [Financial](https://windcatcher-platform.vercel.app/financial), which prices the real layout, shows a higher one.

## Land used

Land is the outline around the outer turbines plus a setback, 1.1 times the tip height unless you change it. In a drawn site it is cut at the site’s edge. The results show the same number for the layout you simulate. Most of this land stays free for farming: foundations and roads take only a small part. A single row scores very well on this measure but can be kilometres long, so on open land the longest side may be at most 3 times the shortest.

## How many MW a site can hold

On a drawn site you can leave the farm size blank. There is no single most: turbines can stand 3D apart, but so close they lose a lot of energy to each other. The page therefore looks for the largest farm that stays under your wake loss limit, for each turbine. It then recommends the one that makes the most energy a year, or the cheaper power if two come within 2%. The turbine with the most MW is not always the same one.

If you do give a size, the page still says how much the site could hold. Read it as “about”: loss does not rise evenly with the number of turbines, so the answer can be one turbine off. Roads, houses, noise and the grid connection usually lower it further. The page stops at 60 turbines.

## Reading the distances

Distances run from turbine centre to turbine centre, in metres and then in rotor diameters, such as 525 m (3.0D). In the layout editor, turn on Distances to see them between neighbours and along the site outline, or click a turbine to measure from it to all others and to the site’s edge.

## Moving turbines one by one

After a regular grid is chosen, the page can move one turbine at a time and keep each move that makes more energy. Turbines stay 3D apart and inside the farm’s outline. The gain is real in the model, but it leans on one wind rose and one wake model, so check it with all four models on the same step.

| Wind class | Highest mean wind at hub height |
| --- | --- |
| I | 10 m/s |
| II | 8.5 m/s |
| III | 7.5 m/s |

> [!WARNING]
> Turbines closer than about 5D wear out faster in each other’s wakes. That is not calculated, so the turbine maker must approve a close spacing. The whole site gets the wind of one point. Hills, roads, houses, noise limits, grid connection and land prices are not included. The wind classes of the generic turbines are our assumption. Use the result to compare designs, not to buy turbines.

See also [Farm Layout & Turbine Spacing](https://github.com/panupong-sri/WindCatcher-Platform/wiki/Farm-Layout-and-Turbine-Spacing) and [Wind Farm Design](https://windcatcher-platform.vercel.app/farm).
