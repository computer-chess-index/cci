# Engine: Luminex

Author: Cheng Chang

Home: https://github.com/changcheng967/Luminex

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3274<sub>(+420) | 3501<sub>(+304) | 3607<sub>(+279) |  |
| 6.6.0 | 2026-11-14 | 2854<sub>(+304) | 3197<sub>(+232) | 3328<sub>(+234) |  |
| 6.5.1 | 2026-11-07 | 2550<sub>(+449) | 2965<sub>(+501) | 3094<sub>(+559) |  |
| 6.5.0 | 2026-11-06 | 2101<sub>(+191) | 2464<sub>(+263) | 2535<sub>(+245) |  |
| 6.3.0 | 2026-10-27 | 1910<sub>(+120) | 2201<sub>(+34) | 2290<sub>(-63) |  |
| 6.1.0 | 2026-09-24 | 1790 | 2167 | 2353 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3302<sub>(+432) | 3475<sub>(+312) | 3582<sub>(+311) |  |
| 6.6.0 | 2026-11-14 | 2870<sub>(+244) | 3163<sub>(+175) | 3271<sub>(+220) |  |
| 6.5.1 | 2026-11-07 | 2626<sub>(+617) | 2988<sub>(+631) | 3051<sub>(+529) |  |
| 6.5.0 | 2026-11-06 | 2009<sub>(+99) | 2357<sub>(+131) | 2522<sub>(+203) |  |
| 6.3.0 | 2026-10-27 | 1910<sub>(+83) | 2226<sub>(+35) | 2319<sub>(+1) |  |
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

Generated: 2026-12-02 05:40:28

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.0", "6.3.0", "6.5.0", "6.5.1", "6.6.0", "6.7.0"]
  y-axis "Elo Rating" 1700 --> 3700
  line "E1: STC (8.0+0.08s)" [1790, 1910, 2101, 2550, 2854, 3274]
  line "E1: LTC (60.0+0.60s)" [2167, 2201, 2464, 2965, 3197, 3501]
  line "E1: VLTC (2m24s+1.12s)" [2353, 2290, 2535, 3094, 3328, 3607]
  line "P1: STC (8.0+0.08s)" [1827, 1910, 2009, 2626, 2870, 3302]
  line "P1: LTC (60.0+0.60s)" [2191, 2226, 2357, 2988, 3163, 3475]
  line "P1: VLTC (2m24s+1.12s)" [2318, 2319, 2522, 3051, 3271, 3582]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3582 | 95 | 28 | 61% | 3486 | 71% |
|  |  | E1 | 3607 | 44 | 132 | 58% | 3536 | 71% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3475 | 44 | 128 | 49% | 3478 | 74% |
|  |  | E1 | 3501 | 37 | 180 | 54% | 3465 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3302 | 38 | 180 | 54% | 3258 | 68% |
|  |  | E1 | 3274 | 30 | 316 | 53% | 3240 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3271 | 42 | 144 | 52% | 3255 | 67% |
|  |  | E1 | 3328 | 33 | 236 | 51% | 3321 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3163 | 40 | 178 | 52% | 3148 | 53% |
|  |  | E1 | 3197 | 27 | 376 | 48% | 3212 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2870 | 34 | 262 | 52% | 2853 | 45% |
|  |  | E1 | 2854 | 34 | 268 | 51% | 2843 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3051 | 32 | 310 | 58% | 2973 | 44% |
|  |  | E1 | 3094 | 30 | 352 | 57% | 3023 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2988 | 45 | 168 | 55% | 2925 | 34% |
|  |  | E1 | 2965 | 26 | 454 | 48% | 2975 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2626 | 41 | 208 | 55% | 2570 | 33% |
|  |  | E1 | 2550 | 32 | 326 | 54% | 2493 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2522 | 50 | 144 | 52% | 2491 | 23% |
|  |  | E1 | 2535 | 41 | 208 | 53% | 2496 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2357 | 51 | 144 | 49% | 2383 | 19% |
|  |  | E1 | 2464 | 39 | 228 | 53% | 2425 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2009 | 46 | 164 | 48% | 2030 | 22% |
|  |  | E1 | 2101 | 41 | 200 | 52% | 2082 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2319 | 50 | 140 | 53% | 2298 | 24% |
|  |  | E1 | 2290 | 39 | 240 | 50% | 2283 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2226 | 45 | 176 | 53% | 2199 | 18% |
|  |  | E1 | 2201 | 42 | 204 | 51% | 2194 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1910 | 42 | 204 | 47% | 1943 | 21% |
|  |  | E1 | 1910 | 42 | 212 | 51% | 1902 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2318 | 63 | 80 | 50% | 2317 | 30% |
|  |  | E1 | 2353 | 44 | 182 | 49% | 2364 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2191 | 48 | 164 | 55% | 2130 | 18% |
|  |  | E1 | 2167 | 44 | 200 | 52% | 2134 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1827 | 44 | 212 | 59% | 1697 | 18% |
|  |  | E1 | 1790 | 40 | 250 | 55% | 1696 | 17% |