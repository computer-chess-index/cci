# Engine: StockDory

Author: Shaheryar Sohail

Home: https://github.com/TheBlackPlague/StockDory

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3217<sub>(+128) | 3416<sub>(+49) | 3491<sub>(+80) |  |
| 0.3 | 2026-10-06 | 3089<sub>(+85) | 3367<sub>(+108) | 3411<sub>(+74) |  |
| 0.2.1 | 2026-09-20 | 3004<sub>(-21) | 3259<sub>(-35) | 3337<sub>(+20) |  |
| 0.2 | 2026-09-15 | 3025 | 3294 | 3317 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3235<sub>(+137) | 3417<sub>(+77) | 3438<sub>(+29) |  |
| 0.3 | 2026-10-06 | 3098<sub>(+74) | 3340<sub>(+91) | 3409<sub>(+112) |  |
| 0.2.1 | 2026-09-20 | 3024<sub>(-7) | 3249<sub>(+41) | 3297<sub>(+18) |  |
| 0.2 | 2026-09-15 | 3031 | 3208 | 3279 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-09-15 | 3031 | 3208 | 3279 |  |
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

Generated: 2026-12-02 05:43:54

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2", "0.2.1", "0.3", "0.4"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3025, 3004, 3089, 3217]
  line "E1: LTC (60.0+0.60s)" [3294, 3259, 3367, 3416]
  line "E1: VLTC (2m24s+1.12s)" [3317, 3337, 3411, 3491]
  line "P1: STC (8.0+0.08s)" [3031, 3024, 3098, 3235]
  line "P1: LTC (60.0+0.60s)" [3208, 3249, 3340, 3417]
  line "P1: VLTC (2m24s+1.12s)" [3279, 3297, 3409, 3438]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3438 | 37 | 182 | 49% | 3445 | 73% |
|  |  | E1 | 3491 | 31 | 252 | 51% | 3484 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3417 | 40 | 148 | 51% | 3410 | 80% |
|  |  | E1 | 3416 | 27 | 328 | 52% | 3401 | 74% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3235 | 30 | 286 | 52% | 3224 | 66% |
|  |  | E1 | 3217 | 29 | 310 | 53% | 3193 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3411 | 27 | 359 | 56% | 3330 | 67% |
|  |  | P1 | 3409 | 35 | 216 | 53% | 3332 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3367 | 28 | 348 | 55% | 3301 | 62% |
|  |  | P1 | 3340 | 32 | 264 | 54% | 3285 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3098 | 41 | 182 | 56% | 2998 | 50% |
|  |  | E1 | 3089 | 29 | 354 | 54% | 3033 | 52% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3297 | 36 | 192 | 52% | 3282 | 68% |
|  |  | E1 | 3337 | 31 | 264 | 47% | 3362 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3249 | 42 | 140 | 47% | 3275 | 74% |
|  |  | E1 | 3259 | 29 | 300 | 48% | 3274 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3024 | 35 | 232 | 45% | 3066 | 52% |
|  |  | E1 | 3004 | 33 | 254 | 49% | 3012 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3279 | 69 | 56 | 43% | 3333 | 57% |
|  |  | E1 | 3317 | 40 | 158 | 53% | 3298 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3294 | 44 | 134 | 43% | 3343 | 63% |
|  |  | P1 | 3208 | 60 | 72 | 42% | 3264 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3025 | 45 | 146 | 54% | 2988 | 46% |
|  |  | P1 | 3031 | 91 | 36 | 47% | 3058 | 39% |