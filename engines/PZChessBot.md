# Engine: PZChessBot

Author: Kevin Lu

Home: https://github.com/kevlu8/PZChessBot

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0 | 2026-11-20 | 3384<sub>(+93) | 3611<sub>(+78) | 3626<sub>(+32) |  |
| 7.1 | 2026-06-27 | 3291<sub>(+77) | 3533<sub>(-5) | 3594<sub>(-19) |  |
| 7.0 | 2026-05-07 | 3214 | 3538 | 3613 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0 | 2026-11-20 | 3452<sub>(+131) | 3609<sub>(+87) | 3610<sub>(+53) |  |
| 7.1 | 2026-06-27 | 3321<sub>(+62) | 3522<sub>(+62) | 3557<sub>(+23) |  |
| 7.0 | 2026-05-07 | 3259 | 3460 | 3534 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.1 | 2026-06-27 | 3333<sub>(+27) | 3530<sub>(+35) | 3544<sub>(+2) |  |
| 7.0 | 2026-05-07 | 3306<sub>(+96) | 3495<sub>(+61) | 3542<sub>(+52) |  |
| 6.1 | 2026-02-01 | 3210<sub>(+33) | 3434<sub>(+62) | 3490<sub>(+57) |  |
| 6.0 | 2026-01-01 | 3177<sub>(+121) | 3372<sub>(+124) | 3433<sub>(+154) |  |
| 5.0 | 2025-10-19 | 3056 | 3248 | 3279 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+PZChessBot+<version>&body=###%20Engine%20name%0APZChessBot%0A%0A###%20Version%0A7.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-03 05:42:46

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["7.0", "7.1", "8.0"]
  y-axis "Elo Rating" 3200 --> 3700
  line "E1: STC (8.0+0.08s)" [3214, 3291, 3384]
  line "E1: LTC (60.0+0.60s)" [3538, 3533, 3611]
  line "E1: VLTC (2m24s+1.12s)" [3613, 3594, 3626]
  line "P1: STC (8.0+0.08s)" [3259, 3321, 3452]
  line "P1: LTC (60.0+0.60s)" [3460, 3522, 3609]
  line "P1: VLTC (2m24s+1.12s)" [3534, 3557, 3610]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["5.0", "6.0", "6.1", "7.0", "7.1"]
  y-axis "Elo Rating" 3000 --> 3600
  line "T1: STC (8.0+0.08s)" [3056, 3177, 3210, 3306, 3333]
  line "T1: LTC (60.0+0.60s)" [3248, 3372, 3434, 3495, 3530]
  line "T1: VLTC (2m24s+1.12s)" [3279, 3433, 3490, 3542, 3544]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3610 | 104 | 20 | 50% | 3610 | 90% |
|  |  | E1 | 3626 | 34 | 204 | 50% | 3623 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3611 | 31 | 234 | 53% | 3594 | 85% |
|  |  | P1 | 3609 | 44 | 116 | 47% | 3626 | 89% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3384 | 31 | 268 | 51% | 3379 | 69% |
|  |  | P1 | 3452 | 52 | 88 | 50% | 3452 | 80% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3594 | 28 | 340 | 59% | 3471 | 76% |
|  |  | T1 | 3544 | 30 | 250 | 51% | 3538 | 85% |
|  |  | P1 | 3557 | 33 | 232 | 57% | 3497 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3533 | 29 | 316 | 54% | 3449 | 72% |
|  |  | T1 | 3530 | 29 | 284 | 50% | 3532 | 84% |
|  |  | P1 | 3522 | 32 | 244 | 55% | 3444 | 76% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3333 | 26 | 362 | 50% | 3332 | 71% |
|  |  | P1 | 3321 | 29 | 296 | 50% | 3322 | 70% |
|  |  | E1 | 3291 | 23 | 490 | 47% | 3314 | 67% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3542 | 25 | 362 | 50% | 3542 | 84% |
|  |  | P1 | 3534 | 118 | 20 | 73% | 3351 | 55% |
|  |  | E1 | 3613 | 63 | 72 | 58% | 3514 | 60% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3495 | 25 | 388 | 51% | 3490 | 84% |
|  |  | P1 | 3460 | 97 | 40 | 74% | 3113 | 43% |
|  |  | E1 | 3538 | 68 | 56 | 54% | 3498 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3306 | 28 | 340 | 50% | 3308 | 66% |
|  |  | P1 | 3259 | 78 | 56 | 60% | 3023 | 45% |
|  |  | E1 | 3214 | 60 | 80 | 46% | 3194 | 56% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3490 | 21 | 520 | 50% | 3488 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3434 | 23 | 464 | 50% | 3433 | 76% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3210 | 25 | 456 | 51% | 3202 | 56% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3433 | 28 | 312 | 50% | 3429 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3372 | 31 | 268 | 50% | 3372 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3177 | 32 | 264 | 49% | 3185 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3279 | 32 | 254 | 50% | 3268 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3248 | 38 | 184 | 53% | 3202 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3056 | 35 | 236 | 55% | 2973 | 52% |