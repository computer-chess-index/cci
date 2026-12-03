# Engine: Zigqueen

Author: Matthias Stier

Home: https://github.com/stierms/zigqueen

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3359<sub>(+38) | 3610<sub>(+62) | 3646<sub>(+35) |  |
| 6.5.0 | 2026-10-21 | 3321<sub>(+72) | 3548<sub>(+46) | 3611<sub>(+20) |  |
| 6.4.0 | 2026-10-10 | 3249<sub>(+29) | 3502<sub>(+18) | 3591<sub>(+1) |  |
| 6.3.0 | 2026-09-25 | 3220<sub>(+188) | 3484<sub>(+77) | 3590<sub>(+139) |  |
| 6.1.1 | 2026-09-03 | 3032 | 3407 | 3451 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3407<sub>(+8) | 3511<sub>(-64) | 3617<sub>(+18) |  |
| 6.5.0 | 2026-10-21 | 3399<sub>(+74) | 3575<sub>(+80) | 3599<sub>(+51) |  |
| 6.4.0 | 2026-10-10 | 3325<sub>(+131) | 3495<sub>(+47) | 3548<sub>(-21) |  |
| 6.3.0 | 2026-09-25 | 3194<sub>(+46) | 3448<sub>(+35) | 3569<sub>(+97) |  |
| 6.1.1 | 2026-09-03 | 3148 | 3413 | 3472 |  |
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

Generated: 2026-12-03 05:46:26

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.1", "6.3.0", "6.4.0", "6.5.0", "6.6.0"]
  y-axis "Elo Rating" 3000 --> 3700
  line "E1: STC (8.0+0.08s)" [3032, 3220, 3249, 3321, 3359]
  line "E1: LTC (60.0+0.60s)" [3407, 3484, 3502, 3548, 3610]
  line "E1: VLTC (2m24s+1.12s)" [3451, 3590, 3591, 3611, 3646]
  line "P1: STC (8.0+0.08s)" [3148, 3194, 3325, 3399, 3407]
  line "P1: LTC (60.0+0.60s)" [3413, 3448, 3495, 3575, 3511]
  line "P1: VLTC (2m24s+1.12s)" [3472, 3569, 3548, 3599, 3617]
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
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3617 | 53 | 76 | 50% | 3615 | 95% |
|  |  | E1 | 3646 | 41 | 136 | 51% | 3638 | 89% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3511 | 76 | 40 | 45% | 3544 | 80% |
|  |  | E1 | 3610 | 36 | 180 | 52% | 3595 | 81% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3407 | 66 | 52 | 46% | 3433 | 85% |
|  |  | E1 | 3359 | 42 | 142 | 51% | 3351 | 74% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3599 | 50 | 92 | 50% | 3599 | 87% |
|  |  | E1 | 3611 | 37 | 172 | 52% | 3598 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3575 | 50 | 92 | 49% | 3576 | 86% |
|  |  | E1 | 3548 | 37 | 170 | 52% | 3537 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3399 | 49 | 100 | 53% | 3378 | 80% |
|  |  | E1 | 3321 | 36 | 192 | 52% | 3308 | 72% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3548 | 56 | 72 | 54% | 3519 | 89% |
|  |  | E1 | 3591 | 44 | 120 | 53% | 3573 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3502 | 47 | 108 | 50% | 3495 | 82% |
|  |  | P1 | 3495 | 65 | 56 | 56% | 3452 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3249 | 32 | 250 | 56% | 3204 | 69% |
|  |  | P1 | 3325 | 51 | 100 | 55% | 3286 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3525 | 37 | 174 | 47% | 3544 | 79% |
|  |  | P1 | 3569 | 78 | 36 | 46% | 3596 | 92% |
|  |  | E1 | 3590 | 48 | 100 | 48% | 3603 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3487 | 43 | 126 | 50% | 3488 | 82% |
|  |  | P1 | 3448 | 54 | 76 | 49% | 3457 | 95% |
|  |  | E1 | 3484 | 51 | 92 | 49% | 3490 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3258 | 41 | 147 | 53% | 3231 | 70% |
|  |  | P1 | 3194 | 47 | 120 | 42% | 3255 | 67% |
|  |  | E1 | 3220 | 43 | 138 | 48% | 3233 | 64% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3478 | 45 | 114 | 50% | 3475 | 85% |
|  |  | P1 | 3472 | 57 | 78 | 58% | 3368 | 73% |
|  |  | E1 | 3451 | 49 | 124 | 59% | 3264 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3432 | 35 | 200 | 48% | 3447 | 78% |
|  |  | P1 | 3413 | 68 | 78 | 70% | 2998 | 47% |
|  |  | E1 | 3407 | 53 | 116 | 68% | 3029 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3173 | 34 | 240 | 52% | 3160 | 57% |
|  |  | P1 | 3148 | 73 | 54 | 56% | 3070 | 56% |
|  |  | E1 | 3032 | 57 | 88 | 54% | 2997 | 58% |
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