# Engine: Chessenger

Author: Dariusz Domagała

Home: https://github.com/chessengeriadoteu/chessenger

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3140<sub>(+82) | 3464<sub>(+43) | 3542<sub>(+59) |  |
| 3.6 | 2026-11-01 | 3058<sub>(+166) | 3421<sub>(+146) | 3483<sub>(+115) |  |
| 3.1 | 2026-10-21 | 2892<sub>(+72) | 3275<sub>(+5) | 3368<sub>(-6) |  |
| 3.0 | 2026-10-17 | 2820<sub>(+251) | 3270<sub>(+156) | 3374<sub>(+204) |  |
| 2.9.5 | 2026-10-15 | 2569<sub>(+194) | 3114<sub>(+183) | 3170<sub>(+164) |  |
| 1.6 | 2026-10-07 | 2375 | 2931 | 3006 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3175<sub>(+42) | 3475<sub>(+58) | 3534<sub>(+62) |  |
| 3.6 | 2026-11-01 | 3133<sub>(+229) | 3417<sub>(+122) | 3472<sub>(+101) |  |
| 3.1 | 2026-10-21 | 2904<sub>(+12) | 3295<sub>(+43) | 3371<sub>(+16) |  |
| 3.0 | 2026-10-17 | 2892<sub>(+195) | 3252<sub>(+151) | 3355<sub>(+161) |  |
| 2.9.5 | 2026-10-15 | 2697<sub>(+314) | 3101<sub>(+209) | 3194<sub>(+204) |  |
| 1.6 | 2026-10-07 | 2383 | 2892 | 2990 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6 | 2026-10-07 | 2383 | 2892 | 2990 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Chessenger+<version>&body=###%20Engine%20name%0AChessenger%0A%0A###%20Version%0A4.2" target="_blank">Submit new version</a>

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

Generated: 2026-11-30 05:37:22

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.6", "2.9.5", "3.0", "3.1", "3.6", "4.2"]
  y-axis "Elo Rating" 2300 --> 3600
  line "E1: STC (8.0+0.08s)" [2375, 2569, 2820, 2892, 3058, 3140]
  line "E1: LTC (60.0+0.60s)" [2931, 3114, 3270, 3275, 3421, 3464]
  line "E1: VLTC (2m24s+1.12s)" [3006, 3170, 3374, 3368, 3483, 3542]
  line "P1: STC (8.0+0.08s)" [2383, 2697, 2892, 2904, 3133, 3175]
  line "P1: LTC (60.0+0.60s)" [2892, 3101, 3252, 3295, 3417, 3475]
  line "P1: VLTC (2m24s+1.12s)" [2990, 3194, 3355, 3371, 3472, 3534]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3534 | 52 | 88 | 52% | 3524 | 81% |
|  |  | E1 | 3542 | 35 | 194 | 51% | 3536 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3475 | 38 | 160 | 53% | 3453 | 81% |
|  |  | E1 | 3464 | 37 | 180 | 50% | 3464 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3175 | 40 | 172 | 50% | 3174 | 58% |
|  |  | E1 | 3140 | 34 | 248 | 51% | 3132 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3472 | 36 | 184 | 52% | 3456 | 77% |
|  |  | E1 | 3483 | 29 | 284 | 53% | 3464 | 75% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3417 | 36 | 184 | 52% | 3406 | 75% |
|  |  | E1 | 3421 | 26 | 362 | 52% | 3410 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3133 | 37 | 200 | 51% | 3121 | 55% |
|  |  | E1 | 3058 | 30 | 326 | 52% | 3042 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3371 | 29 | 300 | 54% | 3344 | 68% |
|  |  | E1 | 3368 | 29 | 306 | 52% | 3352 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3295 | 34 | 232 | 50% | 3298 | 62% |
|  |  | E1 | 3275 | 34 | 224 | 50% | 3279 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2904 | 50 | 116 | 47% | 2932 | 47% |
|  |  | E1 | 2892 | 33 | 284 | 49% | 2896 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3355 | 46 | 122 | 50% | 3357 | 68% |
|  |  | E1 | 3374 | 31 | 270 | 50% | 3372 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3252 | 49 | 106 | 56% | 3206 | 69% |
|  |  | E1 | 3270 | 31 | 274 | 49% | 3279 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2892 | 52 | 116 | 57% | 2834 | 38% |
|  |  | E1 | 2820 | 41 | 174 | 53% | 2790 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.9.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3194 | 37 | 196 | 52% | 3181 | 61% |
|  |  | E1 | 3170 | 34 | 244 | 50% | 3173 | 48% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3101 | 50 | 118 | 54% | 3069 | 45% |
|  |  | E1 | 3114 | 41 | 168 | 51% | 3104 | 50% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2697 | 41 | 196 | 53% | 2668 | 34% |
|  |  | E1 | 2569 | 37 | 254 | 55% | 2523 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2990 | 50 | 130 | 55% | 2924 | 40% |
|  |  | E1 | 3006 | 43 | 168 | 55% | 2939 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2892 | 57 | 116 | 63% | 2623 | 33% |
|  |  | E1 | 2931 | 40 | 218 | 57% | 2785 | 35% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2383 | 62 | 90 | 43% | 2446 | 24% |
|  |  | E1 | 2375 | 46 | 184 | 57% | 2253 | 23% |