# Engine: Sloth

Author: William Sjolund

Home: https://github.com/Williamguttn/Sloth

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2919<sub>(+273) | 3208<sub>(+227) | 3343<sub>(+245) |  |
| 2.4 | 2026-10-09 | 2646<sub>(+193) | 2981<sub>(+65) | 3098<sub>(+93) |  |
| 2.3 | 2026-09-22 | 2453<sub>(+69) | 2916<sub>(+109) | 3005<sub>(+75) |  |
| 2.2 | 2026-08-28 | 2384 | 2807 | 2930 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2982<sub>(+316) | 3224<sub>(+231) | 3286<sub>(+258) |  |
| 2.4 | 2026-10-09 | 2666<sub>(+82) | 2993<sub>(+11) | 3028<sub>(+7) |  |
| 2.3 | 2026-09-22 | 2584<sub>(+84) | 2982<sub>(+119) | 3021<sub>(+102) |  |
| 2.2 | 2026-08-28 | 2500 | 2863 | 2919 |  |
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

Generated: 2026-12-04 05:43:44

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2", "2.3", "2.4", "2.5"]
  y-axis "Elo Rating" 2300 --> 3400
  line "E1: STC (8.0+0.08s)" [2384, 2453, 2646, 2919]
  line "E1: LTC (60.0+0.60s)" [2807, 2916, 2981, 3208]
  line "E1: VLTC (2m24s+1.12s)" [2930, 3005, 3098, 3343]
  line "P1: STC (8.0+0.08s)" [2500, 2584, 2666, 2982]
  line "P1: LTC (60.0+0.60s)" [2863, 2982, 2993, 3224]
  line "P1: VLTC (2m24s+1.12s)" [2919, 3021, 3028, 3286]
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
|  |  | E1 | 3343 | 29 | 324 | 51% | 3335 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3224 | 33 | 244 | 51% | 3213 | 58% |
|  |  | E1 | 3208 | 28 | 352 | 51% | 3200 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2982 | 35 | 242 | 52% | 2961 | 48% |
|  |  | E1 | 2919 | 31 | 334 | 54% | 2884 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3098 | 31 | 296 | 50% | 3100 | 49% |
|  |  | P1 | 3028 | 37 | 206 | 48% | 3050 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2981 | 32 | 306 | 50% | 2974 | 41% |
|  |  | P1 | 2993 | 37 | 212 | 51% | 2989 | 49% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2666 | 35 | 248 | 51% | 2660 | 40% |
|  |  | E1 | 2646 | 32 | 308 | 51% | 2630 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3021 | 36 | 218 | 51% | 3011 | 55% |
|  |  | P1 | 3021 | 38 | 192 | 48% | 3042 | 52% |
|  |  | E1 | 3005 | 30 | 318 | 51% | 3000 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2962 | 37 | 210 | 51% | 2958 | 47% |
|  |  | P1 | 2982 | 36 | 222 | 50% | 2985 | 46% |
|  |  | E1 | 2916 | 33 | 280 | 51% | 2912 | 43% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2579 | 42 | 190 | 48% | 2596 | 29% |
|  |  | P1 | 2584 | 45 | 166 | 48% | 2603 | 28% |
|  |  | E1 | 2453 | 38 | 228 | 48% | 2475 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2982 | 33 | 280 | 51% | 2965 | 43% |
|  |  | P1 | 2919 | 38 | 208 | 47% | 2934 | 47% |
|  |  | E1 | 2930 | 33 | 282 | 47% | 2952 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2881 | 35 | 246 | 53% | 2853 | 46% |
|  |  | P1 | 2863 | 39 | 194 | 49% | 2869 | 46% |
|  |  | E1 | 2807 | 34 | 274 | 46% | 2831 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2543 | 33 | 304 | 48% | 2560 | 31% |
|  |  | P1 | 2500 | 44 | 180 | 50% | 2498 | 26% |
|  |  | E1 | 2384 | 35 | 280 | 41% | 2472 | 29% |