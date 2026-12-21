# ECO346 – Assignment 3 (Fall 2026): Mapping Solar Power

**Student registration:** FA24-BED-047 (N = 47)
**Course:** Data Visualization Techniques for Economists, COMSATS University Islamabad, Lahore Campus
**Language:** Python (GeoPandas, pandas, matplotlib), run in Google Colab

## Repository structure

```
code/      ECO346_A3_047.ipynb
figures/   Q1_Equal_Earth.svg, Q2_Projection_Comparison.svg, Q3_Solar_Change.svg
README.md  written answers (this file)
```

All data are read directly from the course repository
(`https://raw.githubusercontent.com/rafi-amiruddin/DVTE/main/data/`). No local copies are used.

---

## Question 1: Joining data to a world map

**1.1 Countries remaining.** After keeping 2023, non-missing `solar_share_elec`, and removing aggregates (empty or `OWID_` codes): **210 countries**.

**1.2 Join results (of 177 map units).**

| Key | Map units with a value |
|---|---|
| ISO_A3 | 167 |
| ISO_A3_EH | **169** (best key) |
| ADM0_A3 | 167 |

**1.3 Anti-joins (using ISO_A3_EH).**

- Map units with no value (excluding Antarctica): **7**: Western Sahara, French Southern and Antarctic Lands, Lesotho, Ukraine, Northern Cyprus, Somaliland, Kosovo.
- Data rows with no map unit: **41**.

*Explanation (≤80 words):* ISO_A3 misses France and Norway because Natural Earth stores `-99` in that column for them, while ISO_A3_EH holds their proper codes. The 41 unmatched data rows are mostly small islands and city-states (Singapore, Malta, Maldives, Bermuda, Pacific and Caribbean islands). They are too small to appear as polygons in the 1:110m map. The 7 empty map units are disputed territories, or places absent from the 2023 data.

**1.4 Focus country.** N = 47 gives k = ((47 − 1) mod 217) + 1 = 47, which is **Curaçao (CUW)**. Its 2023 value: **no value**. Map unit after the join: **none**. Curaçao is a tiny Caribbean island, too small for the 110m map, and it has no 2023 solar row in the data.

**1.5 Map.** `figures/Q1_Equal_Earth.svg`: 2023 solar share of electricity (%), Equal Earth projection (EPSG:8857), Antarctica excluded, sequential palette (YlOrRd). Grey = no data. Source: Our World in Data.

---

## Question 2: Projections change what a map says

**2.1 Continental share of total area (Antarctica excluded).**

| Continent | Web Mercator (%) | Equal Earth (%) |
|---|---|---|
| Africa | 10.2 | 22.2 |
| Asia | 14.4 | 23.1 |
| Europe | 31.1 | 17.1 |
| North America | 34.6 | 18.1 |
| Oceania | 3.3 | 6.3 |
| Seven seas (open ocean) | 0.0 | 0.0 |
| South America | 6.4 | 13.2 |

**2.2 Maps side by side.** `figures/Q2_Projection_Comparison.svg` (Web Mercator left, Equal Earth right).

**2.3 Which projection? (≤100 words).** A choropleth should use an equal-area projection such as Equal Earth, because readers judge importance by the size of the coloured area. In Web Mercator, Europe takes 31.1% of the total area and Africa only 10.2%. In Equal Earth, Europe has 17.1% and Africa 22.2%, which is much closer to reality. Mercator stretches areas toward the poles, so northern countries look more important and tropical countries look smaller. Equal Earth keeps areas comparable, so the colour patterns can be read fairly.

---

## Question 3: Mapping change, 2013 to 2023

**3.1 Results.**

- Countries with a value in both 2013 and 2023: **210**
- Countries showing a fall: **1**
- Largest increase: **Cook Islands**, from 0.0% to 50.0%, a change of **+50.0 percentage points**
- Focus country (Curaçao): **no change can be computed**

**3.2 Palette choice.** Sequential (the data are almost all increases, see 3.3). Map: `figures/Q3_Solar_Change.svg`, Equal Earth projection.

**3.3 Defence (≤80 words).** Only 1 of 210 countries shows a fall, so almost all changes are positive. A diverging palette centred on zero would waste half its colour range on declines that barely exist and would squeeze the real differences into one side of the scale. A sequential palette uses its full range for growth, from near zero up to the largest gains, so the gap between big and small increases is easy to see.

---

## Bonus (optional)

Not attempted.

---

## Data source

Our World in Data (solar share of electricity), Natural Earth 1:110m boundaries, course repository DVTE.
