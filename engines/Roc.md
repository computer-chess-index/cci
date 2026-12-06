# Engine: Roc

Author: Tom Hyer

Home: https://github.com/TomHyer/Roc

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2574<sub>(-79) | 2878<sub>(-7) | 2993<sub>(+11) |  |
| 1.12 | 2026-11-19 | 2653<sub>(+2) | 2885<sub>(-50) | 2982<sub>(-12) |  |
| 1.11 | 2026-05-11 | 2651<sub>(-77) | 2935<sub>(+62) | 2994<sub>(+13) |  |
| 1.10 | 2026-02-21 | 2728 | 2873 | 2981 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2642<sub>(-35) | 2908<sub>(-12) | 2959<sub>(-89) |  |
| 1.12 | 2026-11-19 | 2677<sub>(+9) | 2920<sub>(-38) | 3048<sub>(+20) |  |
| 1.11 | 2026-05-11 | 2668<sub>(-14) | 2958<sub>(-57) | 3028<sub>(-27) |  |
| 1.10 | 2026-02-21 | 2682 | 3015 | 3055 |  |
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

Generated: 2026-12-06 09:47:31

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.10", "1.11", "1.12", "1.12.1"]
  y-axis "Elo Rating" 2500 --> 3100
  line "E1: STC (8.0+0.08s)" [2728, 2651, 2653, 2574]
  line "E1: LTC (60.0+0.60s)" [2873, 2935, 2885, 2878]
  line "E1: VLTC (2m24s+1.12s)" [2981, 2994, 2982, 2993]
  line "P1: STC (8.0+0.08s)" [2682, 2668, 2677, 2642]
  line "P1: LTC (60.0+0.60s)" [3015, 2958, 2920, 2908]
  line "P1: VLTC (2m24s+1.12s)" [3055, 3028, 3048, 2959]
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
| 1.12.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2959 | 36 | 256 | 47% | 2989 | 33% |
|  |  | E1 | 2993 | 38 | 208 | 50% | 2994 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2908 | 34 | 280 | 52% | 2893 | 33% |
|  |  | E1 | 2878 | 34 | 284 | 51% | 2874 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2642 | 31 | 372 | 57% | 2574 | 25% |
|  |  | E1 | 2574 | 35 | 280 | 49% | 2588 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.12 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3048 | 47 | 130 | 53% | 3029 | 45% |
|  |  | E1 | 2982 | 37 | 228 | 50% | 2986 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2920 | 45 | 160 | 48% | 2940 | 31% |
|  |  | E1 | 2885 | 33 | 282 | 50% | 2886 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2677 | 44 | 160 | 51% | 2669 | 34% |
|  |  | E1 | 2653 | 35 | 272 | 54% | 2622 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.11 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3028 | 34 | 272 | 50% | 3006 | 39% |
|  |  | E1 | 2994 | 28 | 410 | 51% | 2974 | 34% |
|  |  | T1 | 3048 | 25 | 512 | 50% | 3052 | 39% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2958 | 35 | 246 | 49% | 2969 | 40% |
|  |  | E1 | 2935 | 28 | 402 | 50% | 2938 | 36% |
|  |  | T1 | 2958 | 25 | 520 | 52% | 2942 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2668 | 33 | 306 | 44% | 2732 | 29% |
|  |  | E1 | 2651 | 30 | 378 | 46% | 2677 | 31% |
|  |  | T1 | 2731 | 25 | 498 | 49% | 2743 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.10 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3038 | 26 | 454 | 52% | 3023 | 40% |
|  |  | P1 | 3055 | 80 | 54 | 51% | 3055 | 24% |
|  |  | E1 | 2981 | 59 | 104 | 58% | 2840 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2966 | 28 | 386 | 50% | 2966 | 41% |
|  |  | P1 | 3015 | 88 | 60 | 63% | 2777 | 22% |
|  |  | E1 | 2873 | 57 | 96 | 53% | 2844 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2746 | 27 | 446 | 53% | 2709 | 38% |
|  |  | P1 | 2682 | 72 | 64 | 54% | 2643 | 27% |
|  |  | E1 | 2728 | 59 | 96 | 47% | 2751 | 28% |