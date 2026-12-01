# Engine: Luminex

Author: Cheng Chang

Home: https://github.com/changcheng967/Luminex

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3287<sub>(+432) | 3498<sub>(+301) | 3609<sub>(+280) |  |
| 6.6.0 | 2026-11-14 | 2855<sub>(+303) | 3197<sub>(+232) | 3329<sub>(+235) |  |
| 6.5.1 | 2026-11-07 | 2552<sub>(+450) | 2965<sub>(+500) | 3094<sub>(+557) |  |
| 6.5.0 | 2026-11-06 | 2102<sub>(+190) | 2465<sub>(+263) | 2537<sub>(+246) |  |
| 6.3.0 | 2026-10-27 | 1912<sub>(+121) | 2202<sub>(+34) | 2291<sub>(-62) |  |
| 6.1.0 | 2026-09-24 | 1791 | 2168 | 2353 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3306<sub>(+433) | 3486<sub>(+319) | 3584<sub>(+310) |  |
| 6.6.0 | 2026-11-14 | 2873<sub>(+245) | 3167<sub>(+175) | 3274<sub>(+219) |  |
| 6.5.1 | 2026-11-07 | 2628<sub>(+616) | 2992<sub>(+631) | 3055<sub>(+529) |  |
| 6.5.0 | 2026-11-06 | 2012<sub>(+99) | 2361<sub>(+132) | 2526<sub>(+204) |  |
| 6.3.0 | 2026-10-27 | 1913<sub>(+84) | 2229<sub>(+35) | 2322<sub>(+1) |  |
| 6.1.0 | 2026-09-24 | 1829 | 2194 | 2321 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.1.0 | 2026-09-24 | 1829 | 2194 | 2321 |  |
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

Generated: 2026-12-01 05:40:21

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.0", "6.3.0", "6.5.0", "6.5.1", "6.6.0", "6.7.0"]
  y-axis "Elo Rating" 1700 --> 3700
  line "E1: STC (8.0+0.08s)" [1791, 1912, 2102, 2552, 2855, 3287]
  line "E1: LTC (60.0+0.60s)" [2168, 2202, 2465, 2965, 3197, 3498]
  line "E1: VLTC (2m24s+1.12s)" [2353, 2291, 2537, 3094, 3329, 3609]
  line "P1: STC (8.0+0.08s)" [1829, 1913, 2012, 2628, 2873, 3306]
  line "P1: LTC (60.0+0.60s)" [2194, 2229, 2361, 2992, 3167, 3486]
  line "P1: VLTC (2m24s+1.12s)" [2321, 2322, 2526, 3055, 3274, 3584]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3584 | 95 | 28 | 61% | 3490 | 71% |
|  |  | E1 | 3609 | 44 | 132 | 58% | 3537 | 71% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3486 | 49 | 104 | 50% | 3480 | 72% |
|  |  | E1 | 3498 | 41 | 148 | 55% | 3457 | 76% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3306 | 41 | 156 | 55% | 3254 | 66% |
|  |  | E1 | 3287 | 37 | 216 | 55% | 3228 | 55% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3329 | 34 | 232 | 51% | 3321 | 63% |
|  |  | P1 | 3274 | 42 | 144 | 52% | 3258 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3167 | 40 | 174 | 52% | 3150 | 52% |
|  |  | E1 | 3197 | 27 | 376 | 48% | 3212 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2873 | 34 | 262 | 52% | 2855 | 45% |
|  |  | E1 | 2855 | 34 | 268 | 51% | 2844 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3055 | 32 | 310 | 58% | 2975 | 44% |
|  |  | E1 | 3094 | 30 | 352 | 57% | 3024 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2992 | 45 | 168 | 55% | 2928 | 34% |
|  |  | E1 | 2965 | 26 | 454 | 48% | 2977 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2628 | 41 | 208 | 55% | 2573 | 33% |
|  |  | E1 | 2552 | 32 | 326 | 54% | 2495 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2526 | 50 | 144 | 52% | 2493 | 23% |
|  |  | E1 | 2537 | 41 | 208 | 53% | 2498 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2361 | 51 | 144 | 49% | 2385 | 19% |
|  |  | E1 | 2465 | 39 | 228 | 53% | 2426 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2012 | 46 | 164 | 48% | 2034 | 22% |
|  |  | E1 | 2102 | 41 | 200 | 52% | 2083 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2322 | 50 | 140 | 53% | 2300 | 24% |
|  |  | E1 | 2291 | 39 | 240 | 50% | 2284 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2229 | 45 | 176 | 53% | 2202 | 18% |
|  |  | E1 | 2202 | 42 | 204 | 51% | 2195 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1913 | 42 | 204 | 47% | 1945 | 21% |
|  |  | E1 | 1912 | 42 | 212 | 51% | 1902 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2353 | 44 | 182 | 49% | 2365 | 22% |
|  |  | P1 | 2321 | 63 | 80 | 50% | 2319 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2194 | 48 | 164 | 55% | 2133 | 18% |
|  |  | E1 | 2168 | 44 | 200 | 52% | 2136 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1829 | 44 | 212 | 59% | 1701 | 18% |
|  |  | E1 | 1791 | 40 | 250 | 55% | 1697 | 17% |