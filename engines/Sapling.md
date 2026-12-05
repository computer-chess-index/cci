# Engine: Sapling

Author: Timothy Jones

Home: https://github.com/Timmoth/Sapling

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3012<sub>(+18) | 3264<sub>(-2) | 3353<sub>(+14) |  |
| 2.0.0 | 2026-10-21 | 2994 | 3266 | 3339 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3081<sub>(+52) | 3295<sub>(-18) | 3374<sub>(+17) |  |
| 2.0.0 | 2026-10-21 | 3029 | 3313 | 3357 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-10-21 | 3029 | 3313 | 3357 |  |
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

Generated: 2026-12-05 05:43:19

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0.0", "2.1.0"]
  y-axis "Elo Rating" 2900 --> 3400
  line "E1: STC (8.0+0.08s)" [2994, 3012]
  line "E1: LTC (60.0+0.60s)" [3266, 3264]
  line "E1: VLTC (2m24s+1.12s)" [3339, 3353]
  line "P1: STC (8.0+0.08s)" [3029, 3081]
  line "P1: LTC (60.0+0.60s)" [3313, 3295]
  line "P1: VLTC (2m24s+1.12s)" [3357, 3374]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3374 | 38 | 168 | 49% | 3380 | 74% |
|  |  | E1 | 3353 | 27 | 352 | 50% | 3355 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3295 | 27 | 348 | 52% | 3282 | 63% |
|  |  | E1 | 3264 | 25 | 410 | 49% | 3271 | 66% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3081 | 33 | 242 | 51% | 3077 | 58% |
|  |  | E1 | 3012 | 29 | 348 | 51% | 3006 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3339 | 29 | 372 | 61% | 2984 | 53% |
|  |  | P1 | 3357 | 38 | 258 | 67% | 2731 | 48% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3266 | 26 | 464 | 60% | 2989 | 54% |
|  |  | P1 | 3313 | 37 | 254 | 67% | 2714 | 50% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2994 | 31 | 352 | 57% | 2753 | 43% |
|  |  | P1 | 3029 | 38 | 264 | 65% | 2539 | 41% |