# Engine: Simplechess

Author: Sam Moore

Home: https://github.com/LinkLikesLattes/SimpleChess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3160<sub>(+81) | 3425<sub>(+84) | 3464<sub>(+38) |  |
| 3.6.0 | 2026-10-19 | 3079 | 3341 | 3426 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3245<sub>(+66) | 3430<sub>(+24) | 3474<sub>(+13) |  |
| 3.6.0 | 2026-10-19 | 3179 | 3406 | 3461 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.6.0 | 2026-10-19 | 3179 | 3406 | 3461 |  |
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

Generated: 2026-12-05 05:43:32

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.6.0", "3.7.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3079, 3160]
  line "E1: LTC (60.0+0.60s)" [3341, 3425]
  line "E1: VLTC (2m24s+1.12s)" [3426, 3464]
  line "P1: STC (8.0+0.08s)" [3179, 3245]
  line "P1: LTC (60.0+0.60s)" [3406, 3430]
  line "P1: VLTC (2m24s+1.12s)" [3461, 3474]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3474 | 43 | 132 | 50% | 3476 | 72% |
|  |  | E1 | 3464 | 33 | 228 | 50% | 3460 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3430 | 33 | 224 | 48% | 3445 | 73% |
|  |  | E1 | 3425 | 27 | 340 | 50% | 3421 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3245 | 32 | 250 | 49% | 3258 | 64% |
|  |  | E1 | 3160 | 25 | 432 | 51% | 3150 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3426 | 30 | 302 | 54% | 3353 | 64% |
|  |  | P1 | 3461 | 37 | 196 | 58% | 3357 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3341 | 27 | 398 | 52% | 3281 | 54% |
|  |  | P1 | 3406 | 36 | 216 | 56% | 3282 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3179 | 35 | 272 | 56% | 2997 | 44% |
|  |  | E1 | 3079 | 30 | 368 | 56% | 2907 | 43% |