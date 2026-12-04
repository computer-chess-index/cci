# Engine: Rose

Author: 

Home: https://github.com/87flowers/Rose

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3197<sub>(+134) | 3429<sub>(+96) | 3476<sub>(+60) |  |
| 1.0.0 | 2026-06-27 | 3063 | 3333 | 3416 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3210<sub>(+114) | 3410<sub>(+86) | 3494<sub>(+95) |  |
| 1.0.0 | 2026-06-27 | 3096 | 3324 | 3399 |  |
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

Generated: 2026-12-04 05:43:01

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3063, 3197]
  line "E1: LTC (60.0+0.60s)" [3333, 3429]
  line "E1: VLTC (2m24s+1.12s)" [3416, 3476]
  line "P1: STC (8.0+0.08s)" [3096, 3210]
  line "P1: LTC (60.0+0.60s)" [3324, 3410]
  line "P1: VLTC (2m24s+1.12s)" [3399, 3494]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3494 | 54 | 84 | 55% | 3459 | 71% |
|  |  | E1 | 3476 | 33 | 224 | 51% | 3468 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3410 | 41 | 148 | 53% | 3390 | 74% |
|  |  | E1 | 3429 | 33 | 228 | 51% | 3422 | 72% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3210 | 47 | 116 | 52% | 3194 | 63% |
|  |  | E1 | 3197 | 34 | 242 | 51% | 3191 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3406 | 25 | 390 | 49% | 3411 | 71% |
|  |  | P1 | 3399 | 34 | 224 | 50% | 3398 | 66% |
|  |  | E1 | 3416 | 24 | 442 | 50% | 3418 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3352 | 27 | 346 | 50% | 3347 | 65% |
|  |  | P1 | 3324 | 26 | 382 | 48% | 3337 | 66% |
|  |  | E1 | 3333 | 23 | 490 | 48% | 3345 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3121 | 28 | 364 | 50% | 3112 | 57% |
|  |  | P1 | 3096 | 32 | 284 | 47% | 3120 | 49% |
|  |  | E1 | 3063 | 23 | 516 | 48% | 3081 | 52% |