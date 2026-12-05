# Engine: StockDory

Author: Shaheryar Sohail

Home: https://github.com/TheBlackPlague/StockDory

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3167<sub>(+128) | 3366<sub>(+48) | 3438<sub>(+76) |  |
| 0.3 | 2026-10-06 | 3039<sub>(+76) | 3318<sub>(+113) | 3362<sub>(+73) |  |
| 0.2.1 | 2026-09-20 | 2963<sub>(-16) | 3205<sub>(-39) | 3289<sub>(+22) |  |
| 0.2 | 2026-09-15 | 2979 | 3244 | 3267 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3239<sub>(+134) | 3422<sub>(+78) | 3443<sub>(+29) |  |
| 0.3 | 2026-10-06 | 3105<sub>(+92) | 3344<sub>(+89) | 3414<sub>(+106) |  |
| 0.2.1 | 2026-09-20 | 3013<sub>(-22) | 3255<sub>(+43) | 3308<sub>(+26) |  |
| 0.2 | 2026-09-15 | 3035 | 3212 | 3282 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-09-15 | 3035 | 3212 | 3282 |  |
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

Generated: 2026-12-05 05:43:53

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2", "0.2.1", "0.3", "0.4"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [2979, 2963, 3039, 3167]
  line "E1: LTC (60.0+0.60s)" [3244, 3205, 3318, 3366]
  line "E1: VLTC (2m24s+1.12s)" [3267, 3289, 3362, 3438]
  line "P1: STC (8.0+0.08s)" [3035, 3013, 3105, 3239]
  line "P1: LTC (60.0+0.60s)" [3212, 3255, 3344, 3422]
  line "P1: VLTC (2m24s+1.12s)" [3282, 3308, 3414, 3443]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3438 | 31 | 256 | 51% | 3436 | 79% |
|  |  | P1 | 3443 | 37 | 182 | 49% | 3449 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3366 | 27 | 336 | 52% | 3351 | 73% |
|  |  | P1 | 3422 | 40 | 148 | 51% | 3414 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3167 | 29 | 310 | 53% | 3143 | 65% |
|  |  | P1 | 3239 | 30 | 286 | 52% | 3228 | 66% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3414 | 35 | 216 | 53% | 3336 | 69% |
|  |  | E1 | 3362 | 27 | 359 | 56% | 3281 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3344 | 32 | 264 | 54% | 3289 | 59% |
|  |  | E1 | 3318 | 28 | 348 | 55% | 3252 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3105 | 41 | 182 | 56% | 3005 | 50% |
|  |  | E1 | 3039 | 29 | 354 | 54% | 2984 | 52% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3308 | 34 | 224 | 53% | 3289 | 68% |
|  |  | E1 | 3289 | 30 | 280 | 47% | 3310 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3255 | 41 | 148 | 47% | 3278 | 72% |
|  |  | E1 | 3205 | 28 | 324 | 48% | 3222 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2963 | 32 | 286 | 50% | 2963 | 50% |
|  |  | P1 | 3013 | 30 | 316 | 44% | 3056 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3282 | 69 | 56 | 43% | 3337 | 57% |
|  |  | E1 | 3267 | 40 | 158 | 53% | 3248 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3212 | 60 | 72 | 42% | 3268 | 68% |
|  |  | E1 | 3244 | 44 | 134 | 43% | 3294 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3035 | 91 | 36 | 47% | 3063 | 39% |
|  |  | E1 | 2979 | 45 | 146 | 54% | 2940 | 46% |