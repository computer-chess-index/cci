# Engine: Luminex

Author: Cheng Chang

Home: https://github.com/changcheng967/Luminex

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3222<sub>(+421) | 3451<sub>(+308) | 3553<sub>(+271) |  |
| 6.6.0 | 2026-11-14 | 2801<sub>(+301) | 3143<sub>(+228) | 3282<sub>(+239) |  |
| 6.5.1 | 2026-11-07 | 2500<sub>(+448) | 2915<sub>(+500) | 3043<sub>(+555) |  |
| 6.5.0 | 2026-11-06 | 2052<sub>(+189) | 2415<sub>(+262) | 2488<sub>(+247) |  |
| 6.3.0 | 2026-10-27 | 1863<sub>(+117) | 2153<sub>(+35) | 2241<sub>(-63) |  |
| 6.1.0 | 2026-09-24 | 1746 | 2118 | 2304 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3290<sub>(+420) | 3478<sub>(+310) | 3580<sub>(+309) |  |
| 6.6.0 | 2026-11-14 | 2870<sub>(+243) | 3168<sub>(+178) | 3271<sub>(+219) |  |
| 6.5.1 | 2026-11-07 | 2627<sub>(+618) | 2990<sub>(+634) | 3052<sub>(+529) |  |
| 6.5.0 | 2026-11-06 | 2009<sub>(+99) | 2356<sub>(+131) | 2523<sub>(+204) |  |
| 6.3.0 | 2026-10-27 | 1910<sub>(+83) | 2225<sub>(+34) | 2319<sub>(+1) |  |
| 6.1.0 | 2026-09-24 | 1827 | 2191 | 2318 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.1.0 | 2026-09-24 | 1827 | 2191 | 2318 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Luminex+<version>&body=###%20Engine%20name%0ALuminex%0A%0A###%20Version%0A6.7.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:17:28

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.0", "6.3.0", "6.5.0", "6.5.1", "6.6.0", "6.7.0"]
  y-axis "Elo Rating" 1700 --> 3600
  line "E1: STC (8.0+0.08s)" [1746, 1863, 2052, 2500, 2801, 3222]
  line "E1: LTC (60.0+0.60s)" [2118, 2153, 2415, 2915, 3143, 3451]
  line "E1: VLTC (2m24s+1.12s)" [2304, 2241, 2488, 3043, 3282, 3553]
  line "P1: STC (8.0+0.08s)" [1827, 1910, 2009, 2627, 2870, 3290]
  line "P1: LTC (60.0+0.60s)" [2191, 2225, 2356, 2990, 3168, 3478]
  line "P1: VLTC (2m24s+1.12s)" [2318, 2319, 2523, 3052, 3271, 3580]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3580 | 95 | 28 | 61% | 3486 | 71% |
|  |  | E1 | 3553 | 43 | 140 | 58% | 3487 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3478 | 42 | 136 | 49% | 3476 | 75% |
|  |  | E1 | 3451 | 34 | 208 | 54% | 3418 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3290 | 33 | 244 | 52% | 3267 | 66% |
|  |  | E1 | 3222 | 29 | 332 | 52% | 3190 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3271 | 42 | 144 | 52% | 3255 | 67% |
|  |  | E1 | 3282 | 33 | 248 | 51% | 3270 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3168 | 38 | 190 | 52% | 3150 | 53% |
|  |  | E1 | 3143 | 27 | 392 | 48% | 3159 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2870 | 34 | 262 | 52% | 2853 | 45% |
|  |  | E1 | 2801 | 33 | 276 | 51% | 2796 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3052 | 32 | 310 | 58% | 2973 | 44% |
|  |  | E1 | 3043 | 30 | 352 | 57% | 2973 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2990 | 45 | 168 | 55% | 2928 | 34% |
|  |  | E1 | 2915 | 26 | 454 | 48% | 2927 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2627 | 41 | 208 | 55% | 2572 | 33% |
|  |  | E1 | 2500 | 32 | 326 | 54% | 2444 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2523 | 50 | 144 | 52% | 2491 | 23% |
|  |  | E1 | 2488 | 41 | 208 | 53% | 2448 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2415 | 39 | 228 | 53% | 2377 | 27% |
|  |  | P1 | 2356 | 51 | 144 | 49% | 2381 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2052 | 41 | 200 | 52% | 2033 | 26% |
|  |  | P1 | 2009 | 46 | 164 | 48% | 2032 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2319 | 50 | 140 | 53% | 2298 | 24% |
|  |  | E1 | 2241 | 39 | 240 | 50% | 2234 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2225 | 45 | 176 | 53% | 2199 | 18% |
|  |  | E1 | 2153 | 42 | 204 | 51% | 2145 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1910 | 42 | 204 | 47% | 1943 | 21% |
|  |  | E1 | 1863 | 42 | 212 | 51% | 1855 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2318 | 63 | 80 | 50% | 2317 | 30% |
|  |  | E1 | 2304 | 44 | 182 | 49% | 2317 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2191 | 48 | 164 | 55% | 2129 | 18% |
|  |  | E1 | 2118 | 44 | 200 | 52% | 2087 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1827 | 44 | 212 | 59% | 1697 | 18% |
|  |  | E1 | 1746 | 40 | 250 | 55% | 1652 | 17% |