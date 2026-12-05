# Engine: Luminex

Author: Cheng Chang

Home: https://github.com/changcheng967/Luminex

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3225<sub>(+422) | 3451<sub>(+307) | 3555<sub>(+272) |  |
| 6.6.0 | 2026-11-14 | 2803<sub>(+301) | 3144<sub>(+228) | 3283<sub>(+240) |  |
| 6.5.1 | 2026-11-07 | 2502<sub>(+449) | 2916<sub>(+499) | 3043<sub>(+555) |  |
| 6.5.0 | 2026-11-06 | 2053<sub>(+189) | 2417<sub>(+264) | 2488<sub>(+246) |  |
| 6.3.0 | 2026-10-27 | 1864<sub>(+117) | 2153<sub>(+33) | 2242<sub>(-64) |  |
| 6.1.0 | 2026-09-24 | 1747 | 2120 | 2306 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3297<sub>(+421) | 3480<sub>(+309) | 3587<sub>(+312) |  |
| 6.6.0 | 2026-11-14 | 2876<sub>(+243) | 3171<sub>(+177) | 3275<sub>(+219) |  |
| 6.5.1 | 2026-11-07 | 2633<sub>(+617) | 2994<sub>(+631) | 3056<sub>(+527) |  |
| 6.5.0 | 2026-11-06 | 2016<sub>(+99) | 2363<sub>(+131) | 2529<sub>(+204) |  |
| 6.3.0 | 2026-10-27 | 1917<sub>(+84) | 2232<sub>(+34) | 2325<sub>(+2) |  |
| 6.1.0 | 2026-09-24 | 1833 | 2198 | 2323 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.1.0 | 2026-09-24 | 1833 | 2198 | 2323 |  |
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

Generated: 2026-12-05 08:18:34

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.0", "6.3.0", "6.5.0", "6.5.1", "6.6.0", "6.7.0"]
  y-axis "Elo Rating" 1700 --> 3600
  line "E1: STC (8.0+0.08s)" [1747, 1864, 2053, 2502, 2803, 3225]
  line "E1: LTC (60.0+0.60s)" [2120, 2153, 2417, 2916, 3144, 3451]
  line "E1: VLTC (2m24s+1.12s)" [2306, 2242, 2488, 3043, 3283, 3555]
  line "P1: STC (8.0+0.08s)" [1833, 1917, 2016, 2633, 2876, 3297]
  line "P1: LTC (60.0+0.60s)" [2198, 2232, 2363, 2994, 3171, 3480]
  line "P1: VLTC (2m24s+1.12s)" [2323, 2325, 2529, 3056, 3275, 3587]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3587 | 95 | 28 | 61% | 3491 | 71% |
|  |  | E1 | 3555 | 43 | 140 | 58% | 3488 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3480 | 43 | 132 | 49% | 3483 | 75% |
|  |  | E1 | 3451 | 35 | 204 | 54% | 3420 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3297 | 33 | 240 | 52% | 3272 | 66% |
|  |  | E1 | 3225 | 29 | 324 | 53% | 3190 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3275 | 42 | 144 | 52% | 3260 | 67% |
|  |  | E1 | 3283 | 33 | 248 | 51% | 3271 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3171 | 39 | 186 | 52% | 3155 | 52% |
|  |  | E1 | 3144 | 27 | 388 | 48% | 3160 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2876 | 34 | 262 | 52% | 2858 | 45% |
|  |  | E1 | 2803 | 33 | 276 | 51% | 2796 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3056 | 32 | 310 | 58% | 2977 | 44% |
|  |  | E1 | 3043 | 30 | 352 | 57% | 2973 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2916 | 26 | 454 | 48% | 2928 | 40% |
|  |  | P1 | 2994 | 45 | 168 | 55% | 2932 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2502 | 32 | 326 | 54% | 2445 | 33% |
|  |  | P1 | 2633 | 41 | 208 | 55% | 2577 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2529 | 50 | 144 | 52% | 2496 | 23% |
|  |  | E1 | 2488 | 41 | 208 | 53% | 2449 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2363 | 51 | 144 | 49% | 2388 | 19% |
|  |  | E1 | 2417 | 39 | 228 | 53% | 2379 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2016 | 46 | 164 | 48% | 2037 | 22% |
|  |  | E1 | 2053 | 41 | 200 | 52% | 2034 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2325 | 50 | 140 | 53% | 2303 | 24% |
|  |  | E1 | 2242 | 39 | 240 | 50% | 2236 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2153 | 42 | 204 | 51% | 2147 | 15% |
|  |  | P1 | 2232 | 45 | 176 | 53% | 2205 | 18% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1864 | 42 | 212 | 51% | 1856 | 16% |
|  |  | P1 | 1917 | 42 | 204 | 47% | 1949 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2323 | 63 | 80 | 50% | 2322 | 30% |
|  |  | E1 | 2306 | 44 | 182 | 49% | 2318 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2198 | 48 | 164 | 55% | 2136 | 18% |
|  |  | E1 | 2120 | 44 | 200 | 52% | 2088 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1833 | 44 | 212 | 59% | 1704 | 18% |
|  |  | E1 | 1747 | 40 | 250 | 55% | 1654 | 17% |