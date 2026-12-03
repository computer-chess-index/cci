# Engine: Roc

Author: Tom Hyer

Home: https://github.com/TomHyer/Roc

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2626<sub>(-74) | 2923<sub>(-9) | 3040<sub>(+19) |  |
| 1.12 | 2026-11-19 | 2700<sub>(+3) | 2932<sub>(-47) | 3021<sub>(-19) |  |
| 1.11 | 2026-05-11 | 2697<sub>(-79) | 2979<sub>(+60) | 3040<sub>(+12) |  |
| 1.10 | 2026-02-21 | 2776 | 2919 | 3028 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2649<sub>(-33) | 2911<sub>(-25) | 2959<sub>(-89) |  |
| 1.12 | 2026-11-19 | 2682<sub>(+12) | 2936<sub>(-23) | 3048<sub>(+20) |  |
| 1.11 | 2026-05-11 | 2670<sub>(-17) | 2959<sub>(-57) | 3028<sub>(-30) |  |
| 1.10 | 2026-02-21 | 2687 | 3016 | 3058 |  |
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

Generated: 2026-12-03 05:43:27

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.10", "1.11", "1.12", "1.12.1"]
  y-axis "Elo Rating" 2600 --> 3100
  line "E1: STC (8.0+0.08s)" [2776, 2697, 2700, 2626]
  line "E1: LTC (60.0+0.60s)" [2919, 2979, 2932, 2923]
  line "E1: VLTC (2m24s+1.12s)" [3028, 3040, 3021, 3040]
  line "P1: STC (8.0+0.08s)" [2687, 2670, 2682, 2649]
  line "P1: LTC (60.0+0.60s)" [3016, 2959, 2936, 2911]
  line "P1: VLTC (2m24s+1.12s)" [3058, 3028, 3048, 2959]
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
| 1.12.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2959 | 39 | 210 | 46% | 3000 | 34% |
|  |  | E1 | 3040 | 39 | 200 | 50% | 3040 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2911 | 35 | 264 | 52% | 2893 | 34% |
|  |  | E1 | 2923 | 34 | 280 | 50% | 2920 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2649 | 32 | 348 | 58% | 2572 | 24% |
|  |  | E1 | 2626 | 36 | 256 | 49% | 2635 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.12 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3021 | 39 | 208 | 49% | 3033 | 33% |
|  |  | P1 | 3048 | 47 | 130 | 53% | 3031 | 45% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2936 | 49 | 136 | 49% | 2944 | 32% |
|  |  | E1 | 2932 | 34 | 278 | 50% | 2931 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2682 | 46 | 148 | 51% | 2670 | 34% |
|  |  | E1 | 2700 | 35 | 272 | 54% | 2668 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.11 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3048 | 25 | 512 | 50% | 3052 | 39% |
|  |  | P1 | 3028 | 34 | 272 | 50% | 3006 | 39% |
|  |  | E1 | 3040 | 28 | 410 | 51% | 3020 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2958 | 25 | 520 | 52% | 2942 | 38% |
|  |  | P1 | 2959 | 35 | 246 | 49% | 2969 | 40% |
|  |  | E1 | 2979 | 28 | 402 | 50% | 2984 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2731 | 25 | 498 | 49% | 2743 | 37% |
|  |  | P1 | 2670 | 33 | 306 | 44% | 2735 | 29% |
|  |  | E1 | 2697 | 30 | 378 | 46% | 2723 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.10 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3028 | 59 | 104 | 58% | 2888 | 31% |
|  |  | T1 | 3038 | 26 | 454 | 52% | 3023 | 40% |
|  |  | P1 | 3058 | 80 | 54 | 51% | 3056 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2919 | 57 | 96 | 53% | 2890 | 38% |
|  |  | T1 | 2966 | 28 | 386 | 50% | 2966 | 41% |
|  |  | P1 | 3016 | 88 | 60 | 63% | 2778 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2776 | 59 | 96 | 47% | 2799 | 28% |
|  |  | T1 | 2746 | 27 | 446 | 53% | 2709 | 38% |
|  |  | P1 | 2687 | 72 | 64 | 54% | 2649 | 27% |