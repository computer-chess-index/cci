# Engine: Roc

Author: Tom Hyer

Home: https://github.com/TomHyer/Roc

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2627<sub>(-73) | 2924<sub>(-10) | 3040<sub>(+15) |  |
| 1.12 | 2026-11-19 | 2700<sub>(+3) | 2934<sub>(-47) | 3025<sub>(-17) |  |
| 1.11 | 2026-05-11 | 2697<sub>(-79) | 2981<sub>(+62) | 3042<sub>(+15) |  |
| 1.10 | 2026-02-21 | 2776 | 2919 | 3027 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.12.1 | 2026-11-21 | 2650<sub>(-35) | 2911<sub>(-13) | 2962<sub>(-88) |  |
| 1.12 | 2026-11-19 | 2685<sub>(+15) | 2924<sub>(-37) | 3050<sub>(+21) |  |
| 1.11 | 2026-05-11 | 2670<sub>(-17) | 2961<sub>(-56) | 3029<sub>(-30) |  |
| 1.10 | 2026-02-21 | 2687 | 3017 | 3059 |  |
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

Generated: 2026-12-04 05:42:53

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.10", "1.11", "1.12", "1.12.1"]
  y-axis "Elo Rating" 2600 --> 3100
  line "E1: STC (8.0+0.08s)" [2776, 2697, 2700, 2627]
  line "E1: LTC (60.0+0.60s)" [2919, 2981, 2934, 2924]
  line "E1: VLTC (2m24s+1.12s)" [3027, 3042, 3025, 3040]
  line "P1: STC (8.0+0.08s)" [2687, 2670, 2685, 2650]
  line "P1: LTC (60.0+0.60s)" [3017, 2961, 2924, 2911]
  line "P1: VLTC (2m24s+1.12s)" [3059, 3029, 3050, 2962]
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
| 1.12.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2962 | 36 | 256 | 47% | 2992 | 33% |
|  |  | E1 | 3040 | 39 | 200 | 50% | 3042 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2911 | 34 | 280 | 52% | 2896 | 33% |
|  |  | E1 | 2924 | 34 | 280 | 50% | 2921 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2650 | 32 | 348 | 58% | 2573 | 24% |
|  |  | E1 | 2627 | 36 | 256 | 49% | 2637 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.12 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3025 | 38 | 220 | 49% | 3033 | 34% |
|  |  | P1 | 3050 | 47 | 130 | 53% | 3031 | 45% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2934 | 34 | 278 | 50% | 2932 | 36% |
|  |  | P1 | 2924 | 47 | 144 | 48% | 2944 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2685 | 46 | 152 | 52% | 2672 | 34% |
|  |  | E1 | 2700 | 35 | 272 | 54% | 2669 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.11 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3048 | 25 | 512 | 50% | 3052 | 39% |
|  |  | P1 | 3029 | 34 | 272 | 50% | 3008 | 39% |
|  |  | E1 | 3042 | 28 | 410 | 51% | 3020 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2958 | 25 | 520 | 52% | 2942 | 38% |
|  |  | P1 | 2961 | 35 | 246 | 49% | 2970 | 40% |
|  |  | E1 | 2981 | 28 | 402 | 50% | 2985 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2731 | 25 | 498 | 49% | 2743 | 37% |
|  |  | P1 | 2670 | 33 | 306 | 44% | 2735 | 29% |
|  |  | E1 | 2697 | 30 | 378 | 46% | 2724 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.10 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3059 | 80 | 54 | 51% | 3059 | 24% |
|  |  | E1 | 3027 | 59 | 104 | 58% | 2888 | 31% |
|  |  | T1 | 3038 | 26 | 454 | 52% | 3023 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2919 | 57 | 96 | 53% | 2890 | 38% |
|  |  | T1 | 2966 | 28 | 386 | 50% | 2966 | 41% |
|  |  | P1 | 3017 | 88 | 60 | 63% | 2780 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2776 | 59 | 96 | 47% | 2799 | 28% |
|  |  | T1 | 2746 | 27 | 446 | 53% | 2709 | 38% |
|  |  | P1 | 2687 | 72 | 64 | 54% | 2647 | 27% |