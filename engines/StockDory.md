# Engine: StockDory

Author: Shaheryar Sohail

Home: https://github.com/TheBlackPlague/StockDory

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3217<sub>(+128) | 3417<sub>(+49) | 3491<sub>(+78) |  |
| 0.3 | 2026-10-06 | 3089<sub>(+87) | 3368<sub>(+112) | 3413<sub>(+76) |  |
| 0.2.1 | 2026-09-20 | 3002<sub>(-25) | 3256<sub>(-38) | 3337<sub>(+20) |  |
| 0.2 | 2026-09-15 | 3027 | 3294 | 3317 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3237<sub>(+135) | 3420<sub>(+77) | 3441<sub>(+30) |  |
| 0.3 | 2026-10-06 | 3102<sub>(+67) | 3343<sub>(+91) | 3411<sub>(+112) |  |
| 0.2.1 | 2026-09-20 | 3035<sub>(0) | 3252<sub>(+42) | 3299<sub>(+18) |  |
| 0.2 | 2026-09-15 | 3035 | 3210 | 3281 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-09-15 | 3035 | 3210 | 3281 |  |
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

Generated: 2026-12-01 05:43:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2", "0.2.1", "0.3", "0.4"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3027, 3002, 3089, 3217]
  line "E1: LTC (60.0+0.60s)" [3294, 3256, 3368, 3417]
  line "E1: VLTC (2m24s+1.12s)" [3317, 3337, 3413, 3491]
  line "P1: STC (8.0+0.08s)" [3035, 3035, 3102, 3237]
  line "P1: LTC (60.0+0.60s)" [3210, 3252, 3343, 3420]
  line "P1: VLTC (2m24s+1.12s)" [3281, 3299, 3411, 3441]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3441 | 37 | 182 | 49% | 3447 | 73% |
|  |  | E1 | 3491 | 31 | 248 | 51% | 3486 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3420 | 40 | 148 | 51% | 3413 | 80% |
|  |  | E1 | 3417 | 28 | 324 | 52% | 3402 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3237 | 30 | 286 | 52% | 3227 | 66% |
|  |  | E1 | 3217 | 29 | 310 | 53% | 3194 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3413 | 27 | 359 | 56% | 3332 | 67% |
|  |  | P1 | 3411 | 35 | 216 | 53% | 3335 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3368 | 28 | 348 | 55% | 3302 | 62% |
|  |  | P1 | 3343 | 32 | 264 | 54% | 3287 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3089 | 29 | 354 | 54% | 3035 | 52% |
|  |  | P1 | 3102 | 41 | 182 | 56% | 3001 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3299 | 36 | 192 | 52% | 3285 | 68% |
|  |  | E1 | 3337 | 32 | 256 | 47% | 3362 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3252 | 42 | 140 | 47% | 3278 | 74% |
|  |  | E1 | 3256 | 30 | 288 | 48% | 3275 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3035 | 37 | 208 | 45% | 3074 | 52% |
|  |  | E1 | 3002 | 34 | 250 | 49% | 3012 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3281 | 69 | 56 | 43% | 3336 | 57% |
|  |  | E1 | 3317 | 40 | 158 | 53% | 3298 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3210 | 60 | 72 | 42% | 3267 | 68% |
|  |  | E1 | 3294 | 44 | 134 | 43% | 3343 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3027 | 45 | 146 | 54% | 2989 | 46% |
|  |  | P1 | 3035 | 91 | 36 | 47% | 3060 | 39% |