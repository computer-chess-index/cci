# Engine: Roc

Author: Tom Hyer

Home: https://github.com/TomHyer/Roc

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2631<sub>(-69) | 2927<sub>(-3) | 3044<sub>(+5) |  |
| 1.12 | 2026-11-19 | 2700<sub>(-1) | 2930<sub>(-54) | 3039<sub>(-5) |  |
| 1.11 | 2026-05-11 | 2701<sub>(-79) | 2984<sub>(+63) | 3044<sub>(+12) |  |
| 1.10 | 2026-02-21 | 2780 | 2921 | 3032 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2599<sub>(-90) | 2877<sub>(-82) | 2979<sub>(-75) |  |
| 1.12 | 2026-11-19 | 2689<sub>(+16) | 2959<sub>(-4) | 3054<sub>(+22) |  |
| 1.11 | 2026-05-11 | 2673<sub>(-15) | 2963<sub>(-56) | 3032<sub>(-30) |  |
| 1.10 | 2026-02-21 | 2688 | 3019 | 3062 |  |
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

Generated: 2026-11-30 05:42:37

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.10", "1.11", "1.12", "1.12.1"]
  y-axis "Elo Rating" 2500 --> 3100
  line "E1: STC (8.0+0.08s)" [2780, 2701, 2700, 2631]
  line "E1: LTC (60.0+0.60s)" [2921, 2984, 2930, 2927]
  line "E1: VLTC (2m24s+1.12s)" [3032, 3044, 3039, 3044]
  line "P1: STC (8.0+0.08s)" [2688, 2673, 2689, 2599]
  line "P1: LTC (60.0+0.60s)" [3019, 2963, 2959, 2877]
  line "P1: VLTC (2m24s+1.12s)" [3062, 3032, 3054, 2979]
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
| 1.12.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2979 | 42 | 182 | 47% | 3008 | 34% |
|  |  | E1 | 3044 | 41 | 188 | 50% | 3046 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2877 | 47 | 140 | 49% | 2886 | 36% |
|  |  | E1 | 2927 | 36 | 256 | 50% | 2923 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2599 | 44 | 188 | 57% | 2523 | 24% |
|  |  | E1 | 2631 | 37 | 244 | 49% | 2641 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.12 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3039 | 42 | 188 | 50% | 3039 | 31% |
|  |  | P1 | 3054 | 47 | 130 | 53% | 3035 | 45% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2959 | 52 | 116 | 51% | 2946 | 35% |
|  |  | E1 | 2930 | 35 | 254 | 49% | 2935 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2689 | 47 | 144 | 52% | 2672 | 33% |
|  |  | E1 | 2700 | 35 | 268 | 53% | 2672 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.11 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3048 | 25 | 512 | 50% | 3052 | 39% |
|  |  | P1 | 3032 | 34 | 272 | 50% | 3011 | 39% |
|  |  | E1 | 3044 | 28 | 410 | 51% | 3024 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2958 | 25 | 520 | 52% | 2942 | 38% |
|  |  | P1 | 2963 | 35 | 246 | 49% | 2973 | 40% |
|  |  | E1 | 2984 | 28 | 402 | 50% | 2988 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2731 | 25 | 498 | 49% | 2743 | 37% |
|  |  | P1 | 2673 | 33 | 306 | 44% | 2738 | 29% |
|  |  | E1 | 2701 | 30 | 378 | 46% | 2727 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.10 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3032 | 59 | 104 | 58% | 2893 | 31% |
|  |  | T1 | 3038 | 26 | 454 | 52% | 3023 | 40% |
|  |  | P1 | 3062 | 80 | 54 | 51% | 3060 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2921 | 57 | 96 | 53% | 2894 | 38% |
|  |  | T1 | 2966 | 28 | 386 | 50% | 2966 | 41% |
|  |  | P1 | 3019 | 88 | 60 | 63% | 2781 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2780 | 59 | 96 | 47% | 2801 | 28% |
|  |  | T1 | 2746 | 27 | 446 | 53% | 2709 | 38% |
|  |  | P1 | 2688 | 72 | 64 | 54% | 2650 | 27% |