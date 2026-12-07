# Engine: Devre

Author: Ömer Faruk Tutkun

Home: https://github.com/OmerFarukTutkun/Devre

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0 | 2026-08-07 | 3302<sub>(+227) | 3510<sub>(+151) | 3553<sub>(+127) |  |
| 6.0 | 2024-08-10 | 3075 | 3359 | 3426 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0 | 2026-08-07 | 3436<sub>(+268) | 3494<sub>(+87) | 3582<sub>(+123) |  |
| 6.0 | 2024-08-10 | 3168 | 3407 | 3459 |  |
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

Generated: 2026-12-07 06:09:33

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.0", "7.0"]
  y-axis "Elo Rating" 3000 --> 3600
  line "E1: STC (8.0+0.08s)" [3075, 3302]
  line "E1: LTC (60.0+0.60s)" [3359, 3510]
  line "E1: VLTC (2m24s+1.12s)" [3426, 3553]
  line "P1: STC (8.0+0.08s)" [3168, 3436]
  line "P1: LTC (60.0+0.60s)" [3407, 3494]
  line "P1: VLTC (2m24s+1.12s)" [3459, 3582]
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
| 7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3582 | 91 | 36 | 71% | 3347 | 58% |
|  |  | E1 | 3553 | 59 | 84 | 57% | 3372 | 61% |
|  |  | T1 | 3559 | 30 | 258 | 51% | 3545 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3494 | 105 | 32 | 69% | 3231 | 44% |
|  |  | E1 | 3510 | 45 | 132 | 60% | 3375 | 69% |
|  |  | T1 | 3532 | 26 | 346 | 51% | 3511 | 81% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3436 | 78 | 46 | 60% | 3353 | 54% |
|  |  | E1 | 3302 | 35 | 208 | 50% | 3299 | 73% |
|  |  | T1 | 3386 | 26 | 378 | 54% | 3339 | 70% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3459 | 34 | 210 | 50% | 3463 | 75% |
|  |  | E1 | 3426 | 23 | 450 | 50% | 3429 | 73% |
|  |  | T1 | 3452 | 32 | 244 | 49% | 3456 | 76% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3359 | 22 | 506 | 48% | 3374 | 72% |
|  |  | T1 | 3411 | 30 | 286 | 50% | 3411 | 71% |
|  |  | P1 | 3407 | 29 | 290 | 48% | 3418 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3075 | 23 | 540 | 46% | 3104 | 51% |
|  |  | T1 | 3200 | 32 | 268 | 48% | 3213 | 61% |
|  |  | P1 | 3168 | 28 | 344 | 48% | 3185 | 63% |