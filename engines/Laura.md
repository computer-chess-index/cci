# Engine: Laura

Author: Hans Tibberio

Home: https://github.com/HansTibberio/Laura

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2245<sub>(+144) | 2662<sub>(+239) | 2755<sub>(+140) |  |
| 7.0.0 | 2026-11-14 | 2101<sub>(-33) | 2423<sub>(+136) | 2615<sub>(+157) |  |
| 6.0.0 | 2026-11-12 | 2134<sub>(+175) | 2287<sub>(+64) | 2458<sub>(+163) |  |
| 5.0.0 | 2026-11-10 | 1959<sub>(+369) | 2223<sub>(+413) | 2295<sub>(+441) |  |
| 4.0.0 | 2026-05-09 | 1590 | 1810 | 1854 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2330<sub>(+177) | 2593<sub>(+64) | 2761<sub>(+130) |  |
| 7.0.0 | 2026-11-14 | 2153<sub>(+119) | 2529<sub>(+171) | 2631<sub>(+142) |  |
| 6.0.0 | 2026-11-12 | 2034<sub>(+31) | 2358<sub>(+155) | 2489<sub>(+255) |  |
| 5.0.0 | 2026-11-10 | 2003<sub>(+356) | 2203<sub>(+487) | 2234<sub>(+349) |  |
| 4.0.0 | 2026-05-09 | 1647 | 1716 | 1885 |  |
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

Generated: 2026-12-07 06:40:26

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.0.0", "5.0.0", "6.0.0", "7.0.0", "8.0.0"]
  y-axis "Elo Rating" 1500 --> 2800
  line "E1: STC (8.0+0.08s)" [1590, 1959, 2134, 2101, 2245]
  line "E1: LTC (60.0+0.60s)" [1810, 2223, 2287, 2423, 2662]
  line "E1: VLTC (2m24s+1.12s)" [1854, 2295, 2458, 2615, 2755]
  line "P1: STC (8.0+0.08s)" [1647, 2003, 2034, 2153, 2330]
  line "P1: LTC (60.0+0.60s)" [1716, 2203, 2358, 2529, 2593]
  line "P1: VLTC (2m24s+1.12s)" [1885, 2234, 2489, 2631, 2761]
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
| 8.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2761 | 64 | 82 | 50% | 2761 | 27% |
|  |  | E1 | 2755 | 48 | 144 | 53% | 2726 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2593 | 53 | 118 | 47% | 2624 | 29% |
|  |  | E1 | 2662 | 44 | 180 | 46% | 2697 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2330 | 58 | 102 | 49% | 2345 | 21% |
|  |  | E1 | 2245 | 51 | 132 | 50% | 2249 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2615 | 45 | 176 | 55% | 2564 | 20% |
|  |  | P1 | 2631 | 51 | 134 | 46% | 2676 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2423 | 46 | 166 | 52% | 2398 | 20% |
|  |  | P1 | 2529 | 56 | 110 | 49% | 2533 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2153 | 62 | 88 | 49% | 2157 | 24% |
|  |  | E1 | 2101 | 53 | 128 | 50% | 2091 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2489 | 64 | 86 | 53% | 2457 | 21% |
|  |  | E1 | 2458 | 62 | 92 | 51% | 2446 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2358 | 60 | 92 | 47% | 2387 | 27% |
|  |  | E1 | 2287 | 60 | 96 | 46% | 2327 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2034 | 94 | 40 | 50% | 2034 | 15% |
|  |  | E1 | 2134 | 65 | 82 | 54% | 2084 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2234 | 69 | 72 | 49% | 2238 | 24% |
|  |  | E1 | 2295 | 54 | 120 | 48% | 2311 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2223 | 55 | 122 | 54% | 2155 | 23% |
|  |  | P1 | 2203 | 77 | 68 | 61% | 2082 | 10% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1959 | 60 | 106 | 53% | 1901 | 17% |
|  |  | P1 | 2003 | 85 | 50 | 55% | 1948 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1990 | 39 | 238 | 50% | 1995 | 19% |
|  |  | P1 | 1885 | 59 | 116 | 41% | 2029 | 16% |
|  |  | E1 | 1854 | 46 | 192 | 42% | 1999 | 16% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1890 | 38 | 268 | 48% | 1910 | 13% |
|  |  | P1 | 1716 | 68 | 100 | 38% | 1922 | 12% |
|  |  | E1 | 1810 | 49 | 168 | 49% | 1860 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1731 | 37 | 280 | 51% | 1725 | 14% |
|  |  | P1 | 1647 | 72 | 92 | 39% | 1864 | 9% |
|  |  | E1 | 1590 | 50 | 170 | 48% | 1696 | 15% |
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