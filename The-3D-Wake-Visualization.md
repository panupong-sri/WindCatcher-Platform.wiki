*How the 3D wakes in the last step of Wind Farm Design actually work.*

The last step of Wind Farm Design renders the same wake deficit field as the 2D heatmap, but as a true 3D volume around the farm rather than a flat slice — the effective wind speed is sampled on a grid spanning the full site footprint and height range, then rendered with GPU raymarching so you can see the wake’s shape from any angle.

## What you’re looking at

| Element | Meaning |
| --- | --- |
| Volumetric haze | Effective wind speed at every point in the 3D grid — darker/denser where the wake deficit is largest |
| Section planes | A 2D cross-section through the volume at a chosen height or downwind distance, for a cleaner read at one plane |
| Wind streaks | Tracer particles advected through the flow field, showing the wake's downwind path and recovery |
| Turbine spin speed | Each turbine's rotor spins at a rate sampled from its own local wake-affected wind speed, not the free-stream speed |

[![Fig. — Slicing the wake volume (Bastankhah, V80)](images/Wake3DFigure.png)](https://windcatcher-platform.vercel.app/wiki#w-3d-view)

Left: a vertical slice along the wake centreline (side view, wind from the left, with the sheared inflow profile). Right: the crosswind section plane at the chosen distance — the 'section planes' of the 3D wake view are exactly these slices. Colour is wake deficit with that view's WAKE\_RAMP (dark = strongest deficit). The raymarcher builds the volumetric haze by stepping each screen ray through a 3D grid of these values and accumulating opacity where the deficit is large.

[Try it live →](https://windcatcher-platform.vercel.app/wiki#w-3d-view)

> [!NOTE]
> This is the same PyWake simulation as the results and the 2D wake map — the 3D view doesn’t change the physics, only how the deficit field is displayed.
