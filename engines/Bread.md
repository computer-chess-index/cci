# Engine: Bread

Author: 

Home: https://github.com/Nonlinear2/Bread-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0.0 | 2026-07-29 | 3194<sub>(+107) | 3448<sub>(+120) | 3474<sub>(+80) |  |
| 3.0.0 | 2026-03-15 | 3087<sub>(+118) | 3328<sub>(+126) | 3394<sub>(+100) |  |
| 2.1.1 | 2025-12-22 | 2969 | 3202 | 3294 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0.0 | 2026-07-29 | 3228<sub>(+153) | 3420<sub>(+114) | 3467<sub>(+77) |  |
| 3.0.0 | 2026-03-15 | 3075<sub>(+73) | 3306<sub>(+74) | 3390<sub>(+176) |  |
| 2.1.1 | 2025-12-22 | 3002 | 3232 | 3214 |  |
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

Generated: 2026-12-02 05:36:39

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.1.1", "3.0.0", "4.0.0"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [2969, 3087, 3194]
  line "E1: LTC (60.0+0.60s)" [3202, 3328, 3448]
  line "E1: VLTC (2m24s+1.12s)" [3294, 3394, 3474]
  line "P1: STC (8.0+0.08s)" [3002, 3075, 3228]
  line "P1: LTC (60.0+0.60s)" [3232, 3306, 3420]
  line "P1: VLTC (2m24s+1.12s)" [3214, 3390, 3467]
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
| 4.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3467 | 52 | 84 | 54% | 3440 | 89% |
|  |  | E1 | 3474 | 34 | 216 | 52% | 3457 | 75% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3420 | 78 | 40 | 56% | 3374 | 73% |
|  |  | E1 | 3448 | 31 | 260 | 51% | 3440 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3228 | 50 | 104 | 50% | 3225 | 61% |
|  |  | E1 | 3194 | 31 | 280 | 50% | 3194 | 55% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3397 | 22 | 500 | 50% | 3399 | 75% |
|  |  | P1 | 3390 | 34 | 214 | 52% | 3359 | 73% |
|  |  | E1 | 3394 | 25 | 452 | 55% | 3320 | 60% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3321 | 24 | 436 | 51% | 3314 | 72% |
|  |  | P1 | 3306 | 30 | 296 | 52% | 3278 | 64% |
|  |  | E1 | 3328 | 25 | 458 | 55% | 3249 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3114 | 22 | 588 | 50% | 3112 | 57% |
|  |  | P1 | 3075 | 31 | 284 | 47% | 3102 | 57% |
|  |  | E1 | 3087 | 25 | 432 | 47% | 3110 | 55% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3214 | 68 | 68 | 65% | 3047 | 49% |
|  |  | E1 | 3294 | 60 | 91 | 60% | 3092 | 47% |
|  |  | T1 | 3266 | 30 | 294 | 50% | 3263 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3232 | 75 | 52 | 59% | 3146 | 48% |
|  |  | E1 | 3202 | 60 | 80 | 54% | 3144 | 55% |
|  |  | T1 | 3214 | 28 | 348 | 50% | 3204 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2969 | 59 | 94 | 57% | 2813 | 46% |
|  |  | T1 | 3005 | 28 | 364 | 52% | 2989 | 47% |
|  |  | P1 | 3002 | 65 | 76 | 56% | 2947 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3162 | 37 | 208 | 57% | 3055 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3125 | 40 | 188 | 56% | 3042 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2870 | 38 | 208 | 51% | 2839 | 44% |