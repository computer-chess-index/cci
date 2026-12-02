# Engine: Roc

Author: Tom Hyer

Home: https://github.com/TomHyer/Roc

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2634<sub>(-65) | 2927<sub>(-8) | 3042<sub>(+17) |  |
| 1.12 | 2026-11-19 | 2699<sub>(-1) | 2935<sub>(-49) | 3025<sub>(-18) |  |
| 1.11 | 2026-05-11 | 2700<sub>(-80) | 2984<sub>(+61) | 3043<sub>(+11) |  |
| 1.10 | 2026-02-21 | 2780 | 2923 | 3032 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2649<sub>(-35) | 2913<sub>(-27) | 2958<sub>(-90) |  |
| 1.12 | 2026-11-19 | 2684<sub>(+18) | 2940<sub>(-18) | 3048<sub>(+21) |  |
| 1.11 | 2026-05-11 | 2666<sub>(-16) | 2958<sub>(-55) | 3027<sub>(-28) |  |
| 1.10 | 2026-02-21 | 2682 | 3013 | 3055 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.11 | 2026-05-11 | 2731<sub>(-15) | 2958<sub>(-8) | 3048<sub>(+10) |  |
| 1.10 | 2026-02-21 | 2746 | 2966 | 3038 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Roc+<version>&body=###%20Engine%20name%0ARoc%0A%0A###%20Version%0A1.11" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:42:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.10", "1.11", "1.12", "1.12.1"]
  y-axis "Elo Rating" 2600 --> 3100
  line "E1: STC (8.0+0.08s)" [2780, 2700, 2699, 2634]
  line "E1: LTC (60.0+0.60s)" [2923, 2984, 2935, 2927]
  line "E1: VLTC (2m24s+1.12s)" [3032, 3043, 3025, 3042]
  line "P1: STC (8.0+0.08s)" [2682, 2666, 2684, 2649]
  line "P1: LTC (60.0+0.60s)" [3013, 2958, 2940, 2913]
  line "P1: VLTC (2m24s+1.12s)" [3055, 3027, 3048, 2958]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.10", "1.11"]
  y-axis "Elo Rating" 2700 --> 3100
  line "T1: STC (8.0+0.08s)" [2746, 2731]
  line "T1: LTC (60.0+0.60s)" [2966, 2958]
  line "T1: VLTC (2m24s+1.12s)" [3038, 3048]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.12.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2958 | 39 | 210 | 46% | 2997 | 34% |
|  |  | E1 | 3042 | 40 | 196 | 50% | 3044 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2913 | 35 | 256 | 53% | 2890 | 35% |
|  |  | E1 | 2927 | 34 | 280 | 50% | 2924 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2649 | 32 | 344 | 58% | 2568 | 25% |
|  |  | E1 | 2634 | 37 | 252 | 49% | 2639 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.12 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3048 | 47 | 130 | 53% | 3029 | 45% |
|  |  | E1 | 3025 | 40 | 204 | 49% | 3038 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2940 | 49 | 132 | 50% | 2942 | 33% |
|  |  | E1 | 2935 | 34 | 266 | 50% | 2935 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2684 | 47 | 144 | 52% | 2666 | 33% |
|  |  | E1 | 2699 | 35 | 268 | 53% | 2670 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.11 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3048 | 25 | 512 | 50% | 3052 | 39% |
|  |  | P1 | 3027 | 34 | 272 | 50% | 3005 | 39% |
|  |  | E1 | 3043 | 28 | 410 | 51% | 3023 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2958 | 25 | 520 | 52% | 2942 | 38% |
|  |  | P1 | 2958 | 35 | 246 | 49% | 2967 | 40% |
|  |  | E1 | 2984 | 28 | 402 | 50% | 2986 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2666 | 33 | 306 | 44% | 2732 | 29% |
|  |  | E1 | 2700 | 30 | 378 | 46% | 2727 | 31% |
|  |  | T1 | 2731 | 25 | 498 | 49% | 2743 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.10 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3032 | 59 | 104 | 58% | 2892 | 31% |
|  |  | T1 | 3038 | 26 | 454 | 52% | 3023 | 40% |
|  |  | P1 | 3055 | 80 | 54 | 51% | 3055 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2966 | 28 | 386 | 50% | 2966 | 41% |
|  |  | P1 | 3013 | 88 | 60 | 63% | 2776 | 22% |
|  |  | E1 | 2923 | 57 | 96 | 53% | 2894 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2746 | 27 | 446 | 53% | 2709 | 38% |
|  |  | P1 | 2682 | 72 | 64 | 54% | 2643 | 27% |
|  |  | E1 | 2780 | 59 | 96 | 47% | 2801 | 28% |