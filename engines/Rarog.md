# Engine: Rarog

Author: Miloslav Macůrek

Home: https://github.com/maelic13/rarog

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2975<sub>(+1) | 3272<sub>(-4) | 3367<sub>(-4) |  |
| 2.6.0 | 2026-10-22 | 2974<sub>(+120) | 3276<sub>(+135) | 3371<sub>(+122) |  |
| 2.5.0 | 2026-10-05 | 2854<sub>(+352) | 3141<sub>(+268) | 3249<sub>(+232) |  |
| 2.4.0 | 2026-09-11 | 2502 | 2873 | 3017 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2946<sub>(-123) | 3305<sub>(+68) | 3344<sub>(+5) |  |
| 2.6.0 | 2026-10-22 | 3069<sub>(+214) | 3237<sub>(+81) | 3339<sub>(+85) |  |
| 2.5.0 | 2026-10-05 | 2855<sub>(+298) | 3156<sub>(+228) | 3254<sub>(+275) |  |
| 2.4.0 | 2026-09-11 | 2557 | 2928 | 2979 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-09-11 | 2614 | 2930 | 3015 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Rarog+<version>&body=###%20Engine%20name%0ARarog%0A%0A###%20Version%0A2.4.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:42:19

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.4.0", "2.5.0", "2.6.0", "2.7.0"]
  y-axis "Elo Rating" 2500 --> 3400
  line "E1: STC (8.0+0.08s)" [2502, 2854, 2974, 2975]
  line "E1: LTC (60.0+0.60s)" [2873, 3141, 3276, 3272]
  line "E1: VLTC (2m24s+1.12s)" [3017, 3249, 3371, 3367]
  line "P1: STC (8.0+0.08s)" [2557, 2855, 3069, 2946]
  line "P1: LTC (60.0+0.60s)" [2928, 3156, 3237, 3305]
  line "P1: VLTC (2m24s+1.12s)" [2979, 3254, 3339, 3344]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3344 | 38 | 188 | 52% | 3328 | 60% |
|  |  | E1 | 3367 | 34 | 222 | 49% | 3376 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3305 | 44 | 136 | 51% | 3301 | 62% |
|  |  | E1 | 3272 | 33 | 252 | 49% | 3278 | 57% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2946 | 36 | 238 | 53% | 2921 | 39% |
|  |  | E1 | 2975 | 28 | 374 | 53% | 2950 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3339 | 36 | 204 | 50% | 3337 | 62% |
|  |  | E1 | 3371 | 27 | 354 | 49% | 3379 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3237 | 33 | 258 | 52% | 3220 | 53% |
|  |  | E1 | 3276 | 28 | 348 | 51% | 3268 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3069 | 40 | 192 | 50% | 3069 | 42% |
|  |  | E1 | 2974 | 29 | 352 | 50% | 2970 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3254 | 36 | 206 | 53% | 3232 | 61% |
|  |  | E1 | 3249 | 29 | 320 | 53% | 3225 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3156 | 35 | 238 | 47% | 3179 | 52% |
|  |  | E1 | 3141 | 32 | 280 | 54% | 3113 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2855 | 43 | 170 | 50% | 2859 | 41% |
|  |  | E1 | 2854 | 32 | 320 | 55% | 2809 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2979 | 39 | 198 | 51% | 2973 | 42% |
|  |  | E1 | 3017 | 29 | 367 | 52% | 3005 | 41% |
|  |  | T1 | 3015 | 35 | 256 | 53% | 2984 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2928 | 42 | 168 | 53% | 2896 | 43% |
|  |  | E1 | 2873 | 32 | 310 | 47% | 2904 | 38% |
|  |  | T1 | 2930 | 33 | 292 | 57% | 2861 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2502 | 36 | 252 | 41% | 2596 | 33% |
|  |  | T1 | 2614 | 36 | 266 | 52% | 2564 | 29% |
|  |  | P1 | 2557 | 46 | 156 | 46% | 2593 | 31% |