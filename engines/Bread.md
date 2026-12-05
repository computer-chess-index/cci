# Engine: Bread

Author: 

Home: https://github.com/Nonlinear2/Bread-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0.0 | 2026-07-29 | 3140<sub>(+107) | 3398<sub>(+119) | 3429<sub>(+85) |  |
| 3.0.0 | 2026-03-15 | 3033<sub>(+112) | 3279<sub>(+128) | 3344<sub>(+100) |  |
| 2.1.1 | 2025-12-22 | 2921 | 3151 | 3244 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0.0 | 2026-07-29 | 3228<sub>(+149) | 3418<sub>(+105) | 3474<sub>(+80) |  |
| 3.0.0 | 2026-03-15 | 3079<sub>(+68) | 3313<sub>(+77) | 3394<sub>(+174) |  |
| 2.1.1 | 2025-12-22 | 3011 | 3236 | 3220 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-03-15 | 3114<sub>(+109) | 3321<sub>(+107) | 3397<sub>(+131) |  |
| 2.1.1 | 2025-12-22 | 3005<sub>(+135) | 3214<sub>(+89) | 3266<sub>(+104) |  |
| 2.0.0 | 2025-10-18 | 2870 | 3125 | 3162 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Bread+<version>&body=###%20Engine%20name%0ABread%0A%0A###%20Version%0A3.0.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 05:36:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.1.1", "3.0.0", "4.0.0"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [2921, 3033, 3140]
  line "E1: LTC (60.0+0.60s)" [3151, 3279, 3398]
  line "E1: VLTC (2m24s+1.12s)" [3244, 3344, 3429]
  line "P1: STC (8.0+0.08s)" [3011, 3079, 3228]
  line "P1: LTC (60.0+0.60s)" [3236, 3313, 3418]
  line "P1: VLTC (2m24s+1.12s)" [3220, 3394, 3474]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0.0", "2.1.1", "3.0.0"]
  y-axis "Elo Rating" 2800 --> 3400
  line "T1: STC (8.0+0.08s)" [2870, 3005, 3114]
  line "T1: LTC (60.0+0.60s)" [3125, 3214, 3321]
  line "T1: VLTC (2m24s+1.12s)" [3162, 3266, 3397]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3474 | 49 | 96 | 54% | 3448 | 85% |
|  |  | E1 | 3429 | 31 | 256 | 52% | 3411 | 76% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3418 | 51 | 96 | 53% | 3399 | 72% |
|  |  | E1 | 3398 | 31 | 268 | 51% | 3390 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3140 | 30 | 308 | 49% | 3143 | 56% |
|  |  | P1 | 3228 | 47 | 120 | 50% | 3229 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3394 | 34 | 214 | 52% | 3363 | 73% |
|  |  | E1 | 3344 | 25 | 452 | 55% | 3270 | 60% |
|  |  | T1 | 3397 | 22 | 500 | 50% | 3399 | 75% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3313 | 29 | 308 | 53% | 3283 | 64% |
|  |  | E1 | 3279 | 24 | 466 | 55% | 3201 | 61% |
|  |  | T1 | 3321 | 24 | 436 | 51% | 3314 | 72% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3079 | 31 | 288 | 47% | 3106 | 57% |
|  |  | E1 | 3033 | 25 | 440 | 47% | 3059 | 55% |
|  |  | T1 | 3114 | 22 | 588 | 50% | 3112 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3266 | 30 | 294 | 50% | 3263 | 61% |
|  |  | P1 | 3220 | 68 | 68 | 65% | 3052 | 49% |
|  |  | E1 | 3244 | 60 | 91 | 60% | 3042 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3214 | 28 | 348 | 50% | 3204 | 55% |
|  |  | P1 | 3236 | 75 | 52 | 59% | 3150 | 48% |
|  |  | E1 | 3151 | 60 | 80 | 54% | 3094 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3005 | 28 | 364 | 52% | 2989 | 47% |
|  |  | P1 | 3011 | 65 | 76 | 56% | 2955 | 41% |
|  |  | E1 | 2921 | 59 | 94 | 57% | 2766 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3162 | 37 | 208 | 57% | 3055 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3125 | 40 | 188 | 56% | 3042 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2870 | 38 | 208 | 51% | 2839 | 44% |