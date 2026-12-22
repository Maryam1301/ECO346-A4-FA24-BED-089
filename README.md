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

**Answer (max 80 words):**
_WRITE HERE_

## Q5. Critique and redesign
**Three weaknesses:**
1. _WRITE HERE_
2. _WRITE HERE_
3. _WRITE HERE_

![Redesign](figures/q5_redesign.svg)

**Explanation (max 150 words):**
_WRITE HERE_
