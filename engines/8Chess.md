# Engine: 8Chess

Author: Hemesh Kasukurthy

Home: https://github.com/EightChess-Team/8chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3422<sub>(+8) | 3609<sub>(-4) | 3641<sub>(-1) |  |
| 1.0.10 | 2026-10-24 | 3414 | 3613 | 3642 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3497<sub>(-25) | 3633<sub>(-48) | 3653<sub>(-16) |  |
| 1.0.10 | 2026-10-24 | 3522 | 3681 | 3669 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.10 | 2026-10-24 | 3522 | 3681 | 3669 |  |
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

Generated: 2026-12-05 08:10:24

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.10", "2"]
  y-axis "Elo Rating" 3400 --> 3700
  line "E1: STC (8.0+0.08s)" [3414, 3422]
  line "E1: LTC (60.0+0.60s)" [3613, 3609]
  line "E1: VLTC (2m24s+1.12s)" [3642, 3641]
  line "P1: STC (8.0+0.08s)" [3522, 3497]
  line "P1: LTC (60.0+0.60s)" [3681, 3633]
  line "P1: VLTC (2m24s+1.12s)" [3669, 3653]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3653 | 50 | 108 | 63% | 3445 | 74% |
|  |  | E1 | 3641 | 27 | 350 | 56% | 3538 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3633 | 46 | 130 | 64% | 3447 | 71% |
|  |  | E1 | 3609 | 36 | 210 | 60% | 3460 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3497 | 51 | 116 | 63% | 3263 | 60% |
|  |  | E1 | 3422 | 33 | 250 | 52% | 3351 | 66% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.10 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3669 | 65 | 52 | 51% | 3664 | 90% |
|  |  | E1 | 3642 | 29 | 272 | 50% | 3640 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3681 | 56 | 72 | 51% | 3676 | 88% |
|  |  | E1 | 3613 | 37 | 164 | 49% | 3617 | 90% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3522 | 50 | 100 | 53% | 3505 | 73% |
|  |  | E1 | 3414 | 32 | 242 | 48% | 3425 | 78% |