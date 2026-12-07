# Engine: Shashchess

Author: Andrea Manzo

Home: https://github.com/amchess/ShashChess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 42.1 | 2026-11-08 | 3530<sub>(+9) | 3644<sub>(-12) | 3657<sub>(-7) |  |
| 42 | 2026-11-05 | 3521<sub>(+31) | 3656<sub>(+24) | 3664<sub>(+10) |  |
| 41.2 | 2026-03-31 | 3490 | 3632 | 3654 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 42.1 | 2026-11-08 | 3578<sub>(-44) | 3695<sub>(+53) | 3708<sub>(+10) |  |
| 42 | 2026-11-05 | 3622<sub>(+98) | 3642<sub>(+17) | 3698<sub>(+34) |  |
| 41.2 | 2026-03-31 | 3524 | 3625 | 3664 |  |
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

Generated: 2026-12-07 07:19:23

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["41.2", "42", "42.1"]
  y-axis "Elo Rating" 3400 --> 3800
  line "E1: STC (8.0+0.08s)" [3490, 3521, 3530]
  line "E1: LTC (60.0+0.60s)" [3632, 3656, 3644]
  line "E1: VLTC (2m24s+1.12s)" [3654, 3664, 3657]
  line "P1: STC (8.0+0.08s)" [3524, 3622, 3578]
  line "P1: LTC (60.0+0.60s)" [3625, 3642, 3695]
  line "P1: VLTC (2m24s+1.12s)" [3664, 3698, 3708]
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
| 42.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3708 | 47 | 100 | 53% | 3688 | 92% |
|  |  | E1 | 3657 | 23 | 438 | 53% | 3637 | 89% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3695 | 40 | 140 | 52% | 3681 | 91% |
|  |  | E1 | 3644 | 21 | 480 | 51% | 3638 | 94% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3578 | 43 | 124 | 49% | 3583 | 84% |
|  |  | E1 | 3530 | 28 | 304 | 52% | 3515 | 80% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 42 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3698 | 58 | 64 | 52% | 3683 | 95% |
|  |  | E1 | 3664 | 40 | 144 | 54% | 3638 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3642 | 64 | 52 | 51% | 3636 | 98% |
|  |  | E1 | 3656 | 38 | 152 | 53% | 3636 | 91% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3622 | 44 | 116 | 47% | 3642 | 87% |
|  |  | E1 | 3521 | 33 | 216 | 50% | 3522 | 82% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 41.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3654 | 32 | 252 | 60% | 3521 | 79% |
|  |  | T1 | 3621 | 32 | 228 | 55% | 3586 | 86% |
|  |  | P1 | 3664 | 42 | 158 | 64% | 3429 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3605 | 30 | 244 | 52% | 3587 | 90% |
|  |  | P1 | 3625 | 32 | 274 | 64% | 3316 | 71% |
|  |  | E1 | 3632 | 30 | 280 | 58% | 3471 | 79% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3514 | 19 | 626 | 51% | 3509 | 83% |
|  |  | P1 | 3524 | 33 | 212 | 48% | 3533 | 82% |
|  |  | E1 | 3490 | 28 | 316 | 47% | 3507 | 76% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 41 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3611 | 34 | 198 | 56% | 3565 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3602 | 39 | 156 | 54% | 3567 | 87% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3522 | 26 | 358 | 51% | 3509 | 78% |