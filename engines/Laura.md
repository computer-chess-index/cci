# Engine: Laura

Author: Hans Tibberio

Home: https://github.com/HansTibberio/Laura

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2323<sub>(+176) | 2712<sub>(+243) | 2812<sub>(+150) |  |
| 7.0.0 | 2026-11-14 | 2147<sub>(-35) | 2469<sub>(+138) | 2662<sub>(+156) |  |
| 6.0.0 | 2026-11-12 | 2182<sub>(+176) | 2331<sub>(+60) | 2506<sub>(+165) |  |
| 5.0.0 | 2026-11-10 | 2006<sub>(+370) | 2271<sub>(+416) | 2341<sub>(+440) |  |
| 4.0.0 | 2026-05-09 | 1636 | 1855 | 1901 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2321<sub>(+158) | 2552<sub>(+30) | 2777<sub>(+155) |  |
| 7.0.0 | 2026-11-14 | 2163<sub>(+134) | 2522<sub>(+172) | 2622<sub>(+142) |  |
| 6.0.0 | 2026-11-12 | 2029<sub>(+34) | 2350<sub>(+149) | 2480<sub>(+251) |  |
| 5.0.0 | 2026-11-10 | 1995<sub>(+348) | 2201<sub>(+485) | 2229<sub>(+348) |  |
| 4.0.0 | 2026-05-09 | 1647 | 1716 | 1881 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0.0 | 2026-05-09 | 1731<sub>(+154) | 1890<sub>(+186) | 1990<sub>(+173) |  |
| 3.0.0 | 2026-04-29 | 1577<sub>(+213) | 1704<sub>(+33) | 1817<sub>(+121) |  |
| 2.0.0 | 2026-04-23 | 1364<sub>(+61) | 1671<sub>(+187) | 1696<sub>(+283) |  |
| 1.1.0 | 2026-01-26 | 1303 | 1484 | 1413 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Laura+<version>&body=###%20Engine%20name%0ALaura%0A%0A###%20Version%0A4.0.0" target="_blank">Submit new version</a>

 Test Conditions:

GUI/CLI: <a href=https://github.com/cutechess/cutechess target="_blank">Cute-Chess</a><br>
Elo Calculation: <a href=https://www.remi-coulom.fr/Bayesian-Elo/ target="_blank">Bayesian-Elo</a><br>
CPU for P1: Intel(R) Core(TM) Ultra 7 265T (1.50 GHz) - P-Core<br>
CPU for E1: Intel(R) Core(TM) Ultra 7 265T (1.50 GHz) - E-Core<br>
CPU for T1: Intel(R) Core(TM) i5-7500T 2.70GHz<br>
Opening book: 8_moves_v3<br>
\* STC: 8.0+0.08s, LTC: 60.0+0.60s, VLTC: 2m24s+1.12s

 Lists:
Ratings: <a href=https://github.com/computer-chess-index/cci/blob/main/lists/CCIRatings.csv target="_blank">Complete list</a>

Generated: 2026-11-29 05:39:46

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.0.0", "5.0.0", "6.0.0", "7.0.0", "8.0.0"]
  y-axis "Elo Rating" 1600 --> 2900
  line "E1: STC (8.0+0.08s)" [1636, 2006, 2182, 2147, 2323]
  line "E1: LTC (60.0+0.60s)" [1855, 2271, 2331, 2469, 2712]
  line "E1: VLTC (2m24s+1.12s)" [1901, 2341, 2506, 2662, 2812]
  line "P1: STC (8.0+0.08s)" [1647, 1995, 2029, 2163, 2321]
  line "P1: LTC (60.0+0.60s)" [1716, 2201, 2350, 2522, 2552]
  line "P1: VLTC (2m24s+1.12s)" [1881, 2229, 2480, 2622, 2777]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.0", "2.0.0", "3.0.0", "4.0.0"]
  y-axis "Elo Rating" 1300 --> 2000
  line "T1: STC (8.0+0.08s)" [1303, 1364, 1577, 1731]
  line "T1: LTC (60.0+0.60s)" [1484, 1671, 1704, 1890]
  line "T1: VLTC (2m24s+1.12s)" [1413, 1696, 1817, 1990]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 8.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2777 | 80 | 52 | 53% | 2751 | 25% |
|  |  | E1 | 2812 | 54 | 116 | 55% | 2768 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2552 | 107 | 28 | 41% | 2635 | 32% |
|  |  | E1 | 2712 | 54 | 126 | 46% | 2743 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2321 | 69 | 74 | 47% | 2354 | 18% |
|  |  | E1 | 2323 | 70 | 68 | 53% | 2298 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2622 | 52 | 130 | 45% | 2672 | 22% |
|  |  | E1 | 2662 | 45 | 176 | 55% | 2612 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2522 | 55 | 110 | 49% | 2526 | 25% |
|  |  | E1 | 2469 | 47 | 158 | 53% | 2441 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2163 | 69 | 72 | 51% | 2157 | 24% |
|  |  | E1 | 2147 | 53 | 128 | 50% | 2137 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2480 | 64 | 86 | 53% | 2449 | 21% |
|  |  | E1 | 2506 | 62 | 92 | 51% | 2492 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2350 | 60 | 92 | 47% | 2379 | 27% |
|  |  | E1 | 2331 | 60 | 96 | 46% | 2371 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2029 | 94 | 40 | 50% | 2030 | 15% |
|  |  | E1 | 2182 | 65 | 82 | 54% | 2130 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2229 | 69 | 72 | 49% | 2233 | 24% |
|  |  | E1 | 2341 | 54 | 120 | 48% | 2358 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2201 | 77 | 68 | 61% | 2080 | 10% |
|  |  | E1 | 2271 | 55 | 122 | 54% | 2201 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1995 | 85 | 50 | 55% | 1941 | 18% |
|  |  | E1 | 2006 | 60 | 106 | 53% | 1948 | 17% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1881 | 59 | 116 | 41% | 2025 | 16% |
|  |  | E1 | 1901 | 46 | 192 | 42% | 2045 | 16% |
|  |  | T1 | 1990 | 39 | 238 | 50% | 1995 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1855 | 49 | 168 | 49% | 1905 | 15% |
|  |  | T1 | 1890 | 38 | 268 | 48% | 1910 | 13% |
|  |  | P1 | 1716 | 68 | 100 | 38% | 1921 | 12% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1636 | 50 | 170 | 48% | 1740 | 15% |
|  |  | T1 | 1731 | 37 | 280 | 51% | 1725 | 14% |
|  |  | P1 | 1647 | 72 | 92 | 39% | 1863 | 9% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1817 | 51 | 152 | 50% | 1797 | 13% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1704 | 53 | 136 | 50% | 1712 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1577 | 54 | 126 | 49% | 1585 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1696 | 56 | 98 | 53% | 1675 | 45% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1671 | 55 | 104 | 48% | 1698 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1364 | 56 | 108 | 55% | 1293 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1413 | 52 | 132 | 43% | 1589 | 37% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1484 | 51 | 134 | 43% | 1611 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1303 | 62 | 134 | 47% | 1347 | 25% |