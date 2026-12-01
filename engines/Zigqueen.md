# Engine: Zigqueen

Author: Matthias Stier

Home: https://github.com/stierms/zigqueen

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3364<sub>(+39) | 3615<sub>(+62) | 3652<sub>(+37) |  |
| 6.5.0 | 2026-10-21 | 3325<sub>(+71) | 3553<sub>(+47) | 3615<sub>(+19) |  |
| 6.4.0 | 2026-10-10 | 3254<sub>(+38) | 3506<sub>(+19) | 3596<sub>(+1) |  |
| 6.3.0 | 2026-09-25 | 3216<sub>(+180) | 3487<sub>(+76) | 3595<sub>(+140) |  |
| 6.1.1 | 2026-09-03 | 3036 | 3411 | 3455 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3410<sub>(+9) | 3521<sub>(-55) | 3619<sub>(+17) |  |
| 6.5.0 | 2026-10-21 | 3401<sub>(+73) | 3576<sub>(+79) | 3602<sub>(+51) |  |
| 6.4.0 | 2026-10-10 | 3328<sub>(+130) | 3497<sub>(+48) | 3551<sub>(-21) |  |
| 6.3.0 | 2026-09-25 | 3198<sub>(+48) | 3449<sub>(+35) | 3572<sub>(+98) |  |
| 6.1.1 | 2026-09-03 | 3150 | 3414 | 3474 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.3.0 | 2026-09-25 | 3258<sub>(+85) | 3487<sub>(+55) | 3525<sub>(+47) |  |
| 6.1.1 | 2026-09-03 | 3173<sub>(-27) | 3432<sub>(+81) | 3478<sub>(-13) |  |
| 6.1.0 | 2026-08-31 | 3200<sub>(+75) | 3351<sub>(-12) | 3491<sub>(+88) |  |
| 6.0.0 | 2026-08-19 | 3125<sub>(+116) | 3363<sub>(+37) | 3403<sub>(+17) |  |
| 5.8.3 | 2026-07-25 | 3009 | 3326 | 3386 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Zigqueen+<version>&body=###%20Engine%20name%0AZigqueen%0A%0A###%20Version%0A6.3.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:45:32

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.1", "6.3.0", "6.4.0", "6.5.0", "6.6.0"]
  y-axis "Elo Rating" 3000 --> 3700
  line "E1: STC (8.0+0.08s)" [3036, 3216, 3254, 3325, 3364]
  line "E1: LTC (60.0+0.60s)" [3411, 3487, 3506, 3553, 3615]
  line "E1: VLTC (2m24s+1.12s)" [3455, 3595, 3596, 3615, 3652]
  line "P1: STC (8.0+0.08s)" [3150, 3198, 3328, 3401, 3410]
  line "P1: LTC (60.0+0.60s)" [3414, 3449, 3497, 3576, 3521]
  line "P1: VLTC (2m24s+1.12s)" [3474, 3572, 3551, 3602, 3619]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["5.8.3", "6.0.0", "6.1.0", "6.1.1", "6.3.0"]
  y-axis "Elo Rating" 3000 --> 3600
  line "T1: STC (8.0+0.08s)" [3009, 3125, 3200, 3173, 3258]
  line "T1: LTC (60.0+0.60s)" [3326, 3363, 3351, 3432, 3487]
  line "T1: VLTC (2m24s+1.12s)" [3386, 3403, 3491, 3478, 3525]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3652 | 41 | 136 | 51% | 3644 | 89% |
|  |  | P1 | 3619 | 53 | 76 | 50% | 3618 | 95% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3615 | 36 | 180 | 52% | 3600 | 81% |
|  |  | P1 | 3521 | 80 | 36 | 46% | 3548 | 81% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3364 | 42 | 142 | 51% | 3356 | 74% |
|  |  | P1 | 3410 | 66 | 52 | 46% | 3436 | 85% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3602 | 50 | 92 | 50% | 3602 | 87% |
|  |  | E1 | 3615 | 37 | 172 | 52% | 3602 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3576 | 50 | 92 | 49% | 3579 | 86% |
|  |  | E1 | 3553 | 37 | 170 | 52% | 3541 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3401 | 49 | 100 | 53% | 3379 | 80% |
|  |  | E1 | 3325 | 36 | 192 | 52% | 3310 | 72% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3596 | 44 | 120 | 53% | 3579 | 85% |
|  |  | P1 | 3551 | 56 | 72 | 54% | 3522 | 89% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3497 | 65 | 56 | 56% | 3453 | 80% |
|  |  | E1 | 3506 | 47 | 108 | 50% | 3499 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3328 | 51 | 100 | 55% | 3289 | 62% |
|  |  | E1 | 3254 | 32 | 250 | 56% | 3208 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3525 | 37 | 174 | 47% | 3544 | 79% |
|  |  | P1 | 3572 | 78 | 36 | 46% | 3599 | 92% |
|  |  | E1 | 3595 | 48 | 100 | 48% | 3609 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3487 | 43 | 126 | 50% | 3488 | 82% |
|  |  | P1 | 3449 | 58 | 64 | 48% | 3460 | 94% |
|  |  | E1 | 3487 | 51 | 92 | 49% | 3494 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3258 | 41 | 147 | 53% | 3231 | 70% |
|  |  | P1 | 3198 | 47 | 116 | 42% | 3258 | 66% |
|  |  | E1 | 3216 | 44 | 134 | 47% | 3236 | 64% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3478 | 45 | 114 | 50% | 3475 | 85% |
|  |  | P1 | 3474 | 57 | 78 | 58% | 3371 | 73% |
|  |  | E1 | 3455 | 49 | 124 | 59% | 3268 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3414 | 68 | 78 | 70% | 3000 | 47% |
|  |  | E1 | 3411 | 53 | 116 | 68% | 3032 | 55% |
|  |  | T1 | 3432 | 35 | 200 | 48% | 3447 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3150 | 73 | 54 | 56% | 3071 | 56% |
|  |  | E1 | 3036 | 57 | 88 | 54% | 3001 | 58% |
|  |  | T1 | 3173 | 34 | 240 | 52% | 3160 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3491 | 41 | 140 | 53% | 3472 | 81% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3351 | 47 | 112 | 49% | 3357 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3200 | 44 | 136 | 49% | 3209 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3403 | 45 | 120 | 50% | 3399 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3363 | 39 | 160 | 50% | 3362 | 74% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3125 | 45 | 132 | 50% | 3123 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.8.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3386 | 33 | 228 | 48% | 3399 | 76% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3326 | 40 | 160 | 51% | 3318 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3009 | 38 | 188 | 54% | 2977 | 57% |