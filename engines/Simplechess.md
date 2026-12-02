# Engine: Simplechess

Author: Sam Moore

Home: https://github.com/LinkLikesLattes/SimpleChess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3208<sub>(+80) | 3474<sub>(+83) | 3513<sub>(+35) |  |
| 3.6.0 | 2026-10-19 | 3128 | 3391 | 3478 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3240<sub>(+65) | 3424<sub>(+23) | 3468<sub>(+12) |  |
| 3.6.0 | 2026-10-19 | 3175 | 3401 | 3456 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.6.0 | 2026-10-19 | 3175 | 3401 | 3456 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Simplechess+<version>&body=###%20Engine%20name%0ASimplechess%0A%0A###%20Version%0A3.7.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:43:33

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.6.0", "3.7.0"]
  y-axis "Elo Rating" 3100 --> 3600
  line "E1: STC (8.0+0.08s)" [3128, 3208]
  line "E1: LTC (60.0+0.60s)" [3391, 3474]
  line "E1: VLTC (2m24s+1.12s)" [3478, 3513]
  line "P1: STC (8.0+0.08s)" [3175, 3240]
  line "P1: LTC (60.0+0.60s)" [3401, 3424]
  line "P1: VLTC (2m24s+1.12s)" [3456, 3468]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3513 | 34 | 216 | 50% | 3510 | 74% |
|  |  | P1 | 3468 | 43 | 132 | 50% | 3472 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3474 | 28 | 332 | 50% | 3471 | 67% |
|  |  | P1 | 3424 | 34 | 216 | 48% | 3441 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3240 | 33 | 246 | 48% | 3252 | 64% |
|  |  | E1 | 3208 | 26 | 420 | 51% | 3200 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3456 | 37 | 192 | 59% | 3351 | 69% |
|  |  | E1 | 3478 | 30 | 298 | 54% | 3402 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3401 | 36 | 216 | 56% | 3276 | 63% |
|  |  | E1 | 3391 | 27 | 398 | 52% | 3330 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3175 | 35 | 264 | 56% | 2986 | 44% |
|  |  | E1 | 3128 | 30 | 364 | 56% | 2954 | 43% |