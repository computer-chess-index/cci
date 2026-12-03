# Engine: StockDory

Author: Shaheryar Sohail

Home: https://github.com/TheBlackPlague/StockDory

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3213<sub>(+128) | 3411<sub>(+47) | 3487<sub>(+78) |  |
| 0.3 | 2026-10-06 | 3085<sub>(+81) | 3364<sub>(+110) | 3409<sub>(+74) |  |
| 0.2.1 | 2026-09-20 | 3004<sub>(-19) | 3254<sub>(-36) | 3335<sub>(+22) |  |
| 0.2 | 2026-09-15 | 3023 | 3290 | 3313 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3236<sub>(+135) | 3418<sub>(+77) | 3440<sub>(+30) |  |
| 0.3 | 2026-10-06 | 3101<sub>(+93) | 3341<sub>(+90) | 3410<sub>(+112) |  |
| 0.2.1 | 2026-09-20 | 3008<sub>(-24) | 3251<sub>(+42) | 3298<sub>(+19) |  |
| 0.2 | 2026-09-15 | 3032 | 3209 | 3279 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-09-15 | 3032 | 3209 | 3279 |  |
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

Generated: 2026-12-03 05:44:38

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2", "0.2.1", "0.3", "0.4"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3023, 3004, 3085, 3213]
  line "E1: LTC (60.0+0.60s)" [3290, 3254, 3364, 3411]
  line "E1: VLTC (2m24s+1.12s)" [3313, 3335, 3409, 3487]
  line "P1: STC (8.0+0.08s)" [3032, 3008, 3101, 3236]
  line "P1: LTC (60.0+0.60s)" [3209, 3251, 3341, 3418]
  line "P1: VLTC (2m24s+1.12s)" [3279, 3298, 3410, 3440]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3440 | 37 | 182 | 49% | 3445 | 73% |
|  |  | E1 | 3487 | 31 | 252 | 51% | 3482 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3418 | 40 | 148 | 51% | 3411 | 80% |
|  |  | E1 | 3411 | 27 | 328 | 52% | 3398 | 74% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3236 | 30 | 286 | 52% | 3225 | 66% |
|  |  | E1 | 3213 | 29 | 310 | 53% | 3189 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3410 | 35 | 216 | 53% | 3333 | 69% |
|  |  | E1 | 3409 | 27 | 359 | 56% | 3328 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3364 | 28 | 348 | 55% | 3298 | 62% |
|  |  | P1 | 3341 | 32 | 264 | 54% | 3286 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3085 | 29 | 354 | 54% | 3029 | 52% |
|  |  | P1 | 3101 | 41 | 182 | 56% | 3000 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3298 | 36 | 200 | 52% | 3283 | 69% |
|  |  | E1 | 3335 | 31 | 268 | 47% | 3357 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3251 | 42 | 140 | 47% | 3276 | 74% |
|  |  | E1 | 3254 | 29 | 308 | 48% | 3270 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3008 | 32 | 282 | 44% | 3058 | 52% |
|  |  | E1 | 3004 | 32 | 270 | 50% | 3008 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3279 | 69 | 56 | 43% | 3333 | 57% |
|  |  | E1 | 3313 | 40 | 158 | 53% | 3294 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3209 | 60 | 72 | 42% | 3266 | 68% |
|  |  | E1 | 3290 | 44 | 134 | 43% | 3340 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3032 | 91 | 36 | 47% | 3059 | 39% |
|  |  | E1 | 3023 | 45 | 146 | 54% | 2985 | 46% |