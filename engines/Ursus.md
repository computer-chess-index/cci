# Engine: Ursus

Author: Zander Chown

Home: https://github.com/zchown/Ursus

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-08-18 | 3059<sub>(+70) | 3347<sub>(+71) | 3405<sub>(+42) |  |
| 1.0.1 | 2026-07-27 | 2989 | 3276 | 3363 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-08-18 | 3127<sub>(+38) | 3360<sub>(+75) | 3414<sub>(+9) |  |
| 1.0.1 | 2026-07-27 | 3089 | 3285 | 3405 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-08-18 | 3101<sub>(+23) | 3380<sub>(+98) | 3410<sub>(+51) |  |
| 1.0.1 | 2026-07-27 | 3078<sub>(+1) | 3282<sub>(-21) | 3359<sub>(+4) |  |
| 1.0.0 | 2026-06-30 | 3077 | 3303 | 3355 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Ursus+<version>&body=###%20Engine%20name%0AUrsus%0A%0A###%20Version%0A1.1.0" target="_blank">Submit new version</a>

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

Generated: 2026-11-29 05:44:16

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.1", "1.1.0"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [2989, 3059]
  line "E1: LTC (60.0+0.60s)" [3276, 3347]
  line "E1: VLTC (2m24s+1.12s)" [3363, 3405]
  line "P1: STC (8.0+0.08s)" [3089, 3127]
  line "P1: LTC (60.0+0.60s)" [3285, 3360]
  line "P1: VLTC (2m24s+1.12s)" [3405, 3414]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.0.1", "1.1.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "T1: STC (8.0+0.08s)" [3077, 3078, 3101]
  line "T1: LTC (60.0+0.60s)" [3303, 3282, 3380]
  line "T1: VLTC (2m24s+1.12s)" [3355, 3359, 3410]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3414 | 40 | 158 | 53% | 3372 | 72% |
|  |  | E1 | 3405 | 29 | 334 | 52% | 3348 | 62% |
|  |  | T1 | 3410 | 38 | 172 | 51% | 3402 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3347 | 30 | 300 | 53% | 3310 | 64% |
|  |  | T1 | 3380 | 38 | 172 | 50% | 3378 | 69% |
|  |  | P1 | 3360 | 37 | 204 | 54% | 3310 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3059 | 31 | 326 | 56% | 2992 | 42% |
|  |  | T1 | 3101 | 35 | 220 | 48% | 3121 | 57% |
|  |  | P1 | 3127 | 35 | 232 | 50% | 3119 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3363 | 82 | 44 | 58% | 3227 | 57% |
|  |  | T1 | 3359 | 37 | 184 | 48% | 3370 | 68% |
|  |  | P1 | 3405 | 73 | 52 | 58% | 3309 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3276 | 54 | 96 | 58% | 3173 | 59% |
|  |  | T1 | 3282 | 37 | 184 | 49% | 3285 | 66% |
|  |  | P1 | 3285 | 70 | 52 | 55% | 3240 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2989 | 55 | 96 | 48% | 2982 | 51% |
|  |  | T1 | 3078 | 46 | 132 | 52% | 3066 | 52% |
|  |  | P1 | 3089 | 74 | 48 | 45% | 3131 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3355 | 40 | 160 | 55% | 3309 | 71% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3303 | 40 | 166 | 55% | 3252 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3077 | 49 | 120 | 55% | 3023 | 53% |