# Engine: Sapling

Author: Timothy Jones

Home: https://github.com/Timmoth/Sapling

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3011<sub>(+19) | 3264<sub>(+1) | 3353<sub>(+14) |  |
| 2.0.0 | 2026-10-21 | 2992 | 3263 | 3339 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3071<sub>(+46) | 3295<sub>(-14) | 3371<sub>(+20) |  |
| 2.0.0 | 2026-10-21 | 3025 | 3309 | 3351 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-10-21 | 3025 | 3309 | 3351 |  |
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

Generated: 2026-12-06 09:51:01

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0.0", "2.1.0"]
  y-axis "Elo Rating" 2900 --> 3400
  line "E1: STC (8.0+0.08s)" [2992, 3011]
  line "E1: LTC (60.0+0.60s)" [3263, 3264]
  line "E1: VLTC (2m24s+1.12s)" [3339, 3353]
  line "P1: STC (8.0+0.08s)" [3025, 3071]
  line "P1: LTC (60.0+0.60s)" [3309, 3295]
  line "P1: VLTC (2m24s+1.12s)" [3351, 3371]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3371 | 38 | 172 | 49% | 3375 | 74% |
|  |  | E1 | 3353 | 26 | 356 | 50% | 3353 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3295 | 26 | 372 | 53% | 3278 | 64% |
|  |  | E1 | 3264 | 25 | 426 | 49% | 3268 | 66% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3011 | 29 | 348 | 51% | 3005 | 47% |
|  |  | P1 | 3071 | 33 | 254 | 50% | 3071 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3351 | 38 | 258 | 67% | 2726 | 48% |
|  |  | E1 | 3339 | 29 | 380 | 61% | 2989 | 54% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3309 | 37 | 258 | 67% | 2718 | 51% |
|  |  | E1 | 3263 | 26 | 464 | 60% | 2988 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3025 | 37 | 268 | 65% | 2542 | 41% |
|  |  | E1 | 2992 | 30 | 360 | 56% | 2755 | 43% |