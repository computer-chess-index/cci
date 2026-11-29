# Engine: Luminex

Author: Cheng Chang

Home: https://github.com/changcheng967/Luminex

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3285<sub>(+431) | 3499<sub>(+304) | 3607<sub>(+281) |  |
| 6.6.0 | 2026-11-14 | 2854<sub>(+304) | 3195<sub>(+232) | 3326<sub>(+233) |  |
| 6.5.1 | 2026-11-07 | 2550<sub>(+451) | 2963<sub>(+501) | 3093<sub>(+558) |  |
| 6.5.0 | 2026-11-06 | 2099<sub>(+189) | 2462<sub>(+261) | 2535<sub>(+245) |  |
| 6.3.0 | 2026-10-27 | 1910<sub>(+120) | 2201<sub>(+34) | 2290<sub>(-62) |  |
| 6.1.0 | 2026-09-24 | 1790 | 2167 | 2352 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3308<sub>(+437) | 3483<sub>(+317) | 3584<sub>(+312) |  |
| 6.6.0 | 2026-11-14 | 2871<sub>(+243) | 3166<sub>(+177) | 3272<sub>(+218) |  |
| 6.5.1 | 2026-11-07 | 2628<sub>(+615) | 2989<sub>(+631) | 3054<sub>(+529) |  |
| 6.5.0 | 2026-11-06 | 2013<sub>(+99) | 2358<sub>(+130) | 2525<sub>(+204) |  |
| 6.3.0 | 2026-10-27 | 1914<sub>(+83) | 2228<sub>(+33) | 2321<sub>(+2) |  |
| 6.1.0 | 2026-09-24 | 1831 | 2195 | 2319 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.1.0 | 2026-09-24 | 1831 | 2195 | 2319 |  |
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

Generated: 2026-11-29 05:40:06

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.0", "6.3.0", "6.5.0", "6.5.1", "6.6.0", "6.7.0"]
  y-axis "Elo Rating" 1700 --> 3700
  line "E1: STC (8.0+0.08s)" [1790, 1910, 2099, 2550, 2854, 3285]
  line "E1: LTC (60.0+0.60s)" [2167, 2201, 2462, 2963, 3195, 3499]
  line "E1: VLTC (2m24s+1.12s)" [2352, 2290, 2535, 3093, 3326, 3607]
  line "P1: STC (8.0+0.08s)" [1831, 1914, 2013, 2628, 2871, 3308]
  line "P1: LTC (60.0+0.60s)" [2195, 2228, 2358, 2989, 3166, 3483]
  line "P1: VLTC (2m24s+1.12s)" [2319, 2321, 2525, 3054, 3272, 3584]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3584 | 95 | 28 | 61% | 3490 | 71% |
|  |  | E1 | 3607 | 44 | 132 | 58% | 3534 | 71% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3483 | 54 | 86 | 49% | 3482 | 72% |
|  |  | E1 | 3499 | 44 | 128 | 56% | 3451 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3308 | 49 | 116 | 57% | 3233 | 60% |
|  |  | E1 | 3285 | 39 | 196 | 55% | 3221 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3272 | 42 | 144 | 52% | 3256 | 67% |
|  |  | E1 | 3326 | 34 | 224 | 51% | 3320 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3166 | 40 | 174 | 52% | 3148 | 52% |
|  |  | E1 | 3195 | 27 | 372 | 48% | 3210 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2871 | 34 | 262 | 52% | 2854 | 45% |
|  |  | E1 | 2854 | 34 | 268 | 51% | 2843 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3054 | 32 | 310 | 58% | 2975 | 44% |
|  |  | E1 | 3093 | 30 | 352 | 57% | 3023 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2989 | 45 | 168 | 55% | 2927 | 34% |
|  |  | E1 | 2963 | 26 | 454 | 48% | 2975 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2550 | 32 | 326 | 54% | 2493 | 33% |
|  |  | P1 | 2628 | 41 | 208 | 55% | 2573 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2525 | 50 | 144 | 52% | 2492 | 23% |
|  |  | E1 | 2535 | 41 | 208 | 53% | 2498 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2358 | 51 | 144 | 49% | 2384 | 19% |
|  |  | E1 | 2462 | 39 | 228 | 53% | 2425 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2013 | 46 | 164 | 48% | 2036 | 22% |
|  |  | E1 | 2099 | 41 | 200 | 52% | 2082 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2321 | 50 | 140 | 53% | 2299 | 24% |
|  |  | E1 | 2290 | 39 | 240 | 50% | 2283 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2228 | 45 | 176 | 53% | 2202 | 18% |
|  |  | E1 | 2201 | 42 | 204 | 51% | 2194 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1910 | 42 | 212 | 51% | 1902 | 16% |
|  |  | P1 | 1914 | 42 | 204 | 47% | 1947 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2319 | 63 | 80 | 50% | 2318 | 30% |
|  |  | E1 | 2352 | 44 | 182 | 49% | 2364 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2195 | 48 | 164 | 55% | 2133 | 18% |
|  |  | E1 | 2167 | 44 | 200 | 52% | 2134 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1831 | 44 | 212 | 59% | 1701 | 18% |
|  |  | E1 | 1790 | 40 | 250 | 55% | 1696 | 17% |