# Engine: 8Chess

Author: Hemesh Kasukurthy

Home: https://github.com/EightChess-Team/8chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3468<sub>(+5) | 3657<sub>(-3) | 3688<sub>(-2) |  |
| 1.0.10 | 2026-10-24 | 3463 | 3660 | 3690 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3492<sub>(-26) | 3629<sub>(-43) | 3650<sub>(-17) |  |
| 1.0.10 | 2026-10-24 | 3518 | 3672 | 3667 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.10 | 2026-10-24 | 3518 | 3672 | 3667 |  |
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

Generated: 2026-12-04 05:35:13

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.10", "2"]
  y-axis "Elo Rating" 3400 --> 3700
  line "E1: STC (8.0+0.08s)" [3463, 3468]
  line "E1: LTC (60.0+0.60s)" [3660, 3657]
  line "E1: VLTC (2m24s+1.12s)" [3690, 3688]
  line "P1: STC (8.0+0.08s)" [3518, 3492]
  line "P1: LTC (60.0+0.60s)" [3672, 3629]
  line "P1: VLTC (2m24s+1.12s)" [3667, 3650]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3650 | 50 | 108 | 63% | 3441 | 74% |
|  |  | E1 | 3688 | 27 | 350 | 56% | 3586 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3629 | 46 | 130 | 64% | 3444 | 71% |
|  |  | E1 | 3657 | 36 | 210 | 60% | 3507 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3492 | 52 | 112 | 63% | 3251 | 59% |
|  |  | E1 | 3468 | 34 | 234 | 52% | 3393 | 67% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.10 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3667 | 71 | 44 | 51% | 3660 | 89% |
|  |  | E1 | 3690 | 29 | 260 | 50% | 3688 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3672 | 57 | 68 | 50% | 3672 | 88% |
|  |  | E1 | 3660 | 37 | 164 | 49% | 3664 | 90% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3518 | 50 | 100 | 53% | 3501 | 73% |
|  |  | E1 | 3463 | 32 | 238 | 49% | 3472 | 78% |