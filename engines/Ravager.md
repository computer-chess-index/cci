# Engine: Ravager

Author: Abhinav Tiwari

Home: https://github.com/erensh27/Ravager

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3352<sub>(+413) | 3594<sub>(+292) | 3634<sub>(+204) |  |
| 3.3.0 | 2026-10-09 | 2939<sub>(+409) | 3302<sub>(+327) | 3430<sub>(+321) |  |
| 2.0 | 2026-08-23 | 2530 | 2975 | 3109 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3386<sub>(+361) | 3587<sub>(+266) | 3600<sub>(+191) |  |
| 3.3.0 | 2026-10-09 | 3025<sub>(+360) | 3321<sub>(+258) | 3409<sub>(+201) |  |
| 2.0 | 2026-08-23 | 2665 | 3063 | 3208 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-08-23 | 2757 | 3109 | 3220 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Ravager+<version>&body=###%20Engine%20name%0ARavager%0A%0A###%20Version%0A2.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-03 05:43:05

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0", "3.3.0", "3"]
  y-axis "Elo Rating" 2500 --> 3700
  line "E1: STC (8.0+0.08s)" [2530, 2939, 3352]
  line "E1: LTC (60.0+0.60s)" [2975, 3302, 3594]
  line "E1: VLTC (2m24s+1.12s)" [3109, 3430, 3634]
  line "P1: STC (8.0+0.08s)" [2665, 3025, 3386]
  line "P1: LTC (60.0+0.60s)" [3063, 3321, 3587]
  line "P1: VLTC (2m24s+1.12s)" [3208, 3409, 3600]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3600 | 38 | 164 | 55% | 3567 | 82% |
|  |  | E1 | 3634 | 28 | 298 | 48% | 3648 | 86% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3587 | 34 | 200 | 47% | 3607 | 82% |
|  |  | E1 | 3594 | 31 | 250 | 53% | 3569 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3386 | 37 | 184 | 53% | 3360 | 71% |
|  |  | E1 | 3352 | 24 | 472 | 54% | 3321 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3430 | 31 | 260 | 50% | 3428 | 77% |
|  |  | P1 | 3409 | 40 | 154 | 53% | 3390 | 71% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3321 | 27 | 358 | 56% | 3274 | 68% |
|  |  | E1 | 3302 | 26 | 372 | 54% | 3266 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3025 | 33 | 260 | 49% | 3012 | 53% |
|  |  | E1 | 2939 | 31 | 310 | 52% | 2923 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3220 | 31 | 274 | 50% | 3218 | 64% |
|  |  | P1 | 3208 | 37 | 204 | 49% | 3220 | 54% |
|  |  | E1 | 3109 | 30 | 302 | 44% | 3159 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3109 | 30 | 302 | 50% | 3109 | 57% |
|  |  | P1 | 3063 | 39 | 184 | 48% | 3077 | 52% |
|  |  | E1 | 2975 | 30 | 322 | 42% | 3038 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2757 | 35 | 256 | 49% | 2761 | 38% |
|  |  | P1 | 2665 | 37 | 216 | 48% | 2676 | 43% |
|  |  | E1 | 2530 | 35 | 298 | 39% | 2649 | 26% |