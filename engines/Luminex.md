# Engine: Luminex

Author: Cheng Chang

Home: https://github.com/changcheng967/Luminex

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3270<sub>(+421) | 3498<sub>(+305) | 3603<sub>(+278) |  |
| 6.6.0 | 2026-11-14 | 2849<sub>(+302) | 3193<sub>(+232) | 3325<sub>(+235) |  |
| 6.5.1 | 2026-11-07 | 2547<sub>(+448) | 2961<sub>(+499) | 3090<sub>(+556) |  |
| 6.5.0 | 2026-11-06 | 2099<sub>(+189) | 2462<sub>(+261) | 2534<sub>(+244) |  |
| 6.3.0 | 2026-10-27 | 1910<sub>(+119) | 2201<sub>(+34) | 2290<sub>(-62) |  |
| 6.1.0 | 2026-09-24 | 1791 | 2167 | 2352 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3297<sub>(+426) | 3476<sub>(+310) | 3583<sub>(+312) |  |
| 6.6.0 | 2026-11-14 | 2871<sub>(+243) | 3166<sub>(+176) | 3271<sub>(+219) |  |
| 6.5.1 | 2026-11-07 | 2628<sub>(+616) | 2990<sub>(+630) | 3052<sub>(+527) |  |
| 6.5.0 | 2026-11-06 | 2012<sub>(+98) | 2360<sub>(+132) | 2525<sub>(+203) |  |
| 6.3.0 | 2026-10-27 | 1914<sub>(+83) | 2228<sub>(+34) | 2322<sub>(+3) |  |
| 6.1.0 | 2026-09-24 | 1831 | 2194 | 2319 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.1.0 | 2026-09-24 | 1831 | 2194 | 2319 |  |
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

Generated: 2026-12-03 05:40:56

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.0", "6.3.0", "6.5.0", "6.5.1", "6.6.0", "6.7.0"]
  y-axis "Elo Rating" 1700 --> 3700
  line "E1: STC (8.0+0.08s)" [1791, 1910, 2099, 2547, 2849, 3270]
  line "E1: LTC (60.0+0.60s)" [2167, 2201, 2462, 2961, 3193, 3498]
  line "E1: VLTC (2m24s+1.12s)" [2352, 2290, 2534, 3090, 3325, 3603]
  line "P1: STC (8.0+0.08s)" [1831, 1914, 2012, 2628, 2871, 3297]
  line "P1: LTC (60.0+0.60s)" [2194, 2228, 2360, 2990, 3166, 3476]
  line "P1: VLTC (2m24s+1.12s)" [2319, 2322, 2525, 3052, 3271, 3583]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3583 | 95 | 28 | 61% | 3487 | 71% |
|  |  | E1 | 3603 | 44 | 132 | 58% | 3532 | 71% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3476 | 44 | 128 | 49% | 3479 | 74% |
|  |  | E1 | 3498 | 36 | 184 | 54% | 3463 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3297 | 36 | 208 | 53% | 3264 | 67% |
|  |  | E1 | 3270 | 30 | 320 | 52% | 3237 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3325 | 33 | 236 | 51% | 3317 | 63% |
|  |  | P1 | 3271 | 42 | 144 | 52% | 3256 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3193 | 27 | 376 | 48% | 3208 | 55% |
|  |  | P1 | 3166 | 40 | 178 | 52% | 3150 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2871 | 34 | 262 | 52% | 2854 | 45% |
|  |  | E1 | 2849 | 34 | 272 | 51% | 2840 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3052 | 32 | 310 | 58% | 2974 | 44% |
|  |  | E1 | 3090 | 30 | 352 | 57% | 3020 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2990 | 45 | 168 | 55% | 2928 | 34% |
|  |  | E1 | 2961 | 26 | 454 | 48% | 2973 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2628 | 41 | 208 | 55% | 2573 | 33% |
|  |  | E1 | 2547 | 32 | 326 | 54% | 2491 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2525 | 50 | 144 | 52% | 2493 | 23% |
|  |  | E1 | 2534 | 41 | 208 | 53% | 2493 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2360 | 51 | 144 | 49% | 2384 | 19% |
|  |  | E1 | 2462 | 39 | 228 | 53% | 2423 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2012 | 46 | 164 | 48% | 2033 | 22% |
|  |  | E1 | 2099 | 41 | 200 | 52% | 2082 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2322 | 50 | 140 | 53% | 2300 | 24% |
|  |  | E1 | 2290 | 39 | 240 | 50% | 2283 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2228 | 45 | 176 | 53% | 2202 | 18% |
|  |  | E1 | 2201 | 42 | 204 | 51% | 2194 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1914 | 42 | 204 | 47% | 1945 | 21% |
|  |  | E1 | 1910 | 42 | 212 | 51% | 1902 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2352 | 44 | 182 | 49% | 2364 | 22% |
|  |  | P1 | 2319 | 63 | 80 | 50% | 2319 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2167 | 44 | 200 | 52% | 2134 | 16% |
|  |  | P1 | 2194 | 48 | 164 | 55% | 2133 | 18% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1831 | 44 | 212 | 59% | 1701 | 18% |
|  |  | E1 | 1791 | 40 | 250 | 55% | 1697 | 17% |