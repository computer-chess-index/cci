# Engine: Igel

Author: Volodymyr Shcherbyna

Home: https://github.com/vshcherbyna/igel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.9.0 | 2026-11-29 | 3502<sub>(+100) | 3641<sub>(+35) | 3648<sub>(+29) |  |
| 3.9.0 | 2026-11-29 | 3402<sub>(+115) | 3606<sub>(+72) | 3619<sub>(+33) |  |
| 3.8.0 | 2026-10-18 | 3287<sub>(+73) | 3534<sub>(+40) | 3586<sub>(+44) |  |
| 3.7.0 | 2026-08-27 | 3214 | 3494 | 3542 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.9.0 | 2026-11-29 | 3430<sub>(+35) | 3580<sub>(+25) | 3605<sub>(-1) |  |
| 3.8.0 | 2026-10-18 | 3395<sub>(+86) | 3555<sub>(+11) | 3606<sub>(+23) |  |
| 3.7.0 | 2026-08-27 | 3309 | 3544 | 3583 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-08-27 | 3295<sub>(+106) | 3492<sub>(+72) | 3538<sub>(+67) |  |
| 3.6.0 | 2024-12-28 | 3189<sub>(+15) | 3420<sub>(+4) | 3471<sub>(+19) |  |
| 3.5.0 | 2023-06-22 | 3174 | 3416 | 3452 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Igel+<version>&body=###%20Engine%20name%0AIgel%0A%0A###%20Version%0A3.7.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 06:31:00

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.7.0", "3.8.0", "3.9.0", "3.9.0"]
  y-axis "Elo Rating" 3200 --> 3700
  line "E1: STC (8.0+0.08s)" [3214, 3287, 3502, 3402]
  line "E1: LTC (60.0+0.60s)" [3494, 3534, 3641, 3606]
  line "E1: VLTC (2m24s+1.12s)" [3542, 3586, 3648, 3619]
  line "P1: STC (8.0+0.08s)" [3309, 3395, 3430]
  line "P1: LTC (60.0+0.60s)" [3544, 3555, 3580]
  line "P1: VLTC (2m24s+1.12s)" [3583, 3606, 3605]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.5.0", "3.6.0", "3.7.0"]
  y-axis "Elo Rating" 3100 --> 3600
  line "T1: STC (8.0+0.08s)" [3174, 3189, 3295]
  line "T1: LTC (60.0+0.60s)" [3416, 3420, 3492]
  line "T1: VLTC (2m24s+1.12s)" [3452, 3471, 3538]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3648 | 98 | 24 | 48% | 3664 | 79% |
|  |  | P1 | 3605 | 128 | 12 | 50% | 3605 | 100% |
|  |  | E1 | 3619 | 39 | 152 | 50% | 3619 | 87% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3551 | 129 | 12 | 50% | 3551 | 100% |
|  |  | E1 | 3641 | 105 | 20 | 53% | 3625 | 85% |
|  |  | P1 | 3580 | 74 | 40 | 53% | 3564 | 90% |
|  |  | E1 | 3606 | 74 | 40 | 53% | 3588 | 90% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3502 | 55 | 80 | 54% | 3467 | 76% |
|  |  | P1 | 3430 | 43 | 132 | 52% | 3417 | 73% |
|  |  | E1 | 3402 | 26 | 372 | 48% | 3414 | 76% |
|  |  | P1 | 3420 | 77 | 40 | 51% | 3413 | 78% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3586 | 30 | 252 | 51% | 3579 | 88% |
|  |  | P1 | 3606 | 39 | 144 | 51% | 3596 | 92% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3534 | 28 | 304 | 51% | 3529 | 79% |
|  |  | P1 | 3555 | 37 | 168 | 49% | 3563 | 85% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3395 | 33 | 228 | 51% | 3389 | 69% |
|  |  | E1 | 3287 | 27 | 350 | 49% | 3291 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3538 | 28 | 282 | 51% | 3529 | 87% |
|  |  | P1 | 3583 | 38 | 154 | 51% | 3575 | 88% |
|  |  | E1 | 3542 | 32 | 220 | 49% | 3549 | 86% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3492 | 30 | 260 | 49% | 3497 | 80% |
|  |  | P1 | 3544 | 35 | 200 | 52% | 3532 | 78% |
|  |  | E1 | 3494 | 30 | 268 | 50% | 3497 | 79% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3295 | 32 | 248 | 50% | 3298 | 71% |
|  |  | P1 | 3309 | 32 | 246 | 50% | 3308 | 71% |
|  |  | E1 | 3214 | 26 | 380 | 47% | 3236 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3471 | 12 | 1674 | 50% | 3474 | 82% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3420 | 12 | 1616 | 50% | 3417 | 76% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3189 | 12 | 1708 | 49% | 3198 | 63% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3452 | 17 | 800 | 50% | 3449 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3416 | 17 | 828 | 49% | 3418 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3174 | 18 | 872 | 52% | 3133 | 58% |