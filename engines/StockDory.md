# Engine: StockDory

Author: Shaheryar Sohail

Home: https://github.com/TheBlackPlague/StockDory

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3213<sub>(+128) | 3411<sub>(+47) | 3487<sub>(+80) |  |
| 0.3 | 2026-10-06 | 3085<sub>(+79) | 3364<sub>(+110) | 3407<sub>(+74) |  |
| 0.2.1 | 2026-09-20 | 3006<sub>(-18) | 3254<sub>(-36) | 3333<sub>(+20) |  |
| 0.2 | 2026-09-15 | 3024 | 3290 | 3313 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4 | 2026-11-02 | 3236<sub>(+135) | 3418<sub>(+75) | 3440<sub>(+30) |  |
| 0.3 | 2026-10-06 | 3101<sub>(+92) | 3343<sub>(+91) | 3410<sub>(+108) |  |
| 0.2.1 | 2026-09-20 | 3009<sub>(-24) | 3252<sub>(+43) | 3302<sub>(+21) |  |
| 0.2 | 2026-09-15 | 3033 | 3209 | 3281 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-09-15 | 3033 | 3209 | 3281 |  |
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

Generated: 2026-12-04 05:44:00

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2", "0.2.1", "0.3", "0.4"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3024, 3006, 3085, 3213]
  line "E1: LTC (60.0+0.60s)" [3290, 3254, 3364, 3411]
  line "E1: VLTC (2m24s+1.12s)" [3313, 3333, 3407, 3487]
  line "P1: STC (8.0+0.08s)" [3033, 3009, 3101, 3236]
  line "P1: LTC (60.0+0.60s)" [3209, 3252, 3343, 3418]
  line "P1: VLTC (2m24s+1.12s)" [3281, 3302, 3410, 3440]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3440 | 37 | 182 | 49% | 3447 | 73% |
|  |  | E1 | 3487 | 31 | 252 | 51% | 3482 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3418 | 40 | 148 | 51% | 3411 | 80% |
|  |  | E1 | 3411 | 27 | 336 | 52% | 3398 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3236 | 30 | 286 | 52% | 3225 | 66% |
|  |  | E1 | 3213 | 29 | 310 | 53% | 3189 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3410 | 35 | 216 | 53% | 3333 | 69% |
|  |  | E1 | 3407 | 27 | 359 | 56% | 3328 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3343 | 32 | 264 | 54% | 3286 | 59% |
|  |  | E1 | 3364 | 28 | 348 | 55% | 3298 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3085 | 29 | 354 | 54% | 3031 | 52% |
|  |  | P1 | 3101 | 41 | 182 | 56% | 3001 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3302 | 34 | 216 | 53% | 3286 | 68% |
|  |  | E1 | 3333 | 31 | 276 | 47% | 3357 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3252 | 41 | 148 | 47% | 3275 | 72% |
|  |  | E1 | 3254 | 29 | 312 | 48% | 3270 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3009 | 30 | 312 | 44% | 3054 | 53% |
|  |  | E1 | 3006 | 32 | 278 | 50% | 3009 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3281 | 69 | 56 | 43% | 3335 | 57% |
|  |  | E1 | 3313 | 40 | 158 | 53% | 3294 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3209 | 60 | 72 | 42% | 3266 | 68% |
|  |  | E1 | 3290 | 44 | 134 | 43% | 3340 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3033 | 91 | 36 | 47% | 3059 | 39% |
|  |  | E1 | 3024 | 45 | 146 | 54% | 2986 | 46% |