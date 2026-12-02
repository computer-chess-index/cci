# Engine: Chessenger

Author: Dariusz Domagała

Home: https://github.com/chessengeriadoteu/chessenger

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3140<sub>(+84) | 3465<sub>(+44) | 3544<sub>(+60) |  |
| 3.6 | 2026-11-01 | 3056<sub>(+164) | 3421<sub>(+145) | 3484<sub>(+116) |  |
| 3.1 | 2026-10-21 | 2892<sub>(+73) | 3276<sub>(+6) | 3368<sub>(-6) |  |
| 3.0 | 2026-10-17 | 2819<sub>(+251) | 3270<sub>(+157) | 3374<sub>(+206) |  |
| 2.9.5 | 2026-10-15 | 2568<sub>(+193) | 3113<sub>(+182) | 3168<sub>(+163) |  |
| 1.6 | 2026-10-07 | 2375 | 2931 | 3005 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3177<sub>(+49) | 3471<sub>(+58) | 3529<sub>(+61) |  |
| 3.6 | 2026-11-01 | 3128<sub>(+230) | 3413<sub>(+122) | 3468<sub>(+102) |  |
| 3.1 | 2026-10-21 | 2898<sub>(+10) | 3291<sub>(+43) | 3366<sub>(+15) |  |
| 3.0 | 2026-10-17 | 2888<sub>(+197) | 3248<sub>(+152) | 3351<sub>(+161) |  |
| 2.9.5 | 2026-10-15 | 2691<sub>(+312) | 3096<sub>(+210) | 3190<sub>(+206) |  |
| 1.6 | 2026-10-07 | 2379 | 2886 | 2984 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6 | 2026-10-07 | 2379 | 2886 | 2984 |  |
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

Generated: 2026-12-02 05:37:25

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.6", "2.9.5", "3.0", "3.1", "3.6", "4.2"]
  y-axis "Elo Rating" 2300 --> 3600
  line "E1: STC (8.0+0.08s)" [2375, 2568, 2819, 2892, 3056, 3140]
  line "E1: LTC (60.0+0.60s)" [2931, 3113, 3270, 3276, 3421, 3465]
  line "E1: VLTC (2m24s+1.12s)" [3005, 3168, 3374, 3368, 3484, 3544]
  line "P1: STC (8.0+0.08s)" [2379, 2691, 2888, 2898, 3128, 3177]
  line "P1: LTC (60.0+0.60s)" [2886, 3096, 3248, 3291, 3413, 3471]
  line "P1: VLTC (2m24s+1.12s)" [2984, 3190, 3351, 3366, 3468, 3529]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3529 | 52 | 88 | 52% | 3517 | 81% |
|  |  | E1 | 3544 | 34 | 202 | 51% | 3536 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3471 | 36 | 180 | 53% | 3451 | 82% |
|  |  | E1 | 3465 | 35 | 200 | 50% | 3465 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3177 | 37 | 192 | 51% | 3173 | 60% |
|  |  | E1 | 3140 | 33 | 264 | 51% | 3132 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3468 | 36 | 184 | 52% | 3452 | 77% |
|  |  | E1 | 3484 | 29 | 288 | 53% | 3464 | 76% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3413 | 36 | 192 | 52% | 3402 | 75% |
|  |  | E1 | 3421 | 26 | 374 | 51% | 3410 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3056 | 30 | 326 | 52% | 3042 | 51% |
|  |  | P1 | 3128 | 36 | 208 | 51% | 3117 | 55% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3366 | 29 | 300 | 54% | 3339 | 68% |
|  |  | E1 | 3368 | 29 | 306 | 52% | 3352 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3291 | 34 | 232 | 50% | 3293 | 62% |
|  |  | E1 | 3276 | 34 | 224 | 50% | 3281 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2898 | 50 | 116 | 47% | 2927 | 47% |
|  |  | E1 | 2892 | 33 | 284 | 49% | 2896 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3351 | 46 | 122 | 50% | 3352 | 68% |
|  |  | E1 | 3374 | 31 | 270 | 50% | 3372 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3248 | 49 | 106 | 56% | 3202 | 69% |
|  |  | E1 | 3270 | 31 | 274 | 49% | 3279 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2888 | 52 | 116 | 57% | 2830 | 38% |
|  |  | E1 | 2819 | 41 | 174 | 53% | 2789 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.9.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3190 | 37 | 196 | 52% | 3177 | 61% |
|  |  | E1 | 3168 | 34 | 244 | 50% | 3171 | 48% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3113 | 41 | 168 | 51% | 3104 | 50% |
|  |  | P1 | 3096 | 50 | 118 | 54% | 3063 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2568 | 37 | 254 | 55% | 2520 | 27% |
|  |  | P1 | 2691 | 41 | 196 | 53% | 2662 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2984 | 50 | 130 | 55% | 2919 | 40% |
|  |  | E1 | 3005 | 43 | 168 | 55% | 2938 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2886 | 57 | 116 | 63% | 2616 | 33% |
|  |  | E1 | 2931 | 40 | 218 | 57% | 2784 | 35% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2375 | 46 | 184 | 57% | 2253 | 23% |
|  |  | P1 | 2379 | 62 | 90 | 43% | 2442 | 24% |