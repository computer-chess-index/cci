# Engine: Chessenger

Author: Dariusz Domagała

Home: https://github.com/chessengeriadoteu/chessenger

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3089<sub>(+81) | 3413<sub>(+41) | 3492<sub>(+59) |  |
| 3.6 | 2026-11-01 | 3008<sub>(+166) | 3372<sub>(+147) | 3433<sub>(+115) |  |
| 3.1 | 2026-10-21 | 2842<sub>(+72) | 3225<sub>(+7) | 3318<sub>(-4) |  |
| 3.0 | 2026-10-17 | 2770<sub>(+252) | 3218<sub>(+156) | 3322<sub>(+203) |  |
| 2.9.5 | 2026-10-15 | 2518<sub>(+191) | 3062<sub>(+180) | 3119<sub>(+162) |  |
| 1.6 | 2026-10-07 | 2327 | 2882 | 2957 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3181<sub>(+53) | 3471<sub>(+55) | 3528<sub>(+61) |  |
| 3.6 | 2026-11-01 | 3128<sub>(+230) | 3416<sub>(+126) | 3467<sub>(+103) |  |
| 3.1 | 2026-10-21 | 2898<sub>(+10) | 3290<sub>(+42) | 3364<sub>(+15) |  |
| 3.0 | 2026-10-17 | 2888<sub>(+196) | 3248<sub>(+152) | 3349<sub>(+160) |  |
| 2.9.5 | 2026-10-15 | 2692<sub>(+312) | 3096<sub>(+210) | 3189<sub>(+204) |  |
| 1.6 | 2026-10-07 | 2380 | 2886 | 2985 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6 | 2026-10-07 | 2380 | 2886 | 2985 |  |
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

Generated: 2026-12-06 08:32:28

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.6", "2.9.5", "3.0", "3.1", "3.6", "4.2"]
  y-axis "Elo Rating" 2300 --> 3600
  line "E1: STC (8.0+0.08s)" [2327, 2518, 2770, 2842, 3008, 3089]
  line "E1: LTC (60.0+0.60s)" [2882, 3062, 3218, 3225, 3372, 3413]
  line "E1: VLTC (2m24s+1.12s)" [2957, 3119, 3322, 3318, 3433, 3492]
  line "P1: STC (8.0+0.08s)" [2380, 2692, 2888, 2898, 3128, 3181]
  line "P1: LTC (60.0+0.60s)" [2886, 3096, 3248, 3290, 3416, 3471]
  line "P1: VLTC (2m24s+1.12s)" [2985, 3189, 3349, 3364, 3467, 3528]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3492 | 33 | 214 | 51% | 3484 | 80% |
|  |  | P1 | 3528 | 52 | 88 | 52% | 3517 | 81% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3413 | 32 | 244 | 50% | 3416 | 77% |
|  |  | P1 | 3471 | 35 | 188 | 53% | 3452 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3181 | 35 | 216 | 51% | 3174 | 59% |
|  |  | E1 | 3089 | 32 | 276 | 51% | 3081 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3467 | 36 | 184 | 52% | 3451 | 77% |
|  |  | E1 | 3433 | 29 | 296 | 53% | 3414 | 76% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3416 | 35 | 200 | 52% | 3401 | 75% |
|  |  | E1 | 3372 | 25 | 390 | 52% | 3360 | 74% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3128 | 36 | 212 | 51% | 3117 | 55% |
|  |  | E1 | 3008 | 29 | 330 | 52% | 2992 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3364 | 29 | 300 | 54% | 3337 | 68% |
|  |  | E1 | 3318 | 29 | 306 | 52% | 3301 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3225 | 35 | 224 | 50% | 3229 | 60% |
|  |  | P1 | 3290 | 34 | 232 | 50% | 3291 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2842 | 33 | 284 | 49% | 2846 | 36% |
|  |  | P1 | 2898 | 50 | 116 | 47% | 2927 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3349 | 46 | 122 | 50% | 3351 | 68% |
|  |  | E1 | 3322 | 31 | 270 | 50% | 3321 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3248 | 49 | 106 | 56% | 3202 | 69% |
|  |  | E1 | 3218 | 31 | 274 | 49% | 3228 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2888 | 52 | 116 | 57% | 2830 | 38% |
|  |  | E1 | 2770 | 41 | 174 | 53% | 2741 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.9.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3189 | 37 | 196 | 52% | 3175 | 61% |
|  |  | E1 | 3119 | 34 | 244 | 50% | 3121 | 48% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3096 | 50 | 118 | 54% | 3063 | 45% |
|  |  | E1 | 3062 | 41 | 168 | 51% | 3052 | 50% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2692 | 41 | 196 | 53% | 2662 | 34% |
|  |  | E1 | 2518 | 37 | 254 | 55% | 2472 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2985 | 50 | 130 | 55% | 2919 | 40% |
|  |  | E1 | 2957 | 43 | 168 | 55% | 2889 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2886 | 57 | 116 | 63% | 2616 | 33% |
|  |  | E1 | 2882 | 40 | 218 | 57% | 2735 | 35% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2380 | 62 | 90 | 43% | 2444 | 24% |
|  |  | E1 | 2327 | 46 | 184 | 57% | 2207 | 23% |