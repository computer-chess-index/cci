# Engine: Ursus

Author: Zander Chown

Home: https://github.com/zchown/Ursus

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-08-18 | 3009<sub>(+54) | 3293<sub>(+71) | 3352<sub>(-12) |  |
| 1.0.1 | 2026-07-27 | 2955 | 3222 | 3364 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-08-18 | 3127<sub>(+68) | 3359<sub>(+65) | 3421<sub>(+14) |  |
| 1.0.1 | 2026-07-27 | 3059 | 3294 | 3407 |  |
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

Generated: 2026-12-07 07:35:05

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.1", "1.1.0"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [2955, 3009]
  line "E1: LTC (60.0+0.60s)" [3222, 3293]
  line "E1: VLTC (2m24s+1.12s)" [3364, 3352]
  line "P1: STC (8.0+0.08s)" [3059, 3127]
  line "P1: LTC (60.0+0.60s)" [3294, 3359]
  line "P1: VLTC (2m24s+1.12s)" [3407, 3421]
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
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3421 | 40 | 162 | 53% | 3379 | 72% |
|  |  | E1 | 3352 | 28 | 354 | 52% | 3302 | 62% |
|  |  | T1 | 3410 | 38 | 172 | 51% | 3402 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3359 | 34 | 240 | 52% | 3329 | 61% |
|  |  | E1 | 3293 | 28 | 332 | 52% | 3266 | 63% |
|  |  | T1 | 3380 | 38 | 172 | 50% | 3378 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3127 | 33 | 260 | 48% | 3132 | 52% |
|  |  | E1 | 3009 | 29 | 358 | 55% | 2952 | 41% |
|  |  | T1 | 3101 | 35 | 220 | 48% | 3121 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3407 | 73 | 52 | 58% | 3312 | 58% |
|  |  | E1 | 3364 | 54 | 96 | 57% | 3275 | 61% |
|  |  | T1 | 3359 | 37 | 184 | 48% | 3370 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3294 | 59 | 72 | 53% | 3262 | 68% |
|  |  | E1 | 3222 | 51 | 104 | 57% | 3131 | 62% |
|  |  | T1 | 3282 | 37 | 184 | 49% | 3285 | 66% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2955 | 50 | 116 | 50% | 2940 | 51% |
|  |  | T1 | 3078 | 46 | 132 | 52% | 3066 | 52% |
|  |  | P1 | 3059 | 60 | 76 | 43% | 3116 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3355 | 40 | 160 | 55% | 3309 | 71% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3303 | 40 | 166 | 55% | 3252 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3077 | 49 | 120 | 55% | 3023 | 53% |