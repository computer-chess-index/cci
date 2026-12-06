# Engine: StockDory

Author: Shaheryar Sohail

Home: https://github.com/TheBlackPlague/StockDory

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3164<sub>(+126) | 3364<sub>(+47) | 3437<sub>(+77) |  |
| 0.3 | 2026-10-06 | 3038<sub>(+75) | 3317<sub>(+113) | 3360<sub>(+74) |  |
| 0.2.1 | 2026-09-20 | 2963<sub>(-15) | 3204<sub>(-39) | 3286<sub>(+20) |  |
| 0.2 | 2026-09-15 | 2978 | 3243 | 3266 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3233<sub>(+133) | 3418<sub>(+79) | 3437<sub>(+30) |  |
| 0.3 | 2026-10-06 | 3100<sub>(+94) | 3339<sub>(+90) | 3407<sub>(+105) |  |
| 0.2.1 | 2026-09-20 | 3006<sub>(-25) | 3249<sub>(+43) | 3302<sub>(+24) |  |
| 0.2 | 2026-09-15 | 3031 | 3206 | 3278 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-09-15 | 3031 | 3206 | 3278 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+StockDory+<version>&body=###%20Engine%20name%0AStockDory%0A%0A###%20Version%0A0.4" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 10:01:00

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2", "0.2.1", "0.3", "0.4"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [2978, 2963, 3038, 3164]
  line "E1: LTC (60.0+0.60s)" [3243, 3204, 3317, 3364]
  line "E1: VLTC (2m24s+1.12s)" [3266, 3286, 3360, 3437]
  line "P1: STC (8.0+0.08s)" [3031, 3006, 3100, 3233]
  line "P1: LTC (60.0+0.60s)" [3206, 3249, 3339, 3418]
  line "P1: VLTC (2m24s+1.12s)" [3278, 3302, 3407, 3437]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3437 | 37 | 182 | 49% | 3444 | 73% |
|  |  | E1 | 3437 | 31 | 256 | 51% | 3433 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3418 | 39 | 156 | 51% | 3409 | 81% |
|  |  | E1 | 3364 | 27 | 336 | 52% | 3351 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3233 | 30 | 286 | 52% | 3224 | 66% |
|  |  | E1 | 3164 | 29 | 310 | 53% | 3140 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3407 | 35 | 216 | 53% | 3330 | 69% |
|  |  | E1 | 3360 | 27 | 359 | 56% | 3279 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3339 | 32 | 264 | 54% | 3283 | 59% |
|  |  | E1 | 3317 | 28 | 348 | 55% | 3249 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3100 | 41 | 182 | 56% | 3000 | 50% |
|  |  | E1 | 3038 | 29 | 354 | 54% | 2982 | 52% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3302 | 32 | 244 | 53% | 3285 | 68% |
|  |  | E1 | 3286 | 30 | 284 | 47% | 3309 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3249 | 41 | 148 | 47% | 3272 | 72% |
|  |  | E1 | 3204 | 28 | 328 | 48% | 3221 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3006 | 29 | 324 | 44% | 3051 | 53% |
|  |  | E1 | 2963 | 31 | 294 | 50% | 2962 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3266 | 40 | 158 | 53% | 3247 | 67% |
|  |  | P1 | 3278 | 69 | 56 | 43% | 3332 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3206 | 60 | 72 | 42% | 3263 | 68% |
|  |  | E1 | 3243 | 44 | 134 | 43% | 3291 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3031 | 91 | 36 | 47% | 3058 | 39% |
|  |  | E1 | 2978 | 45 | 146 | 54% | 2939 | 46% |