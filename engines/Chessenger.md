# Engine: Chessenger

Author: Dariusz Domagała

Home: https://github.com/chessengeriadoteu/chessenger

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3140<sub>(+86) | 3463<sub>(+42) | 3542<sub>(+59) |  |
| 3.6 | 2026-11-01 | 3054<sub>(+164) | 3421<sub>(+146) | 3483<sub>(+115) |  |
| 3.1 | 2026-10-21 | 2890<sub>(+71) | 3275<sub>(+5) | 3368<sub>(-6) |  |
| 3.0 | 2026-10-17 | 2819<sub>(+251) | 3270<sub>(+157) | 3374<sub>(+204) |  |
| 2.9.5 | 2026-10-15 | 2568<sub>(+193) | 3113<sub>(+183) | 3170<sub>(+165) |  |
| 1.6 | 2026-10-07 | 2375 | 2930 | 3005 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3173<sub>(+42) | 3470<sub>(+56) | 3528<sub>(+57) |  |
| 3.6 | 2026-11-01 | 3131<sub>(+230) | 3414<sub>(+121) | 3471<sub>(+103) |  |
| 3.1 | 2026-10-21 | 2901<sub>(+12) | 3293<sub>(+44) | 3368<sub>(+15) |  |
| 3.0 | 2026-10-17 | 2889<sub>(+194) | 3249<sub>(+152) | 3353<sub>(+162) |  |
| 2.9.5 | 2026-10-15 | 2695<sub>(+315) | 3097<sub>(+208) | 3191<sub>(+205) |  |
| 1.6 | 2026-10-07 | 2380 | 2889 | 2986 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6 | 2026-10-07 | 2380 | 2889 | 2986 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Chessenger+<version>&body=###%20Engine%20name%0AChessenger%0A%0A###%20Version%0A4.2" target="_blank">Submit new version</a>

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

Generated: 2026-11-29 05:37:21

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.6", "2.9.5", "3.0", "3.1", "3.6", "4.2"]
  y-axis "Elo Rating" 2300 --> 3600
  line "E1: STC (8.0+0.08s)" [2375, 2568, 2819, 2890, 3054, 3140]
  line "E1: LTC (60.0+0.60s)" [2930, 3113, 3270, 3275, 3421, 3463]
  line "E1: VLTC (2m24s+1.12s)" [3005, 3170, 3374, 3368, 3483, 3542]
  line "P1: STC (8.0+0.08s)" [2380, 2695, 2889, 2901, 3131, 3173]
  line "P1: LTC (60.0+0.60s)" [2889, 3097, 3249, 3293, 3414, 3470]
  line "P1: VLTC (2m24s+1.12s)" [2986, 3191, 3353, 3368, 3471, 3528]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3528 | 53 | 84 | 51% | 3521 | 81% |
|  |  | E1 | 3542 | 35 | 194 | 51% | 3534 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3470 | 40 | 148 | 53% | 3448 | 81% |
|  |  | E1 | 3463 | 37 | 180 | 50% | 3464 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3173 | 40 | 172 | 50% | 3171 | 58% |
|  |  | E1 | 3140 | 34 | 248 | 51% | 3131 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3483 | 29 | 284 | 53% | 3463 | 75% |
|  |  | P1 | 3471 | 36 | 184 | 52% | 3453 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3421 | 26 | 358 | 52% | 3409 | 73% |
|  |  | P1 | 3414 | 36 | 184 | 52% | 3403 | 75% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3054 | 30 | 314 | 52% | 3040 | 51% |
|  |  | P1 | 3131 | 37 | 200 | 51% | 3119 | 55% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3368 | 29 | 300 | 54% | 3340 | 68% |
|  |  | E1 | 3368 | 29 | 306 | 52% | 3351 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3293 | 34 | 232 | 50% | 3295 | 62% |
|  |  | E1 | 3275 | 34 | 224 | 50% | 3279 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2901 | 50 | 116 | 47% | 2930 | 47% |
|  |  | E1 | 2890 | 33 | 284 | 49% | 2894 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3353 | 46 | 122 | 50% | 3355 | 68% |
|  |  | E1 | 3374 | 31 | 270 | 50% | 3372 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3249 | 49 | 106 | 56% | 3204 | 69% |
|  |  | E1 | 3270 | 31 | 274 | 49% | 3279 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2889 | 52 | 116 | 57% | 2831 | 38% |
|  |  | E1 | 2819 | 41 | 174 | 53% | 2789 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.9.5 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3170 | 34 | 244 | 50% | 3171 | 48% |
|  |  | P1 | 3191 | 37 | 196 | 52% | 3178 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3113 | 41 | 168 | 51% | 3102 | 50% |
|  |  | P1 | 3097 | 50 | 118 | 54% | 3065 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2695 | 41 | 196 | 53% | 2665 | 34% |
|  |  | E1 | 2568 | 37 | 254 | 55% | 2522 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3005 | 43 | 168 | 55% | 2938 | 43% |
|  |  | P1 | 2986 | 50 | 130 | 55% | 2921 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2930 | 40 | 218 | 57% | 2784 | 35% |
|  |  | P1 | 2889 | 57 | 116 | 63% | 2620 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2375 | 46 | 184 | 57% | 2253 | 23% |
|  |  | P1 | 2380 | 62 | 90 | 43% | 2444 | 24% |