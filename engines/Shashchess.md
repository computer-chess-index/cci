# Engine: Shashchess

Author: Andrea Manzo

Home: https://github.com/amchess/ShashChess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 42.1 | 2026-11-08 | 3528<sub>(+9) | 3641<sub>(-12) | 3656<sub>(-7) |  |
| 42 | 2026-11-05 | 3519<sub>(+31) | 3653<sub>(+24) | 3663<sub>(+10) |  |
| 41.2 | 2026-03-31 | 3488 | 3629 | 3653 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 42.1 | 2026-11-08 | 3569<sub>(-45) | 3690<sub>(+57) | 3702<sub>(+12) |  |
| 42 | 2026-11-05 | 3614<sub>(+99) | 3633<sub>(+18) | 3690<sub>(+34) |  |
| 41.2 | 2026-03-31 | 3515 | 3615 | 3656 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 41.2 | 2026-03-31 | 3514<sub>(-8) | 3605<sub>(+3) | 3621<sub>(+10) |  |
| 41 | 2026-03-05 | 3522 | 3602 | 3611 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Shashchess+<version>&body=###%20Engine%20name%0AShashchess%0A%0A###%20Version%0A41.2" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:54:18

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["41.2", "42", "42.1"]
  y-axis "Elo Rating" 3400 --> 3800
  line "E1: STC (8.0+0.08s)" [3488, 3519, 3528]
  line "E1: LTC (60.0+0.60s)" [3629, 3653, 3641]
  line "E1: VLTC (2m24s+1.12s)" [3653, 3663, 3656]
  line "P1: STC (8.0+0.08s)" [3515, 3614, 3569]
  line "P1: LTC (60.0+0.60s)" [3615, 3633, 3690]
  line "P1: VLTC (2m24s+1.12s)" [3656, 3690, 3702]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["41", "41.2"]
  y-axis "Elo Rating" 3500 --> 3700
  line "T1: STC (8.0+0.08s)" [3522, 3514]
  line "T1: LTC (60.0+0.60s)" [3602, 3605]
  line "T1: VLTC (2m24s+1.12s)" [3611, 3621]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 42.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3702 | 48 | 96 | 53% | 3681 | 92% |
|  |  | E1 | 3656 | 23 | 422 | 53% | 3636 | 89% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3690 | 43 | 120 | 53% | 3672 | 90% |
|  |  | E1 | 3641 | 22 | 464 | 51% | 3637 | 94% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3569 | 43 | 124 | 49% | 3573 | 84% |
|  |  | E1 | 3528 | 28 | 300 | 52% | 3513 | 80% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 42 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3690 | 58 | 64 | 52% | 3675 | 95% |
|  |  | E1 | 3663 | 41 | 140 | 54% | 3636 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3633 | 64 | 52 | 51% | 3626 | 98% |
|  |  | E1 | 3653 | 38 | 152 | 53% | 3634 | 91% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3614 | 44 | 116 | 47% | 3633 | 87% |
|  |  | E1 | 3519 | 33 | 216 | 50% | 3519 | 82% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 41.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3656 | 42 | 158 | 64% | 3421 | 70% |
|  |  | E1 | 3653 | 32 | 252 | 60% | 3518 | 79% |
|  |  | T1 | 3621 | 32 | 228 | 55% | 3586 | 86% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3629 | 30 | 280 | 58% | 3468 | 79% |
|  |  | T1 | 3605 | 30 | 244 | 52% | 3587 | 90% |
|  |  | P1 | 3615 | 32 | 274 | 64% | 3306 | 71% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3488 | 28 | 316 | 47% | 3506 | 76% |
|  |  | T1 | 3514 | 19 | 626 | 51% | 3509 | 83% |
|  |  | P1 | 3515 | 33 | 212 | 48% | 3524 | 82% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 41 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3611 | 34 | 198 | 56% | 3565 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3602 | 39 | 156 | 54% | 3567 | 87% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3522 | 26 | 358 | 51% | 3509 | 78% |