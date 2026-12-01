# Engine: Devre

Author: Ömer Faruk Tutkun

Home: https://github.com/OmerFarukTutkun/Devre

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0 | 2026-08-07 | 3360<sub>(+236) | 3563<sub>(+152) | 3605<sub>(+131) |  |
| 6.0 | 2024-08-10 | 3124 | 3411 | 3474 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0 | 2026-08-07 | 3397<sub>(+234) | 3536<sub>(+127) | 3576<sub>(+124) |  |
| 6.0 | 2024-08-10 | 3163 | 3409 | 3452 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0 | 2026-08-07 | 3386<sub>(+186) | 3532<sub>(+121) | 3559<sub>(+107) |  |
| 6.0 | 2024-08-10 | 3200 | 3411 | 3452 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Devre+<version>&body=###%20Engine%20name%0ADevre%0A%0A###%20Version%0A7.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:37:56

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.0", "7.0"]
  y-axis "Elo Rating" 3100 --> 3700
  line "E1: STC (8.0+0.08s)" [3124, 3360]
  line "E1: LTC (60.0+0.60s)" [3411, 3563]
  line "E1: VLTC (2m24s+1.12s)" [3474, 3605]
  line "P1: STC (8.0+0.08s)" [3163, 3397]
  line "P1: LTC (60.0+0.60s)" [3409, 3536]
  line "P1: VLTC (2m24s+1.12s)" [3452, 3576]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.0", "7.0"]
  y-axis "Elo Rating" 3200 --> 3600
  line "T1: STC (8.0+0.08s)" [3200, 3386]
  line "T1: LTC (60.0+0.60s)" [3411, 3532]
  line "T1: VLTC (2m24s+1.12s)" [3452, 3559]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3559 | 30 | 258 | 51% | 3545 | 84% |
|  |  | P1 | 3576 | 99 | 32 | 73% | 3313 | 53% |
|  |  | E1 | 3605 | 61 | 80 | 57% | 3413 | 59% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3536 | 132 | 24 | 81% | 3121 | 38% |
|  |  | E1 | 3563 | 46 | 128 | 61% | 3421 | 69% |
|  |  | T1 | 3532 | 26 | 346 | 51% | 3511 | 81% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3397 | 96 | 30 | 60% | 3310 | 53% |
|  |  | E1 | 3360 | 43 | 136 | 50% | 3348 | 73% |
|  |  | T1 | 3386 | 26 | 378 | 54% | 3339 | 70% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3452 | 34 | 210 | 50% | 3456 | 75% |
|  |  | E1 | 3474 | 24 | 426 | 50% | 3476 | 73% |
|  |  | T1 | 3452 | 32 | 244 | 49% | 3456 | 76% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3409 | 30 | 266 | 49% | 3414 | 74% |
|  |  | E1 | 3411 | 23 | 474 | 49% | 3422 | 72% |
|  |  | T1 | 3411 | 30 | 286 | 50% | 3411 | 71% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3124 | 24 | 508 | 46% | 3156 | 51% |
|  |  | T1 | 3200 | 32 | 268 | 48% | 3213 | 61% |
|  |  | P1 | 3163 | 28 | 332 | 48% | 3179 | 63% |