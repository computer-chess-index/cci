# Engine: Ravager

Author: Abhinav Tiwari

Home: https://github.com/erensh27/Ravager

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3355<sub>(+416) | 3598<sub>(+300) | 3640<sub>(+207) |  |
| 3.3.0 | 2026-10-09 | 2939<sub>(+405) | 3298<sub>(+319) | 3433<sub>(+320) |  |
| 2.0 | 2026-08-23 | 2534 | 2979 | 3113 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3390<sub>(+359) | 3592<sub>(+268) | 3605<sub>(+191) |  |
| 3.3.0 | 2026-10-09 | 3031<sub>(+363) | 3324<sub>(+257) | 3414<sub>(+202) |  |
| 2.0 | 2026-08-23 | 2668 | 3067 | 3212 |  |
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

Generated: 2026-11-30 05:42:17

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0", "3.3.0", "3"]
  y-axis "Elo Rating" 2500 --> 3700
  line "E1: STC (8.0+0.08s)" [2534, 2939, 3355]
  line "E1: LTC (60.0+0.60s)" [2979, 3298, 3598]
  line "E1: VLTC (2m24s+1.12s)" [3113, 3433, 3640]
  line "P1: STC (8.0+0.08s)" [2668, 3031, 3390]
  line "P1: LTC (60.0+0.60s)" [3067, 3324, 3592]
  line "P1: VLTC (2m24s+1.12s)" [3212, 3414, 3605]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3605 | 39 | 160 | 55% | 3571 | 81% |
|  |  | E1 | 3640 | 28 | 294 | 48% | 3652 | 86% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3592 | 35 | 196 | 46% | 3614 | 82% |
|  |  | E1 | 3598 | 31 | 250 | 53% | 3573 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3390 | 37 | 184 | 53% | 3364 | 71% |
|  |  | E1 | 3355 | 25 | 436 | 54% | 3322 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3433 | 31 | 252 | 50% | 3432 | 76% |
|  |  | P1 | 3414 | 41 | 150 | 53% | 3393 | 71% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3324 | 27 | 346 | 57% | 3276 | 68% |
|  |  | E1 | 3298 | 27 | 352 | 54% | 3267 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3031 | 34 | 256 | 50% | 3015 | 53% |
|  |  | E1 | 2939 | 31 | 302 | 52% | 2925 | 48% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3220 | 31 | 274 | 50% | 3218 | 64% |
|  |  | P1 | 3212 | 37 | 204 | 49% | 3222 | 54% |
|  |  | E1 | 3113 | 30 | 302 | 44% | 3163 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3109 | 30 | 302 | 50% | 3109 | 57% |
|  |  | P1 | 3067 | 39 | 184 | 48% | 3081 | 52% |
|  |  | E1 | 2979 | 30 | 322 | 42% | 3042 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2757 | 35 | 256 | 49% | 2761 | 38% |
|  |  | P1 | 2668 | 37 | 216 | 48% | 2680 | 43% |
|  |  | E1 | 2534 | 35 | 298 | 39% | 2653 | 26% |