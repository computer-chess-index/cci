# Engine: 8Chess

Author: Hemesh Kasukurthy

Home: https://github.com/EightChess-Team/8chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3472<sub>(-2) | 3661<sub>(-2) | 3692<sub>(-3) |  |
| 1.0.10 | 2026-10-24 | 3474 | 3663 | 3695 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3494<sub>(-32) | 3630<sub>(-46) | 3652<sub>(-16) |  |
| 1.0.10 | 2026-10-24 | 3526 | 3676 | 3668 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.10 | 2026-10-24 | 3526 | 3676 | 3668 |  |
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

Generated: 2026-12-01 05:35:16

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.10", "2"]
  y-axis "Elo Rating" 3400 --> 3700
  line "E1: STC (8.0+0.08s)" [3474, 3472]
  line "E1: LTC (60.0+0.60s)" [3663, 3661]
  line "E1: VLTC (2m24s+1.12s)" [3695, 3692]
  line "P1: STC (8.0+0.08s)" [3526, 3494]
  line "P1: LTC (60.0+0.60s)" [3676, 3630]
  line "P1: VLTC (2m24s+1.12s)" [3668, 3652]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3652 | 50 | 108 | 63% | 3444 | 74% |
|  |  | E1 | 3692 | 27 | 350 | 56% | 3590 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3630 | 46 | 130 | 64% | 3444 | 71% |
|  |  | E1 | 3661 | 36 | 210 | 60% | 3513 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3494 | 52 | 112 | 63% | 3252 | 59% |
|  |  | E1 | 3472 | 34 | 234 | 52% | 3397 | 67% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.10 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3668 | 79 | 36 | 51% | 3660 | 86% |
|  |  | E1 | 3695 | 31 | 232 | 50% | 3694 | 91% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3676 | 59 | 64 | 50% | 3675 | 88% |
|  |  | E1 | 3663 | 38 | 156 | 49% | 3669 | 90% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3474 | 36 | 186 | 49% | 3480 | 78% |
|  |  | P1 | 3526 | 52 | 92 | 54% | 3501 | 73% |