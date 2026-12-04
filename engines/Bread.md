# Engine: Bread

Author: 

Home: https://github.com/Nonlinear2/Bread-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0.0 | 2026-07-29 | 3187<sub>(+105) | 3445<sub>(+120) | 3472<sub>(+81) |  |
| 3.0.0 | 2026-03-15 | 3082<sub>(+116) | 3325<sub>(+127) | 3391<sub>(+101) |  |
| 2.1.1 | 2025-12-22 | 2966 | 3198 | 3290 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0.0 | 2026-07-29 | 3228<sub>(+150) | 3416<sub>(+104) | 3471<sub>(+80) |  |
| 3.0.0 | 2026-03-15 | 3078<sub>(+73) | 3312<sub>(+79) | 3391<sub>(+174) |  |
| 2.1.1 | 2025-12-22 | 3005 | 3233 | 3217 |  |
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

Generated: 2026-12-04 05:36:39

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.1.1", "3.0.0", "4.0.0"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [2966, 3082, 3187]
  line "E1: LTC (60.0+0.60s)" [3198, 3325, 3445]
  line "E1: VLTC (2m24s+1.12s)" [3290, 3391, 3472]
  line "P1: STC (8.0+0.08s)" [3005, 3078, 3228]
  line "P1: LTC (60.0+0.60s)" [3233, 3312, 3416]
  line "P1: VLTC (2m24s+1.12s)" [3217, 3391, 3471]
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
| 4.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3471 | 51 | 88 | 55% | 3443 | 89% |
|  |  | E1 | 3472 | 32 | 236 | 52% | 3456 | 76% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3416 | 53 | 88 | 53% | 3395 | 72% |
|  |  | E1 | 3445 | 31 | 268 | 51% | 3437 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3228 | 50 | 108 | 50% | 3227 | 60% |
|  |  | E1 | 3187 | 30 | 296 | 49% | 3189 | 56% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3397 | 22 | 500 | 50% | 3399 | 75% |
|  |  | P1 | 3391 | 34 | 214 | 52% | 3360 | 73% |
|  |  | E1 | 3391 | 25 | 452 | 55% | 3316 | 60% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3321 | 24 | 436 | 51% | 3314 | 72% |
|  |  | P1 | 3312 | 30 | 304 | 53% | 3281 | 64% |
|  |  | E1 | 3325 | 24 | 466 | 55% | 3247 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3114 | 22 | 588 | 50% | 3112 | 57% |
|  |  | P1 | 3078 | 31 | 284 | 47% | 3105 | 57% |
|  |  | E1 | 3082 | 25 | 436 | 47% | 3106 | 55% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3266 | 30 | 294 | 50% | 3263 | 61% |
|  |  | P1 | 3217 | 68 | 68 | 65% | 3050 | 49% |
|  |  | E1 | 3290 | 60 | 91 | 60% | 3087 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3214 | 28 | 348 | 50% | 3204 | 55% |
|  |  | P1 | 3233 | 75 | 52 | 59% | 3147 | 48% |
|  |  | E1 | 3198 | 60 | 80 | 54% | 3140 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3005 | 65 | 76 | 56% | 2951 | 41% |
|  |  | E1 | 2966 | 59 | 94 | 57% | 2811 | 46% |
|  |  | T1 | 3005 | 28 | 364 | 52% | 2989 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3162 | 37 | 208 | 57% | 3055 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3125 | 40 | 188 | 56% | 3042 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2870 | 38 | 208 | 51% | 2839 | 44% |