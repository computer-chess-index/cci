# Engine: StockDory

Author: Shaheryar Sohail

Home: https://github.com/TheBlackPlague/StockDory

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3217<sub>(+128) | 3416<sub>(+48) | 3490<sub>(+79) |  |
| 0.3 | 2026-10-06 | 3089<sub>(+91) | 3368<sub>(+110) | 3411<sub>(+72) |  |
| 0.2.1 | 2026-09-20 | 2998<sub>(-29) | 3258<sub>(-36) | 3339<sub>(+22) |  |
| 0.2 | 2026-09-15 | 3027 | 3294 | 3317 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3239<sub>(+135) | 3421<sub>(+76) | 3443<sub>(+30) |  |
| 0.3 | 2026-10-06 | 3104<sub>(+68) | 3345<sub>(+89) | 3413<sub>(+111) |  |
| 0.2.1 | 2026-09-20 | 3036<sub>(0) | 3256<sub>(+44) | 3302<sub>(+19) |  |
| 0.2 | 2026-09-15 | 3036 | 3212 | 3283 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-09-15 | 3036 | 3212 | 3283 |  |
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

Generated: 2026-11-30 05:43:40

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2", "0.2.1", "0.3", "0.4"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [3027, 2998, 3089, 3217]
  line "E1: LTC (60.0+0.60s)" [3294, 3258, 3368, 3416]
  line "E1: VLTC (2m24s+1.12s)" [3317, 3339, 3411, 3490]
  line "P1: STC (8.0+0.08s)" [3036, 3036, 3104, 3239]
  line "P1: LTC (60.0+0.60s)" [3212, 3256, 3345, 3421]
  line "P1: VLTC (2m24s+1.12s)" [3283, 3302, 3413, 3443]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3443 | 37 | 182 | 49% | 3449 | 73% |
|  |  | E1 | 3490 | 31 | 248 | 51% | 3484 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3421 | 40 | 148 | 51% | 3414 | 80% |
|  |  | E1 | 3416 | 28 | 320 | 52% | 3401 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3239 | 30 | 286 | 52% | 3228 | 66% |
|  |  | E1 | 3217 | 29 | 310 | 53% | 3193 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3413 | 35 | 216 | 53% | 3336 | 69% |
|  |  | E1 | 3411 | 27 | 359 | 56% | 3332 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3368 | 28 | 348 | 55% | 3301 | 62% |
|  |  | P1 | 3345 | 32 | 264 | 54% | 3289 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3089 | 29 | 354 | 54% | 3033 | 52% |
|  |  | P1 | 3104 | 41 | 182 | 56% | 3002 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3302 | 38 | 180 | 53% | 3279 | 69% |
|  |  | E1 | 3339 | 33 | 240 | 47% | 3360 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3256 | 43 | 136 | 47% | 3281 | 74% |
|  |  | E1 | 3258 | 31 | 280 | 48% | 3275 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3036 | 37 | 208 | 45% | 3077 | 52% |
|  |  | E1 | 2998 | 34 | 246 | 48% | 3012 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3283 | 69 | 56 | 43% | 3337 | 57% |
|  |  | E1 | 3317 | 40 | 158 | 53% | 3298 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3212 | 60 | 72 | 42% | 3268 | 68% |
|  |  | E1 | 3294 | 44 | 134 | 43% | 3343 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3036 | 91 | 36 | 47% | 3063 | 39% |
|  |  | E1 | 3027 | 45 | 146 | 54% | 2988 | 46% |