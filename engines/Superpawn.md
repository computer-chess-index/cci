# Engine: Superpawn

Author: John Byrd

Home: https://github.com/johnwbyrd/superpawn

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3151<sub>(+194) | 3375<sub>(+116) | 3426<sub>(+91) |  |
| 1.9.1 | 2026-10-18 | 2957<sub>(+210) | 3259<sub>(+188) | 3335<sub>(+198) |  |
| 1.9.0 | 2026-10-16 | 2747 | 3071 | 3137 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3191<sub>(+140) | 3383<sub>(+82) | 3461<sub>(+116) |  |
| 1.9.1 | 2026-10-18 | 3051<sub>(+181) | 3301<sub>(+150) | 3345<sub>(+131) |  |
| 1.9.0 | 2026-10-16 | 2870 | 3151 | 3214 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.0 | 2026-10-16 | 2870 | 3151 | 3214 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Superpawn+<version>&body=###%20Engine%20name%0ASuperpawn%0A%0A###%20Version%0A1.9.2" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 07:27:19

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.9.0", "1.9.1", "1.9.2"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2747, 2957, 3151]
  line "E1: LTC (60.0+0.60s)" [3071, 3259, 3375]
  line "E1: VLTC (2m24s+1.12s)" [3137, 3335, 3426]
  line "P1: STC (8.0+0.08s)" [2870, 3051, 3191]
  line "P1: LTC (60.0+0.60s)" [3151, 3301, 3383]
  line "P1: VLTC (2m24s+1.12s)" [3214, 3345, 3461]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3461 | 29 | 282 | 53% | 3440 | 76% |
|  |  | E1 | 3426 | 29 | 294 | 51% | 3417 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3383 | 36 | 184 | 51% | 3375 | 76% |
|  |  | E1 | 3375 | 24 | 430 | 53% | 3357 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3191 | 29 | 310 | 50% | 3189 | 62% |
|  |  | E1 | 3151 | 27 | 374 | 53% | 3132 | 56% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3335 | 27 | 374 | 52% | 3322 | 64% |
|  |  | P1 | 3345 | 35 | 214 | 52% | 3335 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3259 | 29 | 326 | 52% | 3243 | 56% |
|  |  | P1 | 3301 | 32 | 268 | 49% | 3312 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3051 | 39 | 196 | 50% | 3052 | 45% |
|  |  | E1 | 2957 | 27 | 420 | 53% | 2932 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3214 | 43 | 194 | 60% | 2981 | 39% |
|  |  | E1 | 3137 | 34 | 292 | 55% | 2984 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3151 | 50 | 150 | 62% | 2836 | 32% |
|  |  | E1 | 3071 | 42 | 214 | 62% | 2784 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2870 | 47 | 176 | 58% | 2650 | 26% |
|  |  | E1 | 2747 | 42 | 220 | 61% | 2500 | 26% |