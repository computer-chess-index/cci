# Engine: Chessenger

Author: Dariusz Domagała

Home: https://github.com/chessengeriadoteu/chessenger

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3136<sub>(+81) | 3461<sub>(+43) | 3540<sub>(+60) |  |
| 3.6 | 2026-11-01 | 3055<sub>(+167) | 3418<sub>(+146) | 3480<sub>(+114) |  |
| 3.1 | 2026-10-21 | 2888<sub>(+73) | 3272<sub>(+5) | 3366<sub>(-5) |  |
| 3.0 | 2026-10-17 | 2815<sub>(+250) | 3267<sub>(+157) | 3371<sub>(+205) |  |
| 2.9.5 | 2026-10-15 | 2565<sub>(+190) | 3110<sub>(+182) | 3166<sub>(+164) |  |
| 1.6 | 2026-10-07 | 2375 | 2928 | 3002 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3179<sub>(+50) | 3472<sub>(+58) | 3530<sub>(+60) |  |
| 3.6 | 2026-11-01 | 3129<sub>(+228) | 3414<sub>(+123) | 3470<sub>(+103) |  |
| 3.1 | 2026-10-21 | 2901<sub>(+11) | 3291<sub>(+42) | 3367<sub>(+15) |  |
| 3.0 | 2026-10-17 | 2890<sub>(+195) | 3249<sub>(+151) | 3352<sub>(+162) |  |
| 2.9.5 | 2026-10-15 | 2695<sub>(+314) | 3098<sub>(+210) | 3190<sub>(+205) |  |
| 1.6 | 2026-10-07 | 2381 | 2888 | 2985 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6 | 2026-10-07 | 2381 | 2888 | 2985 |  |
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

Generated: 2026-12-03 05:37:45

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.6", "2.9.5", "3.0", "3.1", "3.6", "4.2"]
  y-axis "Elo Rating" 2300 --> 3600
  line "E1: STC (8.0+0.08s)" [2375, 2565, 2815, 2888, 3055, 3136]
  line "E1: LTC (60.0+0.60s)" [2928, 3110, 3267, 3272, 3418, 3461]
  line "E1: VLTC (2m24s+1.12s)" [3002, 3166, 3371, 3366, 3480, 3540]
  line "P1: STC (8.0+0.08s)" [2381, 2695, 2890, 2901, 3129, 3179]
  line "P1: LTC (60.0+0.60s)" [2888, 3098, 3249, 3291, 3414, 3472]
  line "P1: VLTC (2m24s+1.12s)" [2985, 3190, 3352, 3367, 3470, 3530]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3530 | 52 | 88 | 52% | 3518 | 81% |
|  |  | E1 | 3540 | 34 | 202 | 51% | 3533 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3472 | 36 | 180 | 53% | 3452 | 82% |
|  |  | E1 | 3461 | 34 | 208 | 50% | 3461 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3179 | 37 | 196 | 51% | 3174 | 60% |
|  |  | E1 | 3136 | 32 | 268 | 51% | 3129 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3470 | 36 | 184 | 52% | 3452 | 77% |
|  |  | E1 | 3480 | 29 | 288 | 53% | 3461 | 76% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3414 | 36 | 192 | 52% | 3403 | 75% |
|  |  | E1 | 3418 | 26 | 378 | 52% | 3407 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3129 | 36 | 208 | 51% | 3119 | 55% |
|  |  | E1 | 3055 | 29 | 330 | 52% | 3038 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3367 | 29 | 300 | 54% | 3340 | 68% |
|  |  | E1 | 3366 | 29 | 306 | 52% | 3348 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3291 | 34 | 232 | 50% | 3294 | 62% |
|  |  | E1 | 3272 | 35 | 224 | 50% | 3276 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2901 | 50 | 116 | 47% | 2930 | 47% |
|  |  | E1 | 2888 | 33 | 284 | 49% | 2892 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3352 | 46 | 122 | 50% | 3353 | 68% |
|  |  | E1 | 3371 | 31 | 270 | 50% | 3370 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3249 | 49 | 106 | 56% | 3204 | 69% |
|  |  | E1 | 3267 | 31 | 274 | 49% | 3276 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2890 | 52 | 116 | 57% | 2831 | 38% |
|  |  | E1 | 2815 | 41 | 174 | 53% | 2786 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.9.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3190 | 37 | 196 | 52% | 3178 | 61% |
|  |  | E1 | 3166 | 34 | 244 | 50% | 3168 | 48% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3098 | 50 | 118 | 54% | 3066 | 45% |
|  |  | E1 | 3110 | 41 | 168 | 51% | 3100 | 50% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2695 | 41 | 196 | 53% | 2665 | 34% |
|  |  | E1 | 2565 | 37 | 254 | 55% | 2519 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2985 | 50 | 130 | 55% | 2920 | 40% |
|  |  | E1 | 3002 | 43 | 168 | 55% | 2935 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2888 | 57 | 116 | 63% | 2619 | 33% |
|  |  | E1 | 2928 | 40 | 218 | 57% | 2781 | 35% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2381 | 62 | 90 | 43% | 2445 | 24% |
|  |  | E1 | 2375 | 46 | 184 | 57% | 2253 | 23% |