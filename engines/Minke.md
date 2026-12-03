# Engine: Minke

Author: Eduardo Marinho

Home: https://github.com/enfmarinho/Minke

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.0 | 2026-08-27 | 3349<sub>(+244) | 3557<sub>(+201) | 3617<sub>(+215) |  |
| 6.0.0 | 2026-04-25 | 3105 | 3356 | 3402 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.0 | 2026-08-27 | 3347<sub>(+56) | 3515<sub>(+143) | 3564<sub>(+347) |  |
| 6.0.0 | 2026-04-25 | 3291 | 3372 | 3217 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.0 | 2026-08-27 | 3374<sub>(+210) | 3533<sub>(+153) | 3538<sub>(+102) |  |
| 6.0.0 | 2026-04-25 | 3164<sub>(+23) | 3380<sub>(+52) | 3436<sub>(+39) |  |
| 5.0.0 | 2026-02-13 | 3141<sub>(+60) | 3328<sub>(+43) | 3397<sub>(+89) |  |
| 4.0.0 | 2025-12-29 | 3081<sub>(+95) | 3285<sub>(+65) | 3308<sub>(+52) |  |
| 3.0.0 | 2025-10-20 | 2986 | 3220 | 3256 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Minke+<version>&body=###%20Engine%20name%0AMinke%0A%0A###%20Version%0A7.0.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-03 05:41:24

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.0.0", "7.0.0"]
  y-axis "Elo Rating" 3100 --> 3700
  line "E1: STC (8.0+0.08s)" [3105, 3349]
  line "E1: LTC (60.0+0.60s)" [3356, 3557]
  line "E1: VLTC (2m24s+1.12s)" [3402, 3617]
  line "P1: STC (8.0+0.08s)" [3291, 3347]
  line "P1: LTC (60.0+0.60s)" [3372, 3515]
  line "P1: VLTC (2m24s+1.12s)" [3217, 3564]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.0.0", "4.0.0", "5.0.0", "6.0.0", "7.0.0"]
  y-axis "Elo Rating" 2900 --> 3600
  line "T1: STC (8.0+0.08s)" [2986, 3081, 3141, 3164, 3374]
  line "T1: LTC (60.0+0.60s)" [3220, 3285, 3328, 3380, 3533]
  line "T1: VLTC (2m24s+1.12s)" [3256, 3308, 3397, 3436, 3538]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3538 | 29 | 280 | 50% | 3541 | 87% |
|  |  | P1 | 3564 | 39 | 144 | 50% | 3565 | 92% |
|  |  | E1 | 3617 | 29 | 272 | 50% | 3615 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3533 | 30 | 260 | 51% | 3526 | 80% |
|  |  | P1 | 3515 | 34 | 200 | 48% | 3529 | 89% |
|  |  | E1 | 3557 | 28 | 296 | 49% | 3561 | 85% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3374 | 27 | 350 | 48% | 3387 | 63% |
|  |  | P1 | 3347 | 31 | 248 | 49% | 3355 | 78% |
|  |  | E1 | 3349 | 24 | 446 | 50% | 3352 | 67% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3217 | 101 | 26 | 65% | 3096 | 69% |
|  |  | E1 | 3402 | 78 | 40 | 56% | 3357 | 73% |
|  |  | T1 | 3436 | 23 | 450 | 49% | 3441 | 76% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3372 | 103 | 28 | 68% | 3173 | 57% |
|  |  | E1 | 3356 | 47 | 114 | 51% | 3347 | 74% |
|  |  | T1 | 3380 | 24 | 432 | 50% | 3380 | 71% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3291 | 122 | 16 | 41% | 3353 | 69% |
|  |  | E1 | 3105 | 48 | 120 | 56% | 3040 | 57% |
|  |  | T1 | 3164 | 27 | 382 | 49% | 3174 | 59% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3397 | 24 | 414 | 50% | 3398 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3328 | 26 | 382 | 51% | 3320 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3141 | 25 | 444 | 51% | 3137 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3308 | 30 | 276 | 51% | 3298 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3285 | 31 | 268 | 48% | 3298 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3081 | 33 | 252 | 51% | 3052 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3256 | 37 | 184 | 50% | 3258 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3220 | 32 | 252 | 48% | 3235 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2986 | 34 | 240 | 48% | 2998 | 56% |