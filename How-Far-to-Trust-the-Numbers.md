*What was checked, what was not, and what is left out.*

WindCatcher is for comparing sites and designs early on. It is not a replacement for a year of wind measurements, a licensed energy study or quotes from makers.

## What we checked

| Part | Compared with | Result |
| --- | --- | --- |
| Yearly energy | Power in 26,000 real hours, 8 turbines at 3 sites | 0 to 4% lower than the hours |
| Custom turbines from headline numbers | Curves of 3 real turbines at 2 sites | 1 to 10% off, usually too high |
| Best angle, open land | Turning the farm and simulating it again | The same |
| Best angle, drawn site | All 36 angles in full, 33 layouts | 0.03 points of wake loss off on average, 0.4 at worst |
| Project IRR, owners' IRR and loan cover | The cash flow written a second time, 5 farms | The same |
| Excel file | Its formulas, recalculated in our tests | The same as the page |

## What we did not check

We have not compared a simulated farm with its measured production. The Atlas does set its wind map beside the output of real Thai farms, and at some of them it is far off. The wake models disagree by 2 to 4 points for the same farm, as the table in [Wake Deficit Models](https://github.com/panupong-sri/WindCatcher-Platform/wiki/Wake-Deficit-Models) shows.

## The largest unknowns

- The wind. It comes from a weather model with 9 km cells and three years of data. Hills, coasts and forests near the site are not seen. Power grows with about the cube of the wind speed below rated, so a small error in wind is a large one in energy.
- The whole farm gets the wind of one point, on flat ground.
- Build costs are world averages, not Thai quotes. At sea the effect of depth is rough.
- The price at sea. We found no Thai tariff for it.
- Roads, houses, noise, shipping, nature areas and grid capacity are not checked.
- Wear from wakes when turbines stand closer than about 5D.

The Atlas lists every data source and its licence under [Sources](https://windcatcher-platform.vercel.app/#sources).
