# Engine: Coco

Author: 

Home: https://github.com/NotKaede-11/Coco-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-11-25 | 2939<sub>(+780) | 3286<sub>(+651) | 3372<sub>(+598) |  |
| 1.5.1 | 2026-09-27 | 2159<sub>(-13) | 2635<sub>(-19) | 2774<sub>(+6) |  |
| 1.5.0 | 2026-09-14 | 2172 | 2654 | 2768 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-11-25 | 3009<sub>(+725) | 3356<sub>(+679) | 3374<sub>(+573) |  |
| 1.5.1 | 2026-09-27 | 2284<sub>(+21) | 2677<sub>(-1) | 2801<sub>(-16) |  |
| 1.5.0 | 2026-09-14 | 2263 | 2678 | 2817 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.1 | 2026-09-27 | 2384<sub>(+19) | 2697<sub>(-31) | 2811<sub>(-21) |  |
| 1.5.0 | 2026-09-14 | 2365 | 2728 | 2832 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Coco+<version>&body=###%20Engine%20name%0ACoco%0A%0A###%20Version%0A1.5.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 06:03:53

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.5.0", "1.5.1", "2.0.0"]
  y-axis "Elo Rating" 2100 --> 3400
  line "E1: STC (8.0+0.08s)" [2172, 2159, 2939]
  line "E1: LTC (60.0+0.60s)" [2654, 2635, 3286]
  line "E1: VLTC (2m24s+1.12s)" [2768, 2774, 3372]
  line "P1: STC (8.0+0.08s)" [2263, 2284, 3009]
  line "P1: LTC (60.0+0.60s)" [2678, 2677, 3356]
  line "P1: VLTC (2m24s+1.12s)" [2817, 2801, 3374]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.5.0", "1.5.1"]
  y-axis "Elo Rating" 2300 --> 2900
  line "T1: STC (8.0+0.08s)" [2365, 2384]
  line "T1: LTC (60.0+0.60s)" [2728, 2697]
  line "T1: VLTC (2m24s+1.12s)" [2832, 2811]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3374 | 29 | 290 | 56% | 3326 | 77% |
|  |  | E1 | 3372 | 31 | 272 | 51% | 3351 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3356 | 31 | 256 | 50% | 3349 | 73% |
|  |  | E1 | 3286 | 27 | 352 | 55% | 3233 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2939 | 26 | 462 | 55% | 2885 | 43% |
|  |  | P1 | 3009 | 35 | 236 | 58% | 2925 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2774 | 28 | 414 | 47% | 2801 | 35% |
|  |  | T1 | 2811 | 41 | 190 | 49% | 2816 | 31% |
|  |  | P1 | 2801 | 32 | 330 | 45% | 2823 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2697 | 41 | 194 | 50% | 2699 | 34% |
|  |  | P1 | 2677 | 35 | 272 | 49% | 2696 | 29% |
|  |  | E1 | 2635 | 31 | 332 | 52% | 2615 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2384 | 36 | 280 | 45% | 2435 | 24% |
|  |  | P1 | 2284 | 34 | 304 | 54% | 2249 | 19% |
|  |  | E1 | 2159 | 30 | 416 | 50% | 2160 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2832 | 37 | 238 | 50% | 2824 | 30% |
|  |  | P1 | 2817 | 38 | 212 | 47% | 2851 | 40% |
|  |  | E1 | 2768 | 30 | 378 | 46% | 2807 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2728 | 35 | 260 | 50% | 2726 | 33% |
|  |  | P1 | 2678 | 35 | 276 | 47% | 2715 | 27% |
|  |  | E1 | 2654 | 32 | 332 | 47% | 2678 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2365 | 35 | 280 | 50% | 2361 | 25% |
|  |  | P1 | 2263 | 37 | 274 | 46% | 2306 | 18% |
|  |  | E1 | 2172 | 32 | 356 | 42% | 2279 | 21% |