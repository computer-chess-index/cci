# Engine: Caissa

Author: Michał Witanowski

Home: https://github.com/Witek902/Caissa

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-09-19 | 3432<sub>(+83) | 3583<sub>(+30) | 3613<sub>(+14) |  |
| 1.26 | 2026-08-09 | 3349<sub>(-15) | 3553<sub>(+39) | 3599<sub>(-3) |  |
| 1.25 | 2026-04-05 | 3364 | 3514 | 3602 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-09-19 | 3367<sub>(+12) | 3573<sub>(+10) | 3526<sub>(-68) |  |
| 1.26 | 2026-08-09 | 3355<sub>(-77) | 3563<sub>(-12) | 3594<sub>(+69) |  |
| 1.25 | 2026-04-05 | 3432 | 3575 | 3525 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-09-19 | 3443<sub>(+18) | 3556<sub>(+11) | 3580<sub>(+13) |  |
| 1.26 | 2026-08-09 | 3425<sub>(+34) | 3545<sub>(+1) | 3567<sub>(-4) |  |
| 1.25 | 2026-04-05 | 3391<sub>(-10) | 3544<sub>(-5) | 3571<sub>(+6) |  |
| 1.24 | 2025-12-03 | 3401<sub>(+2) | 3549<sub>(+15) | 3565<sub>(+2) |  |
| 1.23 | 2025-08-21 | 3399<sub>(+17) | 3534<sub>(+4) | 3563<sub>(+18) |  |
| 1.22 | 2025-04-30 | 3382<sub>(+7) | 3530<sub>(+8) | 3545<sub>(-12) |  |
| 1.21 | 2024-10-27 | 3375<sub>(+7) | 3522<sub>(+19) | 3557<sub>(-2) |  |
| 1.20 | 2024-07-28 | 3368 | 3503 | 3559 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Caissa+<version>&body=###%20Engine%20name%0ACaissa%0A%0A###%20Version%0A2.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 05:37:19

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.25", "1.26", "2.0"]
  y-axis "Elo Rating" 3300 --> 3700
  line "E1: STC (8.0+0.08s)" [3364, 3349, 3432]
  line "E1: LTC (60.0+0.60s)" [3514, 3553, 3583]
  line "E1: VLTC (2m24s+1.12s)" [3602, 3599, 3613]
  line "P1: STC (8.0+0.08s)" [3432, 3355, 3367]
  line "P1: LTC (60.0+0.60s)" [3575, 3563, 3573]
  line "P1: VLTC (2m24s+1.12s)" [3525, 3594, 3526]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.20", "1.21", "1.22", "1.23", "1.24", "1.25", "1.26", "2.0"]
  y-axis "Elo Rating" 3300 --> 3600
  line "T1: STC (8.0+0.08s)" [3368, 3375, 3382, 3399, 3401, 3391, 3425, 3443]
  line "T1: LTC (60.0+0.60s)" [3503, 3522, 3530, 3534, 3549, 3544, 3545, 3556]
  line "T1: VLTC (2m24s+1.12s)" [3559, 3557, 3545, 3563, 3565, 3571, 3567, 3580]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3526 | 218 | 4 | 38% | 3596 | 75% |
|  |  | T1 | 3580 | 40 | 144 | 51% | 3573 | 88% |
|  |  | E1 | 3613 | 36 | 176 | 49% | 3618 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3583 | 35 | 190 | 52% | 3565 | 89% |
|  |  | P1 | 3573 | 112 | 16 | 50% | 3573 | 100% |
|  |  | T1 | 3556 | 41 | 130 | 50% | 3553 | 96% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3432 | 32 | 232 | 51% | 3426 | 78% |
|  |  | P1 | 3367 | 43 | 128 | 48% | 3379 | 77% |
|  |  | T1 | 3443 | 41 | 138 | 50% | 3441 | 81% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.26 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3599 | 29 | 272 | 51% | 3595 | 86% |
|  |  | P1 | 3594 | 40 | 140 | 50% | 3596 | 88% |
|  |  | T1 | 3567 | 31 | 242 | 50% | 3567 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3553 | 28 | 310 | 50% | 3553 | 82% |
|  |  | P1 | 3563 | 36 | 172 | 49% | 3568 | 88% |
|  |  | T1 | 3545 | 27 | 318 | 51% | 3541 | 85% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3349 | 23 | 490 | 49% | 3360 | 71% |
|  |  | P1 | 3355 | 27 | 352 | 49% | 3363 | 72% |
|  |  | T1 | 3425 | 28 | 302 | 50% | 3422 | 76% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.25 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3525 | 89 | 32 | 66% | 3407 | 69% |
|  |  | T1 | 3571 | 23 | 420 | 50% | 3569 | 91% |
|  |  | E1 | 3602 | 63 | 68 | 63% | 3409 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3514 | 67 | 64 | 62% | 3337 | 64% |
|  |  | T1 | 3544 | 23 | 440 | 50% | 3542 | 86% |
|  |  | P1 | 3575 | 103 | 32 | 73% | 3125 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3364 | 62 | 80 | 58% | 3229 | 53% |
|  |  | T1 | 3391 | 23 | 460 | 48% | 3403 | 73% |
|  |  | P1 | 3432 | 97 | 32 | 67% | 3276 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.24 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3565 | 28 | 296 | 52% | 3555 | 91% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3549 | 29 | 272 | 50% | 3546 | 92% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3401 | 21 | 534 | 50% | 3399 | 75% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.23 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3563 | 28 | 288 | 51% | 3557 | 91% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3534 | 29 | 280 | 51% | 3532 | 87% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3399 | 23 | 468 | 48% | 3411 | 73% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.22 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3545 | 24 | 388 | 50% | 3545 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3530 | 25 | 356 | 49% | 3534 | 87% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3382 | 25 | 380 | 50% | 3380 | 76% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.21 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3557 | 18 | 724 | 51% | 3551 | 92% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3522 | 15 | 1096 | 51% | 3503 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3375 | 15 | 1136 | 50% | 3376 | 74% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.20 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3559 | 36 | 176 | 51% | 3553 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3503 | 37 | 168 | 50% | 3471 | 89% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3368 | 30 | 267 | 48% | 3382 | 75% |