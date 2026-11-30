# Engine: Igel

Author: Volodymyr Shcherbyna

Home: https://github.com/vshcherbyna/igel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.9.0 | 2026-11-29 | 3502<sub>(+167) | 3641<sub>(+55) | 3648<sub>(+11) |  |
| 3.8.0 | 2026-10-18 | 3335<sub>(+71) | 3586<sub>(+42) | 3637<sub>(+43) |  |
| 3.7.0 | 2026-08-27 | 3264 | 3544 | 3594 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.8.0 | 2026-10-18 | 3395<sub>(+90) | 3552<sub>(+11) | 3603<sub>(+23) |  |
| 3.7.0 | 2026-08-27 | 3305 | 3541 | 3580 |  |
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

Generated: 2026-11-30 05:39:14

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.7.0", "3.8.0", "3.9.0"]
  y-axis "Elo Rating" 3200 --> 3700
  line "E1: STC (8.0+0.08s)" [3264, 3335, 3502]
  line "E1: LTC (60.0+0.60s)" [3544, 3586, 3641]
  line "E1: VLTC (2m24s+1.12s)" [3594, 3637, 3648]
  line "P1: STC (8.0+0.08s)" [3305, 3395]
  line "P1: LTC (60.0+0.60s)" [3541, 3552]
  line "P1: VLTC (2m24s+1.12s)" [3580, 3603]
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
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3551 | 129 | 12 | 50% | 3551 | 100% |
|  |  | E1 | 3641 | 105 | 20 | 53% | 3625 | 85% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3420 | 77 | 40 | 51% | 3413 | 78% |
|  |  | E1 | 3502 | 64 | 60 | 56% | 3456 | 75% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3603 | 40 | 140 | 51% | 3594 | 91% |
|  |  | E1 | 3637 | 30 | 248 | 51% | 3629 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3552 | 37 | 168 | 49% | 3561 | 85% |
|  |  | E1 | 3586 | 28 | 296 | 51% | 3580 | 79% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3395 | 35 | 208 | 51% | 3383 | 70% |
|  |  | E1 | 3335 | 27 | 342 | 49% | 3340 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3538 | 28 | 282 | 51% | 3529 | 87% |
|  |  | P1 | 3580 | 38 | 154 | 51% | 3573 | 88% |
|  |  | E1 | 3594 | 32 | 220 | 49% | 3600 | 86% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3541 | 35 | 200 | 52% | 3529 | 78% |
|  |  | E1 | 3544 | 30 | 268 | 50% | 3546 | 79% |
|  |  | T1 | 3492 | 30 | 260 | 49% | 3497 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3305 | 32 | 246 | 50% | 3305 | 71% |
|  |  | E1 | 3264 | 26 | 376 | 47% | 3286 | 65% |
|  |  | T1 | 3295 | 32 | 248 | 50% | 3298 | 71% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3471 | 12 | 1674 | 50% | 3474 | 82% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3420 | 12 | 1616 | 50% | 3417 | 76% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3189 | 12 | 1708 | 49% | 3198 | 63% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3452 | 17 | 800 | 50% | 3449 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3416 | 17 | 828 | 49% | 3418 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3174 | 18 | 872 | 52% | 3133 | 58% |