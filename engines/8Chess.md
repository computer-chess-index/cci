# Engine: 8Chess

Author: Hemesh Kasukurthy

Home: https://github.com/EightChess-Team/8chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3424<sub>(+3) | 3610<sub>(-3) | 3641<sub>(-3) |  |
| 1.0.10 | 2026-10-24 | 3421 | 3613 | 3644 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3503<sub>(-23) | 3636<sub>(-47) | 3657<sub>(-15) |  |
| 1.0.10 | 2026-10-24 | 3526 | 3683 | 3672 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.10 | 2026-10-24 | 3526 | 3683 | 3672 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+8Chess+<version>&body=###%20Engine%20name%0A8Chess%0A%0A###%20Version%0A2" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 05:35:30

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.10", "2"]
  y-axis "Elo Rating" 3400 --> 3700
  line "E1: STC (8.0+0.08s)" [3421, 3424]
  line "E1: LTC (60.0+0.60s)" [3613, 3610]
  line "E1: VLTC (2m24s+1.12s)" [3644, 3641]
  line "P1: STC (8.0+0.08s)" [3526, 3503]
  line "P1: LTC (60.0+0.60s)" [3683, 3636]
  line "P1: VLTC (2m24s+1.12s)" [3672, 3657]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3657 | 48 | 116 | 62% | 3463 | 76% |
|  |  | E1 | 3641 | 27 | 350 | 56% | 3538 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3610 | 36 | 210 | 60% | 3461 | 70% |
|  |  | P1 | 3636 | 46 | 130 | 64% | 3451 | 71% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3424 | 32 | 262 | 52% | 3355 | 66% |
|  |  | P1 | 3503 | 50 | 120 | 63% | 3274 | 61% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.10 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3672 | 65 | 52 | 51% | 3665 | 90% |
|  |  | E1 | 3644 | 28 | 284 | 51% | 3641 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3683 | 56 | 72 | 51% | 3676 | 88% |
|  |  | E1 | 3613 | 37 | 168 | 49% | 3617 | 89% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3526 | 50 | 100 | 53% | 3509 | 73% |
|  |  | E1 | 3421 | 31 | 256 | 49% | 3426 | 77% |