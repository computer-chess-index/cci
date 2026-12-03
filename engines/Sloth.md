# Engine: Sloth

Author: William Sjolund

Home: https://github.com/Williamguttn/Sloth

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2917<sub>(+272) | 3208<sub>(+229) | 3343<sub>(+245) |  |
| 2.4 | 2026-10-09 | 2645<sub>(+193) | 2979<sub>(+64) | 3098<sub>(+97) |  |
| 2.3 | 2026-09-22 | 2452<sub>(+68) | 2915<sub>(+108) | 3001<sub>(+73) |  |
| 2.2 | 2026-08-28 | 2384 | 2807 | 2928 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2986<sub>(+321) | 3222<sub>(+230) | 3285<sub>(+258) |  |
| 2.4 | 2026-10-09 | 2665<sub>(+88) | 2992<sub>(+19) | 3027<sub>(+3) |  |
| 2.3 | 2026-09-22 | 2577<sub>(+78) | 2973<sub>(+111) | 3024<sub>(+107) |  |
| 2.2 | 2026-08-28 | 2499 | 2862 | 2917 |  |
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

Generated: 2026-12-03 05:44:21

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2", "2.3", "2.4", "2.5"]
  y-axis "Elo Rating" 2300 --> 3400
  line "E1: STC (8.0+0.08s)" [2384, 2452, 2645, 2917]
  line "E1: LTC (60.0+0.60s)" [2807, 2915, 2979, 3208]
  line "E1: VLTC (2m24s+1.12s)" [2928, 3001, 3098, 3343]
  line "P1: STC (8.0+0.08s)" [2499, 2577, 2665, 2986]
  line "P1: LTC (60.0+0.60s)" [2862, 2973, 2992, 3222]
  line "P1: VLTC (2m24s+1.12s)" [2917, 3024, 3027, 3285]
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
| 2.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3285 | 37 | 192 | 52% | 3271 | 66% |
|  |  | E1 | 3343 | 29 | 316 | 51% | 3333 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3222 | 33 | 244 | 51% | 3212 | 58% |
|  |  | E1 | 3208 | 28 | 352 | 51% | 3200 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2986 | 35 | 238 | 53% | 2958 | 48% |
|  |  | E1 | 2917 | 31 | 334 | 54% | 2884 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3098 | 31 | 296 | 50% | 3100 | 49% |
|  |  | P1 | 3027 | 37 | 206 | 48% | 3048 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2992 | 37 | 212 | 51% | 2988 | 49% |
|  |  | E1 | 2979 | 32 | 306 | 50% | 2973 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2665 | 35 | 248 | 51% | 2660 | 40% |
|  |  | E1 | 2645 | 32 | 308 | 51% | 2630 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3021 | 36 | 218 | 51% | 3011 | 55% |
|  |  | P1 | 3024 | 39 | 188 | 48% | 3040 | 52% |
|  |  | E1 | 3001 | 31 | 310 | 51% | 2998 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2962 | 37 | 210 | 51% | 2958 | 47% |
|  |  | P1 | 2973 | 37 | 210 | 49% | 2985 | 47% |
|  |  | E1 | 2915 | 33 | 272 | 51% | 2911 | 43% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2579 | 42 | 190 | 48% | 2596 | 29% |
|  |  | P1 | 2577 | 48 | 150 | 47% | 2604 | 28% |
|  |  | E1 | 2452 | 39 | 224 | 48% | 2475 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2982 | 33 | 280 | 51% | 2965 | 43% |
|  |  | P1 | 2917 | 38 | 208 | 47% | 2932 | 47% |
|  |  | E1 | 2928 | 33 | 282 | 47% | 2951 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2881 | 35 | 246 | 53% | 2853 | 46% |
|  |  | P1 | 2862 | 39 | 194 | 49% | 2867 | 46% |
|  |  | E1 | 2807 | 34 | 274 | 46% | 2831 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2543 | 33 | 304 | 48% | 2560 | 31% |
|  |  | P1 | 2499 | 44 | 180 | 50% | 2498 | 26% |
|  |  | E1 | 2384 | 35 | 280 | 41% | 2472 | 29% |