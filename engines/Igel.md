# Engine: Igel

Author: Volodymyr Shcherbyna

Home: https://github.com/vshcherbyna/igel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.9.0 | 2026-11-29 | 3447<sub>(-55) | 3652<sub>(+11) | 3667<sub>(+19) |  |
| 3.9.0 | 2026-11-29 | 3502<sub>(+170) | 3641<sub>(+59) | 3648<sub>(+15) |  |
| 3.8.0 | 2026-10-18 | 3332<sub>(+72) | 3582<sub>(+41) | 3633<sub>(+43) |  |
| 3.7.0 | 2026-08-27 | 3260 | 3541 | 3590 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.9.0 | 2026-11-29 | 3399<sub>(+12) | 3545<sub>(-3) | 3598<sub>(-1) |  |
| 3.8.0 | 2026-10-18 | 3387<sub>(+85) | 3548<sub>(+11) | 3599<sub>(+23) |  |
| 3.7.0 | 2026-08-27 | 3302 | 3537 | 3576 |  |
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

Generated: 2026-12-04 05:39:24

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.7.0", "3.8.0", "3.9.0", "3.9.0"]
  y-axis "Elo Rating" 3200 --> 3700
  line "E1: STC (8.0+0.08s)" [3260, 3332, 3447, 3502]
  line "E1: LTC (60.0+0.60s)" [3541, 3582, 3652, 3641]
  line "E1: VLTC (2m24s+1.12s)" [3590, 3633, 3667, 3648]
  line "P1: STC (8.0+0.08s)" [3302, 3387, 3399]
  line "P1: LTC (60.0+0.60s)" [3537, 3548, 3545]
  line "P1: VLTC (2m24s+1.12s)" [3576, 3599, 3598]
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
| 3.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3667 | 40 | 140 | 50% | 3665 | 88% |
|  |  | E1 | 3648 | 98 | 24 | 48% | 3664 | 79% |
|  |  | P1 | 3598 | 128 | 12 | 50% | 3598 | 100% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3652 | 74 | 40 | 53% | 3636 | 90% |
|  |  | P1 | 3551 | 129 | 12 | 50% | 3551 | 100% |
|  |  | E1 | 3641 | 105 | 20 | 53% | 3625 | 85% |
|  |  | P1 | 3545 | 112 | 16 | 50% | 3545 | 100% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3420 | 77 | 40 | 51% | 3413 | 78% |
|  |  | E1 | 3502 | 55 | 80 | 54% | 3467 | 76% |
|  |  | P1 | 3399 | 68 | 52 | 49% | 3409 | 75% |
|  |  | E1 | 3447 | 26 | 360 | 48% | 3461 | 76% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3599 | 40 | 140 | 51% | 3590 | 91% |
|  |  | E1 | 3633 | 30 | 248 | 51% | 3625 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3548 | 37 | 168 | 49% | 3557 | 85% |
|  |  | E1 | 3582 | 28 | 304 | 51% | 3576 | 79% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3387 | 34 | 220 | 50% | 3382 | 69% |
|  |  | E1 | 3332 | 27 | 350 | 49% | 3336 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3538 | 28 | 282 | 51% | 3529 | 87% |
|  |  | P1 | 3576 | 38 | 154 | 51% | 3568 | 88% |
|  |  | E1 | 3590 | 32 | 220 | 49% | 3596 | 86% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3537 | 35 | 200 | 52% | 3525 | 78% |
|  |  | E1 | 3541 | 30 | 268 | 50% | 3542 | 79% |
|  |  | T1 | 3492 | 30 | 260 | 49% | 3497 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3302 | 32 | 246 | 50% | 3302 | 71% |
|  |  | E1 | 3260 | 26 | 380 | 47% | 3282 | 65% |
|  |  | T1 | 3295 | 32 | 248 | 50% | 3298 | 71% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3471 | 12 | 1674 | 50% | 3474 | 82% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3420 | 12 | 1616 | 50% | 3417 | 76% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3189 | 12 | 1708 | 49% | 3198 | 63% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3452 | 17 | 800 | 50% | 3449 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3416 | 17 | 828 | 49% | 3418 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3174 | 18 | 872 | 52% | 3133 | 58% |