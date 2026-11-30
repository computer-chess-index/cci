# Engine: 8Chess

Author: Hemesh Kasukurthy

Home: https://github.com/EightChess-Team/8chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3468<sub>(-6) | 3661<sub>(-2) | 3692<sub>(0) |  |
| 1.0.10 | 2026-10-24 | 3474 | 3663 | 3692 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3495<sub>(-29) | 3633<sub>(-46) | 3654<sub>(-17) |  |
| 1.0.10 | 2026-10-24 | 3524 | 3679 | 3671 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.10 | 2026-10-24 | 3524 | 3679 | 3671 |  |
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

Generated: 2026-11-30 05:35:15

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.10", "2"]
  y-axis "Elo Rating" 3400 --> 3700
  line "E1: STC (8.0+0.08s)" [3474, 3468]
  line "E1: LTC (60.0+0.60s)" [3663, 3661]
  line "E1: VLTC (2m24s+1.12s)" [3692, 3692]
  line "P1: STC (8.0+0.08s)" [3524, 3495]
  line "P1: LTC (60.0+0.60s)" [3679, 3633]
  line "P1: VLTC (2m24s+1.12s)" [3671, 3654]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3654 | 50 | 108 | 63% | 3447 | 74% |
|  |  | E1 | 3692 | 27 | 350 | 56% | 3588 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3633 | 46 | 130 | 64% | 3447 | 71% |
|  |  | E1 | 3661 | 36 | 210 | 60% | 3513 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3495 | 52 | 112 | 63% | 3254 | 59% |
|  |  | E1 | 3468 | 34 | 230 | 51% | 3394 | 67% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.10 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3671 | 79 | 36 | 51% | 3663 | 86% |
|  |  | E1 | 3692 | 32 | 216 | 50% | 3694 | 91% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3679 | 59 | 64 | 50% | 3677 | 88% |
|  |  | E1 | 3663 | 38 | 152 | 49% | 3669 | 90% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3524 | 54 | 84 | 54% | 3499 | 74% |
|  |  | E1 | 3474 | 41 | 146 | 49% | 3482 | 77% |