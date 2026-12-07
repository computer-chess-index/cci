# Engine: Roc

Author: Tom Hyer

Home: https://github.com/TomHyer/Roc

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2577<sub>(-77) | 2881<sub>(-7) | 2996<sub>(+12) |  |
| 1.12 | 2026-11-19 | 2654<sub>(+1) | 2888<sub>(-48) | 2984<sub>(-13) |  |
| 1.11 | 2026-05-11 | 2653<sub>(-78) | 2936<sub>(+60) | 2997<sub>(+16) |  |
| 1.10 | 2026-02-21 | 2731 | 2876 | 2981 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2650<sub>(-35) | 2917<sub>(-11) | 2967<sub>(-91) |  |
| 1.12 | 2026-11-19 | 2685<sub>(+9) | 2928<sub>(-39) | 3058<sub>(+22) |  |
| 1.11 | 2026-05-11 | 2676<sub>(-15) | 2967<sub>(-57) | 3036<sub>(-30) |  |
| 1.10 | 2026-02-21 | 2691 | 3024 | 3066 |  |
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

Generated: 2026-12-07 07:13:00

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.10", "1.11", "1.12", "1.12.1"]
  y-axis "Elo Rating" 2500 --> 3100
  line "E1: STC (8.0+0.08s)" [2731, 2653, 2654, 2577]
  line "E1: LTC (60.0+0.60s)" [2876, 2936, 2888, 2881]
  line "E1: VLTC (2m24s+1.12s)" [2981, 2997, 2984, 2996]
  line "P1: STC (8.0+0.08s)" [2691, 2676, 2685, 2650]
  line "P1: LTC (60.0+0.60s)" [3024, 2967, 2928, 2917]
  line "P1: VLTC (2m24s+1.12s)" [3066, 3036, 3058, 2967]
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
| 1.12.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2996 | 38 | 212 | 50% | 2997 | 38% |
|  |  | P1 | 2967 | 36 | 256 | 47% | 2998 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2881 | 34 | 284 | 51% | 2877 | 29% |
|  |  | P1 | 2917 | 34 | 284 | 52% | 2901 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2577 | 35 | 280 | 49% | 2591 | 28% |
|  |  | P1 | 2650 | 31 | 372 | 57% | 2583 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.12 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3058 | 47 | 130 | 53% | 3039 | 45% |
|  |  | E1 | 2984 | 37 | 228 | 50% | 2989 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2928 | 45 | 160 | 48% | 2948 | 31% |
|  |  | E1 | 2888 | 33 | 282 | 50% | 2888 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2685 | 44 | 160 | 51% | 2677 | 34% |
|  |  | E1 | 2654 | 35 | 272 | 54% | 2623 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.11 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2997 | 28 | 410 | 51% | 2975 | 34% |
|  |  | T1 | 3048 | 25 | 512 | 50% | 3052 | 39% |
|  |  | P1 | 3036 | 34 | 272 | 50% | 3015 | 39% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2936 | 28 | 402 | 50% | 2940 | 36% |
|  |  | T1 | 2958 | 25 | 520 | 52% | 2942 | 38% |
|  |  | P1 | 2967 | 35 | 246 | 49% | 2977 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2731 | 25 | 498 | 49% | 2743 | 37% |
|  |  | P1 | 2676 | 33 | 306 | 44% | 2741 | 29% |
|  |  | E1 | 2653 | 30 | 378 | 46% | 2680 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.10 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3038 | 26 | 454 | 52% | 3023 | 40% |
|  |  | P1 | 3066 | 80 | 54 | 51% | 3066 | 24% |
|  |  | E1 | 2981 | 59 | 104 | 58% | 2842 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2966 | 28 | 386 | 50% | 2966 | 41% |
|  |  | P1 | 3024 | 88 | 60 | 63% | 2785 | 22% |
|  |  | E1 | 2876 | 57 | 96 | 53% | 2847 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2746 | 27 | 446 | 53% | 2709 | 38% |
|  |  | P1 | 2691 | 72 | 64 | 54% | 2651 | 27% |
|  |  | E1 | 2731 | 59 | 96 | 47% | 2753 | 28% |