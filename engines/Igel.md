# Engine: Igel

Author: Volodymyr Shcherbyna

Home: https://github.com/vshcherbyna/igel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.9.0 | 2026-11-29 | 3448<sub>(-54) | 3652<sub>(+11) | 3668<sub>(+20) |  |
| 3.9.0 | 2026-11-29 | 3502<sub>(+169) | 3641<sub>(+59) | 3648<sub>(+15) |  |
| 3.8.0 | 2026-10-18 | 3333<sub>(+71) | 3582<sub>(+41) | 3633<sub>(+43) |  |
| 3.7.0 | 2026-08-27 | 3262 | 3541 | 3590 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.9.0 | 2026-11-29 | 3416<sub>(+27) | 3544<sub>(-2) | 3598<sub>(-1) |  |
| 3.8.0 | 2026-10-18 | 3389<sub>(+88) | 3546<sub>(+9) | 3599<sub>(+24) |  |
| 3.7.0 | 2026-08-27 | 3301 | 3537 | 3575 |  |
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

Generated: 2026-12-03 05:39:51

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.7.0", "3.8.0", "3.9.0", "3.9.0"]
  y-axis "Elo Rating" 3200 --> 3700
  line "E1: STC (8.0+0.08s)" [3262, 3333, 3448, 3502]
  line "E1: LTC (60.0+0.60s)" [3541, 3582, 3652, 3641]
  line "E1: VLTC (2m24s+1.12s)" [3590, 3633, 3668, 3648]
  line "P1: STC (8.0+0.08s)" [3301, 3389, 3416]
  line "P1: LTC (60.0+0.60s)" [3537, 3546, 3544]
  line "P1: VLTC (2m24s+1.12s)" [3575, 3599, 3598]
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
| 3.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3668 | 41 | 136 | 50% | 3665 | 88% |
|  |  | E1 | 3648 | 98 | 24 | 48% | 3664 | 79% |
|  |  | P1 | 3598 | 128 | 12 | 50% | 3598 | 100% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3551 | 129 | 12 | 50% | 3551 | 100% |
|  |  | E1 | 3641 | 105 | 20 | 53% | 3625 | 85% |
|  |  | P1 | 3544 | 112 | 16 | 50% | 3544 | 100% |
|  |  | E1 | 3652 | 74 | 40 | 53% | 3636 | 90% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3420 | 77 | 40 | 51% | 3413 | 78% |
|  |  | E1 | 3502 | 55 | 80 | 54% | 3467 | 76% |
|  |  | P1 | 3416 | 73 | 44 | 51% | 3409 | 80% |
|  |  | E1 | 3448 | 27 | 328 | 48% | 3463 | 76% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3599 | 40 | 140 | 51% | 3590 | 91% |
|  |  | E1 | 3633 | 30 | 248 | 51% | 3625 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3546 | 37 | 168 | 49% | 3556 | 85% |
|  |  | E1 | 3582 | 28 | 300 | 51% | 3576 | 79% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3389 | 34 | 212 | 51% | 3380 | 70% |
|  |  | E1 | 3333 | 27 | 346 | 49% | 3336 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3538 | 28 | 282 | 51% | 3529 | 87% |
|  |  | P1 | 3575 | 38 | 154 | 51% | 3568 | 88% |
|  |  | E1 | 3590 | 32 | 220 | 49% | 3596 | 86% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3537 | 35 | 200 | 52% | 3524 | 78% |
|  |  | E1 | 3541 | 30 | 268 | 50% | 3542 | 79% |
|  |  | T1 | 3492 | 30 | 260 | 49% | 3497 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3301 | 32 | 246 | 50% | 3301 | 71% |
|  |  | E1 | 3262 | 26 | 380 | 47% | 3282 | 65% |
|  |  | T1 | 3295 | 32 | 248 | 50% | 3298 | 71% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3471 | 12 | 1674 | 50% | 3474 | 82% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3420 | 12 | 1616 | 50% | 3417 | 76% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3189 | 12 | 1708 | 49% | 3198 | 63% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3452 | 17 | 800 | 50% | 3449 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3416 | 17 | 828 | 49% | 3418 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3174 | 18 | 872 | 52% | 3133 | 58% |