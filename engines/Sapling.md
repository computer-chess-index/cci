# Engine: Sapling

Author: Timothy Jones

Home: https://github.com/Timmoth/Sapling

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3058<sub>(+19) | 3309<sub>(-3) | 3399<sub>(+15) |  |
| 2.0.0 | 2026-10-21 | 3039 | 3312 | 3384 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3079<sub>(+54) | 3291<sub>(-19) | 3371<sub>(+18) |  |
| 2.0.0 | 2026-10-21 | 3025 | 3310 | 3353 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-10-21 | 3025 | 3310 | 3353 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Sapling+<version>&body=###%20Engine%20name%0ASapling%0A%0A###%20Version%0A2.1.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-03 05:44:00

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0.0", "2.1.0"]
  y-axis "Elo Rating" 3000 --> 3400
  line "E1: STC (8.0+0.08s)" [3039, 3058]
  line "E1: LTC (60.0+0.60s)" [3312, 3309]
  line "E1: VLTC (2m24s+1.12s)" [3384, 3399]
  line "P1: STC (8.0+0.08s)" [3025, 3079]
  line "P1: LTC (60.0+0.60s)" [3310, 3291]
  line "P1: VLTC (2m24s+1.12s)" [3353, 3371]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3371 | 38 | 168 | 49% | 3378 | 74% |
|  |  | E1 | 3399 | 27 | 340 | 50% | 3401 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3309 | 25 | 406 | 49% | 3317 | 66% |
|  |  | P1 | 3291 | 28 | 332 | 52% | 3276 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3058 | 29 | 340 | 51% | 3051 | 47% |
|  |  | P1 | 3079 | 34 | 234 | 51% | 3073 | 59% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3353 | 38 | 258 | 67% | 2728 | 48% |
|  |  | E1 | 3384 | 29 | 372 | 61% | 3027 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3310 | 38 | 246 | 67% | 2692 | 49% |
|  |  | E1 | 3312 | 26 | 464 | 60% | 3033 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3025 | 40 | 244 | 66% | 2496 | 41% |
|  |  | E1 | 3039 | 31 | 352 | 57% | 2796 | 43% |