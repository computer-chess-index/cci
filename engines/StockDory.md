# Engine: StockDory

Author: Shaheryar Sohail

Home: https://github.com/TheBlackPlague/StockDory

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3167<sub>(+128) | 3367<sub>(+49) | 3440<sub>(+77) |  |
| 0.3 | 2026-10-06 | 3039<sub>(+78) | 3318<sub>(+112) | 3363<sub>(+74) |  |
| 0.2.1 | 2026-09-20 | 2961<sub>(-20) | 3206<sub>(-39) | 3289<sub>(+21) |  |
| 0.2 | 2026-09-15 | 2981 | 3245 | 3268 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3243<sub>(+134) | 3426<sub>(+78) | 3444<sub>(+28) |  |
| 0.3 | 2026-10-06 | 3109<sub>(+92) | 3348<sub>(+96) | 3416<sub>(+103) |  |
| 0.2.1 | 2026-09-20 | 3017<sub>(-23) | 3252<sub>(+36) | 3313<sub>(+27) |  |
| 0.2 | 2026-09-15 | 3040 | 3216 | 3286 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-09-15 | 3040 | 3216 | 3286 |  |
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

Generated: 2026-12-07 07:25:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2", "0.2.1", "0.3", "0.4"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [2981, 2961, 3039, 3167]
  line "E1: LTC (60.0+0.60s)" [3245, 3206, 3318, 3367]
  line "E1: VLTC (2m24s+1.12s)" [3268, 3289, 3363, 3440]
  line "P1: STC (8.0+0.08s)" [3040, 3017, 3109, 3243]
  line "P1: LTC (60.0+0.60s)" [3216, 3252, 3348, 3426]
  line "P1: VLTC (2m24s+1.12s)" [3286, 3313, 3416, 3444]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3444 | 36 | 186 | 49% | 3452 | 73% |
|  |  | E1 | 3440 | 31 | 256 | 51% | 3436 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3426 | 38 | 160 | 51% | 3417 | 81% |
|  |  | E1 | 3367 | 27 | 336 | 52% | 3352 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3243 | 30 | 290 | 52% | 3232 | 66% |
|  |  | E1 | 3167 | 29 | 310 | 53% | 3143 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3363 | 27 | 359 | 56% | 3282 | 67% |
|  |  | P1 | 3416 | 35 | 216 | 53% | 3339 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3318 | 28 | 348 | 55% | 3252 | 62% |
|  |  | P1 | 3348 | 32 | 264 | 54% | 3291 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3109 | 41 | 182 | 56% | 3009 | 50% |
|  |  | E1 | 3039 | 29 | 354 | 54% | 2985 | 52% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3313 | 32 | 248 | 53% | 3294 | 68% |
|  |  | E1 | 3289 | 29 | 300 | 47% | 3314 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3252 | 41 | 152 | 46% | 3281 | 70% |
|  |  | E1 | 3206 | 28 | 328 | 48% | 3224 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3017 | 29 | 328 | 45% | 3059 | 53% |
|  |  | E1 | 2961 | 31 | 298 | 50% | 2965 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3286 | 69 | 56 | 43% | 3340 | 57% |
|  |  | E1 | 3268 | 40 | 158 | 53% | 3249 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3245 | 44 | 134 | 43% | 3294 | 63% |
|  |  | P1 | 3216 | 60 | 72 | 42% | 3272 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2981 | 45 | 146 | 54% | 2942 | 46% |
|  |  | P1 | 3040 | 91 | 36 | 47% | 3067 | 39% |