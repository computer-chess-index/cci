# Engine: Sloth

Author: William Sjolund

Home: https://github.com/Williamguttn/Sloth

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2874<sub>(+274) | 3162<sub>(+226) | 3298<sub>(+246) |  |
| 2.4 | 2026-10-09 | 2600<sub>(+200) | 2936<sub>(+67) | 3052<sub>(+93) |  |
| 2.3 | 2026-09-22 | 2400<sub>(+60) | 2869<sub>(+106) | 2959<sub>(+74) |  |
| 2.2 | 2026-08-28 | 2340 | 2763 | 2885 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2988<sub>(+316) | 3229<sub>(+231) | 3291<sub>(+255) |  |
| 2.4 | 2026-10-09 | 2672<sub>(+89) | 2998<sub>(+6) | 3036<sub>(+5) |  |
| 2.3 | 2026-09-22 | 2583<sub>(+79) | 2992<sub>(+123) | 3031<sub>(+107) |  |
| 2.2 | 2026-08-28 | 2504 | 2869 | 2924 |  |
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

Generated: 2026-12-07 07:22:09

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2", "2.3", "2.4", "2.5"]
  y-axis "Elo Rating" 2300 --> 3300
  line "E1: STC (8.0+0.08s)" [2340, 2400, 2600, 2874]
  line "E1: LTC (60.0+0.60s)" [2763, 2869, 2936, 3162]
  line "E1: VLTC (2m24s+1.12s)" [2885, 2959, 3052, 3298]
  line "P1: STC (8.0+0.08s)" [2504, 2583, 2672, 2988]
  line "P1: LTC (60.0+0.60s)" [2869, 2992, 2998, 3229]
  line "P1: VLTC (2m24s+1.12s)" [2924, 3031, 3036, 3291]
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
| 2.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3291 | 36 | 196 | 52% | 3279 | 66% |
|  |  | E1 | 3298 | 29 | 324 | 51% | 3289 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3229 | 33 | 244 | 51% | 3220 | 58% |
|  |  | E1 | 3162 | 28 | 352 | 51% | 3154 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2988 | 34 | 246 | 52% | 2967 | 49% |
|  |  | E1 | 2874 | 31 | 334 | 54% | 2840 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3036 | 37 | 206 | 48% | 3058 | 53% |
|  |  | E1 | 3052 | 31 | 296 | 50% | 3054 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2998 | 37 | 212 | 51% | 2996 | 49% |
|  |  | E1 | 2936 | 32 | 306 | 50% | 2930 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2672 | 35 | 248 | 51% | 2666 | 40% |
|  |  | E1 | 2600 | 32 | 308 | 51% | 2584 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3031 | 38 | 194 | 48% | 3048 | 52% |
|  |  | E1 | 2959 | 29 | 358 | 51% | 2957 | 47% |
|  |  | T1 | 3021 | 36 | 218 | 51% | 3011 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2992 | 36 | 228 | 50% | 2992 | 46% |
|  |  | E1 | 2869 | 32 | 288 | 50% | 2869 | 43% |
|  |  | T1 | 2962 | 37 | 210 | 51% | 2958 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2583 | 44 | 176 | 48% | 2607 | 28% |
|  |  | E1 | 2400 | 37 | 240 | 47% | 2426 | 30% |
|  |  | T1 | 2579 | 42 | 190 | 48% | 2596 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2885 | 33 | 282 | 47% | 2908 | 43% |
|  |  | T1 | 2982 | 33 | 280 | 51% | 2965 | 43% |
|  |  | P1 | 2924 | 38 | 208 | 47% | 2939 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2763 | 34 | 274 | 46% | 2788 | 39% |
|  |  | T1 | 2881 | 35 | 246 | 53% | 2853 | 46% |
|  |  | P1 | 2869 | 39 | 194 | 49% | 2874 | 46% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2340 | 35 | 280 | 41% | 2427 | 29% |
|  |  | T1 | 2543 | 33 | 304 | 48% | 2560 | 31% |
|  |  | P1 | 2504 | 44 | 180 | 50% | 2503 | 26% |