# Engine: Luminex

Author: Cheng Chang

Home: https://github.com/changcheng967/Luminex

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3271<sub>(+424) | 3497<sub>(+304) | 3602<sub>(+273) |  |
| 6.6.0 | 2026-11-14 | 2847<sub>(+298) | 3193<sub>(+231) | 3329<sub>(+239) |  |
| 6.5.1 | 2026-11-07 | 2549<sub>(+450) | 2962<sub>(+500) | 3090<sub>(+556) |  |
| 6.5.0 | 2026-11-06 | 2099<sub>(+187) | 2462<sub>(+261) | 2534<sub>(+244) |  |
| 6.3.0 | 2026-10-27 | 1912<sub>(+118) | 2201<sub>(+34) | 2290<sub>(-62) |  |
| 6.1.0 | 2026-09-24 | 1794 | 2167 | 2352 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3294<sub>(+421) | 3476<sub>(+308) | 3583<sub>(+311) |  |
| 6.6.0 | 2026-11-14 | 2873<sub>(+243) | 3168<sub>(+176) | 3272<sub>(+218) |  |
| 6.5.1 | 2026-11-07 | 2630<sub>(+618) | 2992<sub>(+632) | 3054<sub>(+528) |  |
| 6.5.0 | 2026-11-06 | 2012<sub>(+98) | 2360<sub>(+131) | 2526<sub>(+204) |  |
| 6.3.0 | 2026-10-27 | 1914<sub>(+83) | 2229<sub>(+35) | 2322<sub>(+1) |  |
| 6.1.0 | 2026-09-24 | 1831 | 2194 | 2321 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.1.0 | 2026-09-24 | 1831 | 2194 | 2321 |  |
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

Generated: 2026-12-04 05:40:26

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.0", "6.3.0", "6.5.0", "6.5.1", "6.6.0", "6.7.0"]
  y-axis "Elo Rating" 1700 --> 3700
  line "E1: STC (8.0+0.08s)" [1794, 1912, 2099, 2549, 2847, 3271]
  line "E1: LTC (60.0+0.60s)" [2167, 2201, 2462, 2962, 3193, 3497]
  line "E1: VLTC (2m24s+1.12s)" [2352, 2290, 2534, 3090, 3329, 3602]
  line "P1: STC (8.0+0.08s)" [1831, 1914, 2012, 2630, 2873, 3294]
  line "P1: LTC (60.0+0.60s)" [2194, 2229, 2360, 2992, 3168, 3476]
  line "P1: VLTC (2m24s+1.12s)" [2321, 2322, 2526, 3054, 3272, 3583]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3583 | 95 | 28 | 61% | 3488 | 71% |
|  |  | E1 | 3602 | 43 | 140 | 58% | 3536 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3476 | 43 | 132 | 49% | 3479 | 75% |
|  |  | E1 | 3497 | 36 | 192 | 54% | 3465 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3294 | 33 | 236 | 52% | 3268 | 67% |
|  |  | E1 | 3271 | 29 | 324 | 53% | 3237 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3329 | 33 | 248 | 51% | 3318 | 63% |
|  |  | P1 | 3272 | 42 | 144 | 52% | 3258 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3193 | 27 | 376 | 48% | 3208 | 55% |
|  |  | P1 | 3168 | 39 | 182 | 52% | 3151 | 52% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2847 | 33 | 276 | 51% | 2842 | 38% |
|  |  | P1 | 2873 | 34 | 262 | 52% | 2855 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3054 | 32 | 310 | 58% | 2975 | 44% |
|  |  | E1 | 3090 | 30 | 352 | 57% | 3020 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2992 | 45 | 168 | 55% | 2930 | 34% |
|  |  | E1 | 2962 | 26 | 454 | 48% | 2973 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2630 | 41 | 208 | 55% | 2574 | 33% |
|  |  | E1 | 2549 | 32 | 326 | 54% | 2491 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2534 | 41 | 208 | 53% | 2495 | 25% |
|  |  | P1 | 2526 | 50 | 144 | 52% | 2493 | 23% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2360 | 51 | 144 | 49% | 2385 | 19% |
|  |  | E1 | 2462 | 39 | 228 | 53% | 2423 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2012 | 46 | 164 | 48% | 2034 | 22% |
|  |  | E1 | 2099 | 41 | 200 | 52% | 2082 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2322 | 50 | 140 | 53% | 2300 | 24% |
|  |  | E1 | 2290 | 39 | 240 | 50% | 2283 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2229 | 45 | 176 | 53% | 2202 | 18% |
|  |  | E1 | 2201 | 42 | 204 | 51% | 2194 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1914 | 42 | 204 | 47% | 1947 | 21% |
|  |  | E1 | 1912 | 42 | 212 | 51% | 1904 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2352 | 44 | 182 | 49% | 2364 | 22% |
|  |  | P1 | 2321 | 63 | 80 | 50% | 2319 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2167 | 44 | 200 | 52% | 2134 | 16% |
|  |  | P1 | 2194 | 48 | 164 | 55% | 2133 | 18% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1794 | 40 | 250 | 55% | 1698 | 17% |
|  |  | P1 | 1831 | 44 | 212 | 59% | 1701 | 18% |