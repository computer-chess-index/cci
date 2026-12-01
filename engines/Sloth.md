# Engine: Sloth

Author: William Sjolund

Home: https://github.com/Williamguttn/Sloth

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2919<sub>(+269) | 3212<sub>(+228) | 3347<sub>(+245) |  |
| 2.4 | 2026-10-09 | 2650<sub>(+193) | 2984<sub>(+67) | 3102<sub>(+97) |  |
| 2.3 | 2026-09-22 | 2457<sub>(+70) | 2917<sub>(+106) | 3005<sub>(+73) |  |
| 2.2 | 2026-08-28 | 2387 | 2811 | 2932 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2989<sub>(+324) | 3224<sub>(+231) | 3286<sub>(+258) |  |
| 2.4 | 2026-10-09 | 2665<sub>(+89) | 2993<sub>(+18) | 3028<sub>(0) |  |
| 2.3 | 2026-09-22 | 2576<sub>(+78) | 2975<sub>(+112) | 3028<sub>(+109) |  |
| 2.2 | 2026-08-28 | 2498 | 2863 | 2919 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3 | 2026-09-22 | 2579<sub>(+36) | 2962<sub>(+81) | 3021<sub>(+39) |  |
| 2.2 | 2026-08-28 | 2543 | 2881 | 2982 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Sloth+<version>&body=###%20Engine%20name%0ASloth%0A%0A###%20Version%0A2.3" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:43:34

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2", "2.3", "2.4", "2.5"]
  y-axis "Elo Rating" 2300 --> 3400
  line "E1: STC (8.0+0.08s)" [2387, 2457, 2650, 2919]
  line "E1: LTC (60.0+0.60s)" [2811, 2917, 2984, 3212]
  line "E1: VLTC (2m24s+1.12s)" [2932, 3005, 3102, 3347]
  line "P1: STC (8.0+0.08s)" [2498, 2576, 2665, 2989]
  line "P1: LTC (60.0+0.60s)" [2863, 2975, 2993, 3224]
  line "P1: VLTC (2m24s+1.12s)" [2919, 3028, 3028, 3286]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2", "2.3"]
  y-axis "Elo Rating" 2500 --> 3100
  line "T1: STC (8.0+0.08s)" [2543, 2579]
  line "T1: LTC (60.0+0.60s)" [2881, 2962]
  line "T1: VLTC (2m24s+1.12s)" [2982, 3021]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3286 | 37 | 192 | 52% | 3272 | 66% |
|  |  | E1 | 3347 | 29 | 316 | 51% | 3337 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3224 | 33 | 244 | 51% | 3214 | 58% |
|  |  | E1 | 3212 | 28 | 352 | 51% | 3204 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2989 | 35 | 230 | 53% | 2959 | 50% |
|  |  | E1 | 2919 | 31 | 330 | 53% | 2888 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3028 | 37 | 206 | 48% | 3050 | 53% |
|  |  | E1 | 3102 | 31 | 296 | 50% | 3104 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2993 | 37 | 212 | 51% | 2990 | 49% |
|  |  | E1 | 2984 | 32 | 306 | 50% | 2977 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2665 | 35 | 248 | 51% | 2660 | 40% |
|  |  | E1 | 2650 | 32 | 308 | 51% | 2634 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3021 | 36 | 218 | 51% | 3011 | 55% |
|  |  | P1 | 3028 | 40 | 178 | 48% | 3044 | 51% |
|  |  | E1 | 3005 | 31 | 302 | 51% | 3002 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2962 | 37 | 210 | 51% | 2958 | 47% |
|  |  | P1 | 2975 | 38 | 206 | 49% | 2986 | 46% |
|  |  | E1 | 2917 | 33 | 268 | 50% | 2916 | 43% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2579 | 42 | 190 | 48% | 2596 | 29% |
|  |  | P1 | 2576 | 49 | 142 | 47% | 2606 | 30% |
|  |  | E1 | 2457 | 41 | 200 | 48% | 2481 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2982 | 33 | 280 | 51% | 2965 | 43% |
|  |  | P1 | 2919 | 38 | 208 | 47% | 2934 | 47% |
|  |  | E1 | 2932 | 33 | 282 | 47% | 2955 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2881 | 35 | 246 | 53% | 2853 | 46% |
|  |  | P1 | 2863 | 39 | 194 | 49% | 2869 | 46% |
|  |  | E1 | 2811 | 34 | 274 | 46% | 2835 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2543 | 33 | 304 | 48% | 2560 | 31% |
|  |  | P1 | 2498 | 44 | 180 | 50% | 2496 | 26% |
|  |  | E1 | 2387 | 35 | 280 | 41% | 2475 | 29% |