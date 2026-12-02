# Engine: 8Chess

Author: Hemesh Kasukurthy

Home: https://github.com/EightChess-Team/8chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3472<sub>(0) | 3660<sub>(-3) | 3692<sub>(0) |  |
| 1.0.10 | 2026-10-24 | 3472 | 3663 | 3692 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2 | 2026-11-17 | 3491<sub>(-26) | 3627<sub>(-44) | 3648<sub>(-17) |  |
| 1.0.10 | 2026-10-24 | 3517 | 3671 | 3665 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.10 | 2026-10-24 | 3517 | 3671 | 3665 |  |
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

Generated: 2026-12-02 05:35:15

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.10", "2"]
  y-axis "Elo Rating" 3400 --> 3700
  line "E1: STC (8.0+0.08s)" [3472, 3472]
  line "E1: LTC (60.0+0.60s)" [3663, 3660]
  line "E1: VLTC (2m24s+1.12s)" [3692, 3692]
  line "P1: STC (8.0+0.08s)" [3517, 3491]
  line "P1: LTC (60.0+0.60s)" [3671, 3627]
  line "P1: VLTC (2m24s+1.12s)" [3665, 3648]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3648 | 50 | 108 | 63% | 3440 | 74% |
|  |  | E1 | 3692 | 27 | 350 | 56% | 3588 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3627 | 46 | 130 | 64% | 3441 | 71% |
|  |  | E1 | 3660 | 36 | 210 | 60% | 3511 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3491 | 52 | 112 | 63% | 3249 | 59% |
|  |  | E1 | 3472 | 34 | 234 | 52% | 3395 | 67% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.10 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3665 | 75 | 40 | 51% | 3657 | 88% |
|  |  | E1 | 3692 | 30 | 244 | 50% | 3692 | 91% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3663 | 37 | 160 | 49% | 3668 | 91% |
|  |  | P1 | 3671 | 57 | 68 | 50% | 3669 | 88% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3472 | 36 | 186 | 49% | 3480 | 78% |
|  |  | P1 | 3517 | 50 | 100 | 53% | 3499 | 73% |