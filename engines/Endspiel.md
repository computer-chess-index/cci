# Engine: Endspiel

Author: Thilo Horstmann

Home: https://github.com/thilo11/endspiel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 2969<sub>(+15) | 3302<sub>(-7) | 3357<sub>(+24) |  |
| 2.3.0 | 2026-11-12 | 2954<sub>(-25) | 3309<sub>(+19) | 3333<sub>(-24) |  |
| 2.2.0 | 2026-10-30 | 2979 | 3290 | 3357 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3069<sub>(-2) | 3272<sub>(-56) | 3429<sub>(+49) |  |
| 2.3.0 | 2026-11-12 | 3071<sub>(-37) | 3328<sub>(-29) | 3380<sub>(0) |  |
| 2.2.0 | 2026-10-30 | 3108 | 3357 | 3380 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.2.0 | 2026-10-30 | 3108 | 3357 | 3380 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Endspiel+<version>&body=###%20Engine%20name%0AEndspiel%0A%0A###%20Version%0A2.4.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 06:14:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2.0", "2.3.0", "2.4.0"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [2979, 2954, 2969]
  line "E1: LTC (60.0+0.60s)" [3290, 3309, 3302]
  line "E1: VLTC (2m24s+1.12s)" [3357, 3333, 3357]
  line "P1: STC (8.0+0.08s)" [3108, 3071, 3069]
  line "P1: LTC (60.0+0.60s)" [3357, 3328, 3272]
  line "P1: VLTC (2m24s+1.12s)" [3380, 3380, 3429]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3429 | 45 | 124 | 50% | 3433 | 72% |
|  |  | E1 | 3357 | 28 | 310 | 49% | 3366 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3272 | 45 | 124 | 51% | 3263 | 72% |
|  |  | E1 | 3302 | 30 | 292 | 50% | 3303 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2969 | 34 | 244 | 50% | 2967 | 52% |
|  |  | P1 | 3069 | 44 | 136 | 51% | 3063 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3380 | 45 | 144 | 58% | 3201 | 63% |
|  |  | E1 | 3333 | 36 | 208 | 54% | 3263 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3328 | 44 | 144 | 54% | 3216 | 62% |
|  |  | E1 | 3309 | 32 | 269 | 55% | 3254 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3071 | 38 | 210 | 56% | 2998 | 46% |
|  |  | E1 | 2954 | 34 | 260 | 50% | 2950 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3357 | 41 | 148 | 50% | 3356 | 70% |
|  |  | P1 | 3380 | 116 | 16 | 50% | 3378 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3290 | 34 | 224 | 52% | 3275 | 64% |
|  |  | P1 | 3357 | 75 | 44 | 52% | 3343 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2979 | 36 | 208 | 48% | 2993 | 54% |
|  |  | P1 | 3108 | 49 | 108 | 50% | 3104 | 61% |