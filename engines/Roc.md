# Engine: Roc

Author: Tom Hyer

Home: https://github.com/TomHyer/Roc

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2577<sub>(-78) | 2878<sub>(-11) | 2994<sub>(+10) |  |
| 1.12 | 2026-11-19 | 2655<sub>(+2) | 2889<sub>(-47) | 2984<sub>(-12) |  |
| 1.11 | 2026-05-11 | 2653<sub>(-78) | 2936<sub>(+62) | 2996<sub>(+14) |  |
| 1.10 | 2026-02-21 | 2731 | 2874 | 2982 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2647<sub>(-35) | 2913<sub>(-11) | 2963<sub>(-89) |  |
| 1.12 | 2026-11-19 | 2682<sub>(+9) | 2924<sub>(-39) | 3052<sub>(+20) |  |
| 1.11 | 2026-05-11 | 2673<sub>(-16) | 2963<sub>(-57) | 3032<sub>(-28) |  |
| 1.10 | 2026-02-21 | 2689 | 3020 | 3060 |  |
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

Generated: 2026-12-05 05:42:48

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.10", "1.11", "1.12", "1.12.1"]
  y-axis "Elo Rating" 2500 --> 3100
  line "E1: STC (8.0+0.08s)" [2731, 2653, 2655, 2577]
  line "E1: LTC (60.0+0.60s)" [2874, 2936, 2889, 2878]
  line "E1: VLTC (2m24s+1.12s)" [2982, 2996, 2984, 2994]
  line "P1: STC (8.0+0.08s)" [2689, 2673, 2682, 2647]
  line "P1: LTC (60.0+0.60s)" [3020, 2963, 2924, 2913]
  line "P1: VLTC (2m24s+1.12s)" [3060, 3032, 3052, 2963]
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
| 1.12.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2994 | 39 | 204 | 50% | 2996 | 38% |
|  |  | P1 | 2963 | 36 | 256 | 47% | 2994 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2878 | 34 | 280 | 50% | 2876 | 29% |
|  |  | P1 | 2913 | 34 | 280 | 52% | 2898 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2577 | 35 | 280 | 49% | 2591 | 28% |
|  |  | P1 | 2647 | 32 | 356 | 57% | 2577 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.12 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3052 | 47 | 130 | 53% | 3033 | 45% |
|  |  | E1 | 2984 | 38 | 224 | 50% | 2988 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2924 | 46 | 156 | 47% | 2946 | 31% |
|  |  | E1 | 2889 | 34 | 278 | 50% | 2888 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2682 | 44 | 160 | 51% | 2674 | 34% |
|  |  | E1 | 2655 | 35 | 272 | 54% | 2623 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.11 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2996 | 28 | 410 | 51% | 2974 | 34% |
|  |  | T1 | 3048 | 25 | 512 | 50% | 3052 | 39% |
|  |  | P1 | 3032 | 34 | 272 | 50% | 3011 | 39% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2936 | 28 | 402 | 50% | 2939 | 36% |
|  |  | T1 | 2958 | 25 | 520 | 52% | 2942 | 38% |
|  |  | P1 | 2963 | 35 | 246 | 49% | 2973 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2731 | 25 | 498 | 49% | 2743 | 37% |
|  |  | P1 | 2673 | 33 | 306 | 44% | 2739 | 29% |
|  |  | E1 | 2653 | 30 | 378 | 46% | 2680 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.10 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3038 | 26 | 454 | 52% | 3023 | 40% |
|  |  | P1 | 3060 | 80 | 54 | 51% | 3060 | 24% |
|  |  | E1 | 2982 | 59 | 104 | 58% | 2842 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2966 | 28 | 386 | 50% | 2966 | 41% |
|  |  | P1 | 3020 | 88 | 60 | 63% | 2782 | 22% |
|  |  | E1 | 2874 | 57 | 96 | 53% | 2846 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2746 | 27 | 446 | 53% | 2709 | 38% |
|  |  | P1 | 2689 | 72 | 64 | 54% | 2650 | 27% |
|  |  | E1 | 2731 | 59 | 96 | 47% | 2753 | 28% |