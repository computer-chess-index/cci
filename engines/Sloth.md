# Engine: Sloth

Author: William Sjolund

Home: https://github.com/Williamguttn/Sloth

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2919<sub>(+269) | 3212<sub>(+228) | 3345<sub>(+244) |  |
| 2.4 | 2026-10-09 | 2650<sub>(+194) | 2984<sub>(+68) | 3101<sub>(+101) |  |
| 2.3 | 2026-09-22 | 2456<sub>(+71) | 2916<sub>(+105) | 3000<sub>(+68) |  |
| 2.2 | 2026-08-28 | 2385 | 2811 | 2932 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2990<sub>(+322) | 3224<sub>(+230) | 3289<sub>(+258) |  |
| 2.4 | 2026-10-09 | 2668<sub>(+81) | 2994<sub>(+21) | 3031<sub>(+3) |  |
| 2.3 | 2026-09-22 | 2587<sub>(+88) | 2973<sub>(+108) | 3028<sub>(+108) |  |
| 2.2 | 2026-08-28 | 2499 | 2865 | 2920 |  |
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

Generated: 2026-11-30 05:43:24

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2", "2.3", "2.4", "2.5"]
  y-axis "Elo Rating" 2300 --> 3400
  line "E1: STC (8.0+0.08s)" [2385, 2456, 2650, 2919]
  line "E1: LTC (60.0+0.60s)" [2811, 2916, 2984, 3212]
  line "E1: VLTC (2m24s+1.12s)" [2932, 3000, 3101, 3345]
  line "P1: STC (8.0+0.08s)" [2499, 2587, 2668, 2990]
  line "P1: LTC (60.0+0.60s)" [2865, 2973, 2994, 3224]
  line "P1: VLTC (2m24s+1.12s)" [2920, 3028, 3031, 3289]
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
| 2.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3289 | 37 | 192 | 52% | 3275 | 66% |
|  |  | E1 | 3345 | 29 | 308 | 51% | 3337 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3224 | 34 | 236 | 51% | 3216 | 58% |
|  |  | E1 | 3212 | 28 | 352 | 51% | 3204 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2990 | 36 | 226 | 54% | 2961 | 50% |
|  |  | E1 | 2919 | 31 | 330 | 53% | 2888 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3101 | 31 | 296 | 50% | 3102 | 49% |
|  |  | P1 | 3031 | 37 | 206 | 48% | 3051 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2994 | 37 | 212 | 51% | 2992 | 49% |
|  |  | E1 | 2984 | 32 | 306 | 50% | 2975 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2668 | 35 | 248 | 51% | 2661 | 40% |
|  |  | E1 | 2650 | 32 | 308 | 51% | 2634 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3021 | 36 | 218 | 51% | 3011 | 55% |
|  |  | P1 | 3028 | 40 | 176 | 48% | 3047 | 51% |
|  |  | E1 | 3000 | 32 | 290 | 50% | 3002 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2962 | 37 | 210 | 51% | 2958 | 47% |
|  |  | P1 | 2973 | 39 | 186 | 48% | 2989 | 49% |
|  |  | E1 | 2916 | 35 | 252 | 50% | 2916 | 43% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2579 | 42 | 190 | 48% | 2596 | 29% |
|  |  | P1 | 2587 | 50 | 134 | 48% | 2607 | 29% |
|  |  | E1 | 2456 | 41 | 200 | 48% | 2480 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2982 | 33 | 280 | 51% | 2965 | 43% |
|  |  | P1 | 2920 | 38 | 208 | 47% | 2935 | 47% |
|  |  | E1 | 2932 | 33 | 282 | 47% | 2955 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2881 | 35 | 246 | 53% | 2853 | 46% |
|  |  | P1 | 2865 | 39 | 194 | 49% | 2870 | 46% |
|  |  | E1 | 2811 | 34 | 274 | 46% | 2835 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2543 | 33 | 304 | 48% | 2560 | 31% |
|  |  | P1 | 2499 | 44 | 180 | 50% | 2498 | 26% |
|  |  | E1 | 2385 | 35 | 280 | 41% | 2473 | 29% |