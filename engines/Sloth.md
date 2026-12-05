# Engine: Sloth

Author: William Sjolund

Home: https://github.com/Williamguttn/Sloth

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2873<sub>(+273) | 3162<sub>(+226) | 3297<sub>(+246) |  |
| 2.4 | 2026-10-09 | 2600<sub>(+194) | 2936<sub>(+67) | 3051<sub>(+89) |  |
| 2.3 | 2026-09-22 | 2406<sub>(+66) | 2869<sub>(+107) | 2962<sub>(+78) |  |
| 2.2 | 2026-08-28 | 2340 | 2762 | 2884 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2985<sub>(+316) | 3227<sub>(+233) | 3287<sub>(+256) |  |
| 2.4 | 2026-10-09 | 2669<sub>(+88) | 2994<sub>(+9) | 3031<sub>(+6) |  |
| 2.3 | 2026-09-22 | 2581<sub>(+78) | 2985<sub>(+120) | 3025<sub>(+104) |  |
| 2.2 | 2026-08-28 | 2503 | 2865 | 2921 |  |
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

Generated: 2026-12-05 05:43:36

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2", "2.3", "2.4", "2.5"]
  y-axis "Elo Rating" 2300 --> 3300
  line "E1: STC (8.0+0.08s)" [2340, 2406, 2600, 2873]
  line "E1: LTC (60.0+0.60s)" [2762, 2869, 2936, 3162]
  line "E1: VLTC (2m24s+1.12s)" [2884, 2962, 3051, 3297]
  line "P1: STC (8.0+0.08s)" [2503, 2581, 2669, 2985]
  line "P1: LTC (60.0+0.60s)" [2865, 2985, 2994, 3227]
  line "P1: VLTC (2m24s+1.12s)" [2921, 3025, 3031, 3287]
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
| 2.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3287 | 37 | 192 | 52% | 3274 | 66% |
|  |  | E1 | 3297 | 29 | 324 | 51% | 3287 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3227 | 33 | 244 | 51% | 3216 | 58% |
|  |  | E1 | 3162 | 28 | 352 | 51% | 3154 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2985 | 34 | 246 | 52% | 2963 | 49% |
|  |  | E1 | 2873 | 31 | 334 | 54% | 2839 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3031 | 37 | 206 | 48% | 3052 | 53% |
|  |  | E1 | 3051 | 31 | 296 | 50% | 3052 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2994 | 37 | 212 | 51% | 2992 | 49% |
|  |  | E1 | 2936 | 32 | 306 | 50% | 2928 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2669 | 35 | 248 | 51% | 2664 | 40% |
|  |  | E1 | 2600 | 32 | 308 | 51% | 2584 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3025 | 38 | 194 | 48% | 3044 | 52% |
|  |  | E1 | 2962 | 30 | 330 | 51% | 2955 | 47% |
|  |  | T1 | 3021 | 36 | 218 | 51% | 3011 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2985 | 36 | 222 | 50% | 2988 | 46% |
|  |  | E1 | 2869 | 33 | 284 | 50% | 2867 | 42% |
|  |  | T1 | 2962 | 37 | 210 | 51% | 2958 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2581 | 45 | 170 | 48% | 2606 | 27% |
|  |  | E1 | 2406 | 38 | 232 | 48% | 2429 | 30% |
|  |  | T1 | 2579 | 42 | 190 | 48% | 2596 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2884 | 33 | 282 | 47% | 2907 | 43% |
|  |  | T1 | 2982 | 33 | 280 | 51% | 2965 | 43% |
|  |  | P1 | 2921 | 38 | 208 | 47% | 2936 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2762 | 34 | 274 | 46% | 2786 | 39% |
|  |  | T1 | 2881 | 35 | 246 | 53% | 2853 | 46% |
|  |  | P1 | 2865 | 39 | 194 | 49% | 2870 | 46% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2340 | 35 | 280 | 41% | 2426 | 29% |
|  |  | T1 | 2543 | 33 | 304 | 48% | 2560 | 31% |
|  |  | P1 | 2503 | 44 | 180 | 50% | 2500 | 26% |