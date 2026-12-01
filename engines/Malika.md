# Engine: Malika

Author: Fauzi Dabat Akram

Home: https://github.com/FauziAkram/Malika-releases

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.821 | 2026-08-12 | 3101<sub>(+24) | 3402<sub>(+32) | 3467<sub>(+50) |  |
| 1.685 | 2026-07-17 | 3077 | 3370 | 3417 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.821 | 2026-08-12 | 3110<sub>(+45) | 3353<sub>(+25) | 3410<sub>(+105) |  |
| 1.685 | 2026-07-17 | 3065 | 3328 | 3305 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.821 | 2026-08-12 | 3117<sub>(+8) | 3378<sub>(+80) | 3430<sub>(+62) |  |
| 1.685 | 2026-07-17 | 3109<sub>(+65) | 3298<sub>(+43) | 3368<sub>(+81) |  |
| 1.116 | 2026-05-07 | 3044<sub>(+56) | 3255<sub>(+64) | 3287<sub>(+20) |  |
| 1.0 | 2026-03-26 | 2988<sub>(+314) | 3191<sub>(+294) | 3267<sub>(+363) |  |
| 0.892 | 2026-02-23 | 2674<sub>(-44) | 2897<sub>(-103) | 2904<sub>(-206) |  |
| 0.418 | 2026-02-07 | 2718 | 3000 | 3110 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Malika+<version>&body=###%20Engine%20name%0AMalika%0A%0A###%20Version%0A1.821" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:40:38

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.685", "1.821"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3077, 3101]
  line "E1: LTC (60.0+0.60s)" [3370, 3402]
  line "E1: VLTC (2m24s+1.12s)" [3417, 3467]
  line "P1: STC (8.0+0.08s)" [3065, 3110]
  line "P1: LTC (60.0+0.60s)" [3328, 3353]
  line "P1: VLTC (2m24s+1.12s)" [3305, 3410]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.418", "0.892", "1.0", "1.116", "1.685", "1.821"]
  y-axis "Elo Rating" 2600 --> 3500
  line "T1: STC (8.0+0.08s)" [2718, 2674, 2988, 3044, 3109, 3117]
  line "T1: LTC (60.0+0.60s)" [3000, 2897, 3191, 3255, 3298, 3378]
  line "T1: VLTC (2m24s+1.12s)" [3110, 2904, 3267, 3287, 3368, 3430]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.821 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3410 | 31 | 272 | 48% | 3424 | 65% |
|  |  | E1 | 3467 | 26 | 406 | 50% | 3465 | 62% |
|  |  | T1 | 3430 | 27 | 340 | 50% | 3430 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3402 | 24 | 460 | 50% | 3406 | 58% |
|  |  | T1 | 3378 | 28 | 320 | 50% | 3380 | 67% |
|  |  | P1 | 3353 | 30 | 304 | 50% | 3352 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3101 | 24 | 526 | 48% | 3121 | 45% |
|  |  | T1 | 3117 | 28 | 352 | 52% | 3104 | 55% |
|  |  | P1 | 3110 | 31 | 302 | 49% | 3116 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.685 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3368 | 28 | 348 | 49% | 3374 | 61% |
|  |  | P1 | 3305 | 68 | 68 | 62% | 3174 | 50% |
|  |  | E1 | 3417 | 38 | 196 | 56% | 3345 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3298 | 29 | 324 | 50% | 3295 | 61% |
|  |  | P1 | 3328 | 96 | 28 | 46% | 3351 | 57% |
|  |  | E1 | 3370 | 46 | 130 | 52% | 3347 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3109 | 32 | 272 | 49% | 3117 | 50% |
|  |  | P1 | 3065 | 64 | 76 | 53% | 3012 | 38% |
|  |  | E1 | 3077 | 44 | 162 | 49% | 3077 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.116 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3287 | 28 | 366 | 48% | 3305 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3255 | 25 | 466 | 49% | 3266 | 46% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3044 | 27 | 422 | 51% | 3033 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3267 | 28 | 366 | 50% | 3268 | 46% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3191 | 29 | 364 | 50% | 3189 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2988 | 29 | 408 | 52% | 2966 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.892 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2904 | 35 | 286 | 49% | 2916 | 23% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2897 | 34 | 288 | 49% | 2905 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2674 | 35 | 292 | 52% | 2651 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.418 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3110 | 33 | 276 | 50% | 3108 | 46% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3000 | 35 | 244 | 52% | 2982 | 42% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2718 | 37 | 228 | 51% | 2707 | 33% |