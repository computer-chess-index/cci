# Engine: 8Chess

Author: Hemesh Kasukurthy

Home: https://github.com/EightChess-Team/8chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3421<sub>(+3) | 3609<sub>(-2) | 3640<sub>(-2) |  |
| 1.0.10 | 2026-10-24 | 3418 | 3611 | 3642 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3491<sub>(-26) | 3627<sub>(-48) | 3648<sub>(-16) |  |
| 1.0.10 | 2026-10-24 | 3517 | 3675 | 3664 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.10 | 2026-10-24 | 3517 | 3675 | 3664 |  |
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

Generated: 2026-12-06 08:07:37

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.10", "2"]
  y-axis "Elo Rating" 3400 --> 3700
  line "E1: STC (8.0+0.08s)" [3418, 3421]
  line "E1: LTC (60.0+0.60s)" [3611, 3609]
  line "E1: VLTC (2m24s+1.12s)" [3642, 3640]
  line "P1: STC (8.0+0.08s)" [3517, 3491]
  line "P1: LTC (60.0+0.60s)" [3675, 3627]
  line "P1: VLTC (2m24s+1.12s)" [3664, 3648]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3648 | 49 | 112 | 63% | 3448 | 75% |
|  |  | E1 | 3640 | 27 | 350 | 56% | 3537 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3627 | 46 | 130 | 64% | 3441 | 71% |
|  |  | E1 | 3609 | 36 | 210 | 60% | 3459 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3491 | 51 | 116 | 63% | 3258 | 60% |
|  |  | E1 | 3421 | 32 | 258 | 52% | 3352 | 66% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.10 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3664 | 65 | 52 | 51% | 3657 | 90% |
|  |  | E1 | 3642 | 29 | 272 | 50% | 3638 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3675 | 56 | 72 | 51% | 3669 | 88% |
|  |  | E1 | 3611 | 37 | 168 | 49% | 3615 | 89% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3517 | 50 | 100 | 53% | 3499 | 73% |
|  |  | E1 | 3418 | 31 | 250 | 49% | 3425 | 77% |