# Engine: Simplechess

Author: Sam Moore

Home: https://github.com/LinkLikesLattes/SimpleChess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3205<sub>(+81) | 3471<sub>(+82) | 3511<sub>(+37) |  |
| 3.6.0 | 2026-10-19 | 3124 | 3389 | 3474 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3241<sub>(+62) | 3428<sub>(+25) | 3470<sub>(+13) |  |
| 3.6.0 | 2026-10-19 | 3179 | 3403 | 3457 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.6.0 | 2026-10-19 | 3179 | 3403 | 3457 |  |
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

Generated: 2026-12-04 05:43:39

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.6.0", "3.7.0"]
  y-axis "Elo Rating" 3100 --> 3600
  line "E1: STC (8.0+0.08s)" [3124, 3205]
  line "E1: LTC (60.0+0.60s)" [3389, 3471]
  line "E1: VLTC (2m24s+1.12s)" [3474, 3511]
  line "P1: STC (8.0+0.08s)" [3179, 3241]
  line "P1: LTC (60.0+0.60s)" [3403, 3428]
  line "P1: VLTC (2m24s+1.12s)" [3457, 3470]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3470 | 43 | 132 | 50% | 3474 | 72% |
|  |  | E1 | 3511 | 33 | 228 | 50% | 3507 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3428 | 33 | 224 | 48% | 3443 | 73% |
|  |  | E1 | 3471 | 27 | 340 | 50% | 3468 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3205 | 25 | 428 | 51% | 3195 | 57% |
|  |  | P1 | 3241 | 33 | 246 | 48% | 3255 | 64% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3457 | 37 | 196 | 58% | 3355 | 69% |
|  |  | E1 | 3474 | 30 | 298 | 54% | 3399 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3403 | 36 | 216 | 56% | 3279 | 63% |
|  |  | E1 | 3389 | 27 | 398 | 52% | 3328 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3179 | 35 | 268 | 56% | 2992 | 44% |
|  |  | E1 | 3124 | 30 | 364 | 56% | 2951 | 43% |