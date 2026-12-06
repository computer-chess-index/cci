# Engine: Rose

Author: 

Home: https://github.com/87flowers/Rose

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3128<sub>(+112) | 3380<sub>(+95) | 3428<sub>(+60) |  |
| 1.0.0 | 2026-06-27 | 3016 | 3285 | 3368 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3208<sub>(+115) | 3401<sub>(+79) | 3494<sub>(+97) |  |
| 1.0.0 | 2026-06-27 | 3093 | 3322 | 3397 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-06-27 | 3121 | 3352 | 3406 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Rose+<version>&body=###%20Engine%20name%0ARose%0A%0A###%20Version%0A1.0.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:48:46

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3016, 3128]
  line "E1: LTC (60.0+0.60s)" [3285, 3380]
  line "E1: VLTC (2m24s+1.12s)" [3368, 3428]
  line "P1: STC (8.0+0.08s)" [3093, 3208]
  line "P1: LTC (60.0+0.60s)" [3322, 3401]
  line "P1: VLTC (2m24s+1.12s)" [3397, 3494]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3494 | 52 | 92 | 55% | 3459 | 68% |
|  |  | E1 | 3428 | 32 | 232 | 51% | 3420 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3401 | 39 | 160 | 52% | 3387 | 73% |
|  |  | E1 | 3380 | 33 | 232 | 51% | 3374 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3208 | 47 | 116 | 52% | 3191 | 63% |
|  |  | E1 | 3128 | 28 | 358 | 49% | 3139 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3406 | 25 | 390 | 49% | 3411 | 71% |
|  |  | P1 | 3397 | 34 | 224 | 50% | 3395 | 66% |
|  |  | E1 | 3368 | 24 | 442 | 50% | 3370 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3352 | 27 | 346 | 50% | 3347 | 65% |
|  |  | P1 | 3322 | 26 | 394 | 48% | 3333 | 66% |
|  |  | E1 | 3285 | 23 | 498 | 48% | 3298 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3121 | 28 | 364 | 50% | 3112 | 57% |
|  |  | P1 | 3093 | 32 | 288 | 47% | 3117 | 49% |
|  |  | E1 | 3016 | 23 | 516 | 48% | 3032 | 52% |