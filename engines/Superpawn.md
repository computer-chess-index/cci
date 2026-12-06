# Engine: Superpawn

Author: John Byrd

Home: https://github.com/johnwbyrd/superpawn

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3148<sub>(+194) | 3374<sub>(+118) | 3425<sub>(+93) |  |
| 1.9.1 | 2026-10-18 | 2954<sub>(+208) | 3256<sub>(+186) | 3332<sub>(+196) |  |
| 1.9.0 | 2026-10-16 | 2746 | 3070 | 3136 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3185<sub>(+143) | 3374<sub>(+79) | 3453<sub>(+116) |  |
| 1.9.1 | 2026-10-18 | 3042<sub>(+181) | 3295<sub>(+154) | 3337<sub>(+131) |  |
| 1.9.0 | 2026-10-16 | 2861 | 3141 | 3206 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.0 | 2026-10-16 | 2861 | 3141 | 3206 |  |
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

Generated: 2026-12-06 10:02:45

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.9.0", "1.9.1", "1.9.2"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2746, 2954, 3148]
  line "E1: LTC (60.0+0.60s)" [3070, 3256, 3374]
  line "E1: VLTC (2m24s+1.12s)" [3136, 3332, 3425]
  line "P1: STC (8.0+0.08s)" [2861, 3042, 3185]
  line "P1: LTC (60.0+0.60s)" [3141, 3295, 3374]
  line "P1: VLTC (2m24s+1.12s)" [3206, 3337, 3453]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3453 | 30 | 278 | 53% | 3430 | 76% |
|  |  | E1 | 3425 | 29 | 290 | 51% | 3416 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3374 | 37 | 176 | 51% | 3366 | 75% |
|  |  | E1 | 3374 | 24 | 430 | 53% | 3355 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3185 | 30 | 302 | 50% | 3181 | 62% |
|  |  | E1 | 3148 | 27 | 374 | 53% | 3129 | 56% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3337 | 35 | 214 | 52% | 3326 | 63% |
|  |  | E1 | 3332 | 27 | 370 | 52% | 3320 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3295 | 32 | 260 | 49% | 3302 | 59% |
|  |  | E1 | 3256 | 29 | 326 | 52% | 3240 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3042 | 39 | 196 | 50% | 3043 | 45% |
|  |  | E1 | 2954 | 27 | 420 | 53% | 2930 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3206 | 43 | 194 | 60% | 2973 | 39% |
|  |  | E1 | 3136 | 34 | 292 | 55% | 2982 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3141 | 50 | 150 | 62% | 2827 | 32% |
|  |  | E1 | 3070 | 42 | 214 | 62% | 2781 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2861 | 47 | 176 | 58% | 2642 | 26% |
|  |  | E1 | 2746 | 42 | 220 | 61% | 2498 | 26% |