# Engine: Coco

Author: 

Home: https://github.com/NotKaede-11/Coco-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-11-25 | 2993<sub>(+786) | 3339<sub>(+661) | 3420<sub>(+594) |  |
| 1.5.1 | 2026-09-27 | 2207<sub>(-12) | 2678<sub>(-23) | 2826<sub>(+11) |  |
| 1.5.0 | 2026-09-14 | 2219 | 2701 | 2815 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-11-25 | 2985<sub>(+703) | 3382<sub>(+709) | 3371<sub>(+575) |  |
| 1.5.1 | 2026-09-27 | 2282<sub>(+22) | 2673<sub>(-3) | 2796<sub>(-17) |  |
| 1.5.0 | 2026-09-14 | 2260 | 2676 | 2813 |  |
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

Generated: 2026-11-30 05:37:38

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.5.0", "1.5.1", "2.0.0"]
  y-axis "Elo Rating" 2200 --> 3500
  line "E1: STC (8.0+0.08s)" [2219, 2207, 2993]
  line "E1: LTC (60.0+0.60s)" [2701, 2678, 3339]
  line "E1: VLTC (2m24s+1.12s)" [2815, 2826, 3420]
  line "P1: STC (8.0+0.08s)" [2260, 2282, 2985]
  line "P1: LTC (60.0+0.60s)" [2676, 2673, 3382]
  line "P1: VLTC (2m24s+1.12s)" [2813, 2796, 3371]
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
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3371 | 30 | 272 | 56% | 3321 | 76% |
|  |  | E1 | 3420 | 34 | 230 | 51% | 3395 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3382 | 53 | 92 | 56% | 3316 | 73% |
|  |  | E1 | 3339 | 30 | 304 | 56% | 3274 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2985 | 47 | 144 | 60% | 2874 | 45% |
|  |  | E1 | 2993 | 28 | 398 | 57% | 2920 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2811 | 41 | 190 | 49% | 2816 | 31% |
|  |  | P1 | 2796 | 32 | 330 | 45% | 2817 | 32% |
|  |  | E1 | 2826 | 29 | 394 | 48% | 2851 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2697 | 41 | 194 | 50% | 2699 | 34% |
|  |  | P1 | 2673 | 35 | 272 | 49% | 2692 | 29% |
|  |  | E1 | 2678 | 32 | 320 | 52% | 2664 | 32% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2384 | 36 | 280 | 45% | 2435 | 24% |
|  |  | P1 | 2282 | 35 | 296 | 54% | 2246 | 20% |
|  |  | E1 | 2207 | 30 | 408 | 50% | 2207 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2813 | 38 | 212 | 47% | 2847 | 40% |
|  |  | E1 | 2815 | 30 | 378 | 46% | 2854 | 31% |
|  |  | T1 | 2832 | 37 | 238 | 50% | 2824 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2676 | 35 | 276 | 47% | 2712 | 27% |
|  |  | E1 | 2701 | 32 | 332 | 47% | 2727 | 30% |
|  |  | T1 | 2728 | 35 | 260 | 50% | 2726 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2219 | 32 | 356 | 42% | 2326 | 21% |
|  |  | T1 | 2365 | 35 | 280 | 50% | 2361 | 25% |
|  |  | P1 | 2260 | 37 | 274 | 46% | 2303 | 18% |