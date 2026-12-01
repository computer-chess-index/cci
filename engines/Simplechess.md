# Engine: Simplechess

Author: Sam Moore

Home: https://github.com/LinkLikesLattes/SimpleChess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3209<sub>(+82) | 3475<sub>(+80) | 3515<sub>(+36) |  |
| 3.6.0 | 2026-10-19 | 3127 | 3395 | 3479 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3243<sub>(+64) | 3426<sub>(+20) | 3474<sub>(+15) |  |
| 3.6.0 | 2026-10-19 | 3179 | 3406 | 3459 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.6.0 | 2026-10-19 | 3179 | 3406 | 3459 |  |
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

Generated: 2026-12-01 05:43:29

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.6.0", "3.7.0"]
  y-axis "Elo Rating" 3100 --> 3600
  line "E1: STC (8.0+0.08s)" [3127, 3209]
  line "E1: LTC (60.0+0.60s)" [3395, 3475]
  line "E1: VLTC (2m24s+1.12s)" [3479, 3515]
  line "P1: STC (8.0+0.08s)" [3179, 3243]
  line "P1: LTC (60.0+0.60s)" [3406, 3426]
  line "P1: VLTC (2m24s+1.12s)" [3459, 3474]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3515 | 34 | 212 | 50% | 3511 | 74% |
|  |  | P1 | 3474 | 44 | 128 | 50% | 3475 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3475 | 28 | 328 | 50% | 3472 | 66% |
|  |  | P1 | 3426 | 34 | 216 | 48% | 3444 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3209 | 26 | 412 | 51% | 3200 | 57% |
|  |  | P1 | 3243 | 33 | 246 | 48% | 3255 | 64% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3459 | 38 | 188 | 59% | 3351 | 69% |
|  |  | E1 | 3479 | 30 | 298 | 54% | 3403 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3406 | 36 | 212 | 57% | 3276 | 63% |
|  |  | E1 | 3395 | 27 | 394 | 52% | 3330 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3179 | 36 | 260 | 56% | 2986 | 43% |
|  |  | E1 | 3127 | 30 | 360 | 56% | 2954 | 43% |