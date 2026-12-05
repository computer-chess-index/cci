# Engine: Igel

Author: Volodymyr Shcherbyna

Home: https://github.com/vshcherbyna/igel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.9.0 | 2026-11-29 | 3502<sub>(+103) | 3641<sub>(+36) | 3648<sub>(+27) |  |
| 3.9.0 | 2026-11-29 | 3399<sub>(+113) | 3605<sub>(+71) | 3621<sub>(+35) |  |
| 3.8.0 | 2026-10-18 | 3286<sub>(+72) | 3534<sub>(+40) | 3586<sub>(+44) |  |
| 3.7.0 | 2026-08-27 | 3214 | 3494 | 3542 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.9.0 | 2026-11-29 | 3422<sub>(+29) | 3576<sub>(+25) | 3600<sub>(-2) |  |
| 3.8.0 | 2026-10-18 | 3393<sub>(+88) | 3551<sub>(+10) | 3602<sub>(+23) |  |
| 3.7.0 | 2026-08-27 | 3305 | 3541 | 3579 |  |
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

Generated: 2026-12-05 05:39:23

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.7.0", "3.8.0", "3.9.0", "3.9.0"]
  y-axis "Elo Rating" 3200 --> 3700
  line "E1: STC (8.0+0.08s)" [3214, 3286, 3502, 3399]
  line "E1: LTC (60.0+0.60s)" [3494, 3534, 3641, 3605]
  line "E1: VLTC (2m24s+1.12s)" [3542, 3586, 3648, 3621]
  line "P1: STC (8.0+0.08s)" [3305, 3393, 3422]
  line "P1: LTC (60.0+0.60s)" [3541, 3551, 3576]
  line "P1: VLTC (2m24s+1.12s)" [3579, 3602, 3600]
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
|  |  | P1 | 3600 | 128 | 12 | 50% | 3600 | 100% |
|  |  | E1 | 3621 | 40 | 144 | 50% | 3619 | 87% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3551 | 129 | 12 | 50% | 3551 | 100% |
|  |  | E1 | 3641 | 105 | 20 | 53% | 3625 | 85% |
|  |  | P1 | 3576 | 74 | 40 | 53% | 3561 | 90% |
|  |  | E1 | 3605 | 74 | 40 | 53% | 3588 | 90% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3502 | 55 | 80 | 54% | 3467 | 76% |
|  |  | P1 | 3422 | 49 | 104 | 51% | 3411 | 70% |
|  |  | E1 | 3399 | 26 | 364 | 48% | 3414 | 76% |
|  |  | P1 | 3420 | 77 | 40 | 51% | 3413 | 78% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3586 | 30 | 248 | 51% | 3578 | 88% |
|  |  | P1 | 3602 | 40 | 140 | 51% | 3592 | 91% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3534 | 28 | 304 | 51% | 3529 | 79% |
|  |  | P1 | 3551 | 37 | 168 | 49% | 3560 | 85% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3393 | 33 | 228 | 51% | 3384 | 69% |
|  |  | E1 | 3286 | 27 | 350 | 49% | 3290 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3538 | 28 | 282 | 51% | 3529 | 87% |
|  |  | P1 | 3579 | 38 | 154 | 51% | 3572 | 88% |
|  |  | E1 | 3542 | 32 | 220 | 49% | 3549 | 86% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3492 | 30 | 260 | 49% | 3497 | 80% |
|  |  | P1 | 3541 | 35 | 200 | 52% | 3529 | 78% |
|  |  | E1 | 3494 | 30 | 268 | 50% | 3497 | 79% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3295 | 32 | 248 | 50% | 3298 | 71% |
|  |  | P1 | 3305 | 32 | 246 | 50% | 3305 | 71% |
|  |  | E1 | 3214 | 26 | 380 | 47% | 3235 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3471 | 12 | 1674 | 50% | 3474 | 82% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3420 | 12 | 1616 | 50% | 3417 | 76% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3189 | 12 | 1708 | 49% | 3198 | 63% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3452 | 17 | 800 | 50% | 3449 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3416 | 17 | 828 | 49% | 3418 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3174 | 18 | 872 | 52% | 3133 | 58% |