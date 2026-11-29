# Engine: Rarog

Author: Miloslav Macůrek

Home: https://github.com/maelic13/rarog

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2975<sub>(+5) | 3271<sub>(-4) | 3372<sub>(+2) |  |
| 2.6.0 | 2026-10-22 | 2970<sub>(+117) | 3275<sub>(+135) | 3370<sub>(+122) |  |
| 2.5.0 | 2026-10-05 | 2853<sub>(+353) | 3140<sub>(+269) | 3248<sub>(+233) |  |
| 2.4.0 | 2026-09-11 | 2500 | 2871 | 3015 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2944<sub>(-122) | 3305<sub>(+69) | 3343<sub>(+6) |  |
| 2.6.0 | 2026-10-22 | 3066<sub>(+212) | 3236<sub>(+80) | 3337<sub>(+85) |  |
| 2.5.0 | 2026-10-05 | 2854<sub>(+298) | 3156<sub>(+228) | 3252<sub>(+273) |  |
| 2.4.0 | 2026-09-11 | 2556 | 2928 | 2979 |  |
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

Generated: 2026-11-29 05:41:58

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.4.0", "2.5.0", "2.6.0", "2.7.0"]
  y-axis "Elo Rating" 2500 --> 3400
  line "E1: STC (8.0+0.08s)" [2500, 2853, 2970, 2975]
  line "E1: LTC (60.0+0.60s)" [2871, 3140, 3275, 3271]
  line "E1: VLTC (2m24s+1.12s)" [3015, 3248, 3370, 3372]
  line "P1: STC (8.0+0.08s)" [2556, 2854, 3066, 2944]
  line "P1: LTC (60.0+0.60s)" [2928, 3156, 3236, 3305]
  line "P1: VLTC (2m24s+1.12s)" [2979, 3252, 3337, 3343]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3343 | 38 | 188 | 52% | 3326 | 60% |
|  |  | E1 | 3372 | 37 | 186 | 49% | 3376 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3271 | 33 | 244 | 49% | 3278 | 57% |
|  |  | P1 | 3305 | 44 | 136 | 51% | 3301 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2975 | 29 | 366 | 53% | 2947 | 43% |
|  |  | P1 | 2944 | 38 | 218 | 53% | 2917 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3337 | 36 | 204 | 50% | 3336 | 62% |
|  |  | E1 | 3370 | 27 | 354 | 49% | 3378 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3236 | 33 | 258 | 52% | 3218 | 53% |
|  |  | E1 | 3275 | 28 | 348 | 51% | 3267 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3066 | 40 | 192 | 50% | 3067 | 42% |
|  |  | E1 | 2970 | 30 | 348 | 50% | 2967 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3252 | 36 | 206 | 53% | 3231 | 61% |
|  |  | E1 | 3248 | 29 | 320 | 53% | 3224 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3156 | 35 | 238 | 47% | 3179 | 52% |
|  |  | E1 | 3140 | 32 | 280 | 54% | 3112 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2854 | 43 | 170 | 50% | 2858 | 41% |
|  |  | E1 | 2853 | 32 | 320 | 55% | 2808 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3015 | 29 | 367 | 52% | 3004 | 41% |
|  |  | T1 | 3015 | 35 | 256 | 53% | 2984 | 40% |
|  |  | P1 | 2979 | 39 | 198 | 51% | 2973 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2871 | 32 | 310 | 47% | 2903 | 38% |
|  |  | T1 | 2930 | 33 | 292 | 57% | 2861 | 38% |
|  |  | P1 | 2928 | 42 | 168 | 53% | 2894 | 43% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2614 | 36 | 266 | 52% | 2564 | 29% |
|  |  | P1 | 2556 | 46 | 156 | 46% | 2593 | 31% |
|  |  | E1 | 2500 | 36 | 252 | 41% | 2595 | 33% |