# Engine: Coco

Author: 

Home: https://github.com/NotKaede-11/Coco-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-11-25 | 2992<sub>(+786) | 3337<sub>(+660) | 3422<sub>(+598) |  |
| 1.5.1 | 2026-09-27 | 2206<sub>(-13) | 2677<sub>(-24) | 2824<sub>(+11) |  |
| 1.5.0 | 2026-09-14 | 2219 | 2701 | 2813 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-11-25 | 2984<sub>(+707) | 3374<sub>(+706) | 3366<sub>(+574) |  |
| 1.5.1 | 2026-09-27 | 2277<sub>(+21) | 2668<sub>(-1) | 2792<sub>(-16) |  |
| 1.5.0 | 2026-09-14 | 2256 | 2669 | 2808 |  |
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

Generated: 2026-12-02 05:37:43

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.5.0", "1.5.1", "2.0.0"]
  y-axis "Elo Rating" 2200 --> 3500
  line "E1: STC (8.0+0.08s)" [2219, 2206, 2992]
  line "E1: LTC (60.0+0.60s)" [2701, 2677, 3337]
  line "E1: VLTC (2m24s+1.12s)" [2813, 2824, 3422]
  line "P1: STC (8.0+0.08s)" [2256, 2277, 2984]
  line "P1: LTC (60.0+0.60s)" [2669, 2668, 3374]
  line "P1: VLTC (2m24s+1.12s)" [2808, 2792, 3366]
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
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3366 | 30 | 272 | 56% | 3316 | 76% |
|  |  | E1 | 3422 | 32 | 248 | 51% | 3398 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3374 | 51 | 96 | 55% | 3314 | 73% |
|  |  | E1 | 3337 | 28 | 328 | 55% | 3279 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2984 | 42 | 176 | 59% | 2889 | 48% |
|  |  | E1 | 2992 | 27 | 430 | 56% | 2927 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2811 | 41 | 190 | 49% | 2816 | 31% |
|  |  | P1 | 2792 | 32 | 330 | 45% | 2813 | 32% |
|  |  | E1 | 2824 | 28 | 398 | 48% | 2850 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2668 | 35 | 272 | 49% | 2687 | 29% |
|  |  | E1 | 2677 | 32 | 320 | 52% | 2662 | 32% |
|  |  | T1 | 2697 | 41 | 194 | 50% | 2699 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2277 | 35 | 296 | 54% | 2242 | 20% |
|  |  | E1 | 2206 | 30 | 408 | 50% | 2206 | 19% |
|  |  | T1 | 2384 | 36 | 280 | 45% | 2435 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2813 | 30 | 378 | 46% | 2853 | 31% |
|  |  | T1 | 2832 | 37 | 238 | 50% | 2824 | 30% |
|  |  | P1 | 2808 | 38 | 212 | 47% | 2842 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2701 | 32 | 332 | 47% | 2726 | 30% |
|  |  | T1 | 2728 | 35 | 260 | 50% | 2726 | 33% |
|  |  | P1 | 2669 | 35 | 276 | 47% | 2705 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2219 | 32 | 356 | 42% | 2325 | 21% |
|  |  | T1 | 2365 | 35 | 280 | 50% | 2361 | 25% |
|  |  | P1 | 2256 | 37 | 274 | 46% | 2299 | 18% |