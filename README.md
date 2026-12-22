# ECO346 Assignment 4: Food Insecurity across Pakistan's Districts

**Registration:** FA24-BED-089 | **Focus district:** Shahdadkot (k = 89)
**Data:** PSLM 2019-20 | **Food insecure:** fies_raw >= 4, weighted by hhweight

## Files
- `code/ECO346_A4_FA24-BED-089.ipynb`
- `figures/` (SVG)

## Q1. District shares
- Map units with a value: 126
- Districts with fewer than 50 households: 7

## Q2. Two classifications
![Two classifications](figures/q2_two_classifications.svg)

| Scheme | Minimum | Upper breaks (%) | Districts per class |
|---|---|---|---|
| Quantile | 0.7 | 6.4, 9.7, 14.3, 21.1, 58.8 | 26, 25, 25, 25, 25 |
| Fisher-Jenks | 0.7 | 7.5, 14.8, 23.0, 32.0, 58.8 | 34, 44, 31, 12, 5 |

Quantiles force equal district counts per bin (25–26 each), compressing skewed high values into one wide top band (21.1–58.8%) while splitting similar moderate districts across colors. Fisher-Jenks minimizes within-class variance, clustering most districts into lower-to-mid bands (34, 44, 31) and isolating the 5 extreme hotspots (32.0–58.8%). I would publish Fisher-Jenks because it preserves true severity clusters for policy decisions rather than artificially equalizing visual areas.

## Q3. Province against district
![Province and district](figures/q3_province_vs_district.svg)

| Province | Food-insecure share (%) |
|---|---|
| Khyber Pakhtunkhwa | 9.0 |
| Punjab (incl. Islamabad) | 12.7 |
| Sindh | 13.8 |
| Balochistan | 20.9 |

Provincial averages smooth out sharp within-province inequality, masking severe local deprivation behind moderate regional figures. For instance, a province can appear relatively comfortable overall while containing pockets of acute food insecurity—or vice versa—which distorts targeted aid. Looking at your district choropleth (for example, high-burden districts in Balochistan or Sindh alongside lower-burden districts in the same province), district-level mapping is essential to spot hotspots that provincial aggregation erases.

## Q4. Focus district: Shahdadkot
- Share: 27.6%
- Households in file: 127 (123 with a FIES answer)
- Class: Quantile 5, Fisher-Jenks 4

hahdadkot’s 27.6% estimate is moderately reliable—well above the 50-household thin-sample threshold (127 households; 123 with FIES answers), though still subject to sampling error, item non-response (4 missing), and survey weighting. Tell readers the exact sample size and 4 missing FIES responses, explain that its rank shifts across schemes (Quantile 5 vs. Fisher-Jenks 4), and advise checking margins of error before targeting aid.

## Q5. Critique and redesign
**Three weaknesses:**
1. _It forces equal district counts per bin, compressing extreme high values into one wide top band (21.1%–58.8%) and hiding the difference between moderate and severe hotspots.

2. _It hides statistical uncertainty completely, making estimates from thin-sample districts (under 50 households) look just as precise as well-sampled ones.

3. _Area distortion draws visual attention to geographically large, sparsely populated districts rather than actual food-insecurity ranking or household burden.

   
![Redesign](figures/q5_redesign.svg)

My redesigned ranked dot-plot with 95% confidence intervals replaces colored map polygons with a direct comparison of every district's food-insecurity share from highest to lowest. It immediately reveals exact rankings, exposes extreme outliers without arbitrary quantile bin edges, and displays sampling uncertainty as horizontal error bars—highlighting thin-sample districts (under 50 households) in red and the focus district (Shahdadkot) in blue so readers can judge reliability before drawing conclusions. However, this redesign gives up geography: readers can no longer see spatial clustering, neighboring district effects, or regional patterns across Pakistan's provinces at a glance. It also loses instant macro-level readability because packing 126 labeled districts onto one vertical axis makes individual labels small and hard to scan without zooming
