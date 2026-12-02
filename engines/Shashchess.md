# Engine: Shashchess

Author: Andrea Manzo

Home: https://github.com/amchess/ShashChess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 42.1 | 2026-11-08 | 3580<sub>(+11) | 3694<sub>(-12) | 3708<sub>(-6) |  |
| 42 | 2026-11-05 | 3569<sub>(+29) | 3706<sub>(+25) | 3714<sub>(+10) |  |
| 41.2 | 2026-03-31 | 3540 | 3681 | 3704 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 42.1 | 2026-11-08 | 3569<sub>(-45) | 3691<sub>(+58) | 3698<sub>(+8) |  |
| 42 | 2026-11-05 | 3614<sub>(+99) | 3633<sub>(+16) | 3690<sub>(+34) |  |
| 41.2 | 2026-03-31 | 3515 | 3617 | 3656 |  |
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

Generated: 2026-12-02 05:43:30

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["41.2", "42", "42.1"]
  y-axis "Elo Rating" 3500 --> 3800
  line "E1: STC (8.0+0.08s)" [3540, 3569, 3580]
  line "E1: LTC (60.0+0.60s)" [3681, 3706, 3694]
  line "E1: VLTC (2m24s+1.12s)" [3704, 3714, 3708]
  line "P1: STC (8.0+0.08s)" [3515, 3614, 3569]
  line "P1: LTC (60.0+0.60s)" [3617, 3633, 3691]
  line "P1: VLTC (2m24s+1.12s)" [3656, 3690, 3698]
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
| 42.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3698 | 50 | 88 | 52% | 3683 | 93% |
|  |  | E1 | 3708 | 24 | 410 | 53% | 3688 | 89% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3691 | 44 | 116 | 53% | 3672 | 90% |
|  |  | E1 | 3694 | 22 | 440 | 51% | 3688 | 95% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3569 | 43 | 124 | 49% | 3573 | 84% |
|  |  | E1 | 3580 | 28 | 300 | 52% | 3565 | 80% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 42 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3714 | 41 | 140 | 54% | 3688 | 85% |
|  |  | P1 | 3690 | 58 | 64 | 52% | 3675 | 95% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3706 | 38 | 152 | 53% | 3686 | 91% |
|  |  | P1 | 3633 | 64 | 52 | 51% | 3626 | 98% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3614 | 44 | 116 | 47% | 3633 | 87% |
|  |  | E1 | 3569 | 34 | 204 | 50% | 3572 | 82% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 41.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3621 | 32 | 228 | 55% | 3586 | 86% |
|  |  | P1 | 3656 | 42 | 158 | 64% | 3421 | 70% |
|  |  | E1 | 3704 | 32 | 252 | 60% | 3571 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3617 | 32 | 274 | 64% | 3308 | 71% |
|  |  | E1 | 3681 | 30 | 280 | 58% | 3519 | 79% |
|  |  | T1 | 3605 | 30 | 244 | 52% | 3587 | 90% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3515 | 33 | 212 | 48% | 3525 | 82% |
|  |  | E1 | 3540 | 28 | 316 | 47% | 3557 | 76% |
|  |  | T1 | 3514 | 19 | 626 | 51% | 3509 | 83% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 41 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3611 | 34 | 198 | 56% | 3565 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3602 | 39 | 156 | 54% | 3567 | 87% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3522 | 26 | 358 | 51% | 3509 | 78% |