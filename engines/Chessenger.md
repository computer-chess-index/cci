# Engine: Chessenger

Author: Dariusz Domagała

Home: https://github.com/chessengeriadoteu/chessenger

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3143<sub>(+85) | 3465<sub>(+43) | 3544<sub>(+60) |  |
| 3.6 | 2026-11-01 | 3058<sub>(+166) | 3422<sub>(+146) | 3484<sub>(+114) |  |
| 3.1 | 2026-10-21 | 2892<sub>(+72) | 3276<sub>(+6) | 3370<sub>(-5) |  |
| 3.0 | 2026-10-17 | 2820<sub>(+251) | 3270<sub>(+156) | 3375<sub>(+205) |  |
| 2.9.5 | 2026-10-15 | 2569<sub>(+193) | 3114<sub>(+183) | 3170<sub>(+164) |  |
| 1.6 | 2026-10-07 | 2376 | 2931 | 3006 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3177<sub>(+44) | 3474<sub>(+61) | 3532<sub>(+61) |  |
| 3.6 | 2026-11-01 | 3133<sub>(+230) | 3413<sub>(+119) | 3471<sub>(+103) |  |
| 3.1 | 2026-10-21 | 2903<sub>(+13) | 3294<sub>(+43) | 3368<sub>(+15) |  |
| 3.0 | 2026-10-17 | 2890<sub>(+195) | 3251<sub>(+151) | 3353<sub>(+162) |  |
| 2.9.5 | 2026-10-15 | 2695<sub>(+314) | 3100<sub>(+211) | 3191<sub>(+203) |  |
| 1.6 | 2026-10-07 | 2381 | 2889 | 2988 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6 | 2026-10-07 | 2381 | 2889 | 2988 |  |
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

Generated: 2026-12-01 05:37:25

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.6", "2.9.5", "3.0", "3.1", "3.6", "4.2"]
  y-axis "Elo Rating" 2300 --> 3600
  line "E1: STC (8.0+0.08s)" [2376, 2569, 2820, 2892, 3058, 3143]
  line "E1: LTC (60.0+0.60s)" [2931, 3114, 3270, 3276, 3422, 3465]
  line "E1: VLTC (2m24s+1.12s)" [3006, 3170, 3375, 3370, 3484, 3544]
  line "P1: STC (8.0+0.08s)" [2381, 2695, 2890, 2903, 3133, 3177]
  line "P1: LTC (60.0+0.60s)" [2889, 3100, 3251, 3294, 3413, 3474]
  line "P1: VLTC (2m24s+1.12s)" [2988, 3191, 3353, 3368, 3471, 3532]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3532 | 52 | 88 | 52% | 3521 | 81% |
|  |  | E1 | 3544 | 35 | 194 | 51% | 3537 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3474 | 37 | 176 | 53% | 3453 | 81% |
|  |  | E1 | 3465 | 35 | 196 | 50% | 3465 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3177 | 38 | 180 | 50% | 3174 | 59% |
|  |  | E1 | 3143 | 33 | 256 | 51% | 3133 | 52% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3471 | 36 | 184 | 52% | 3455 | 77% |
|  |  | E1 | 3484 | 29 | 284 | 53% | 3465 | 75% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3413 | 36 | 188 | 51% | 3403 | 75% |
|  |  | E1 | 3422 | 26 | 366 | 52% | 3411 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3133 | 37 | 204 | 51% | 3120 | 55% |
|  |  | E1 | 3058 | 30 | 326 | 52% | 3043 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3368 | 29 | 300 | 54% | 3341 | 68% |
|  |  | E1 | 3370 | 29 | 306 | 52% | 3352 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3294 | 34 | 232 | 50% | 3295 | 62% |
|  |  | E1 | 3276 | 34 | 224 | 50% | 3281 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2903 | 50 | 116 | 47% | 2931 | 47% |
|  |  | E1 | 2892 | 33 | 284 | 49% | 2896 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3353 | 46 | 122 | 50% | 3355 | 68% |
|  |  | E1 | 3375 | 31 | 270 | 50% | 3374 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3251 | 49 | 106 | 56% | 3205 | 69% |
|  |  | E1 | 3270 | 31 | 274 | 49% | 3281 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2890 | 52 | 116 | 57% | 2832 | 38% |
|  |  | E1 | 2820 | 41 | 174 | 53% | 2790 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.9.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3191 | 37 | 196 | 52% | 3179 | 61% |
|  |  | E1 | 3170 | 34 | 244 | 50% | 3173 | 48% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3100 | 50 | 118 | 54% | 3067 | 45% |
|  |  | E1 | 3114 | 41 | 168 | 51% | 3105 | 50% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2569 | 37 | 254 | 55% | 2523 | 27% |
|  |  | P1 | 2695 | 41 | 196 | 53% | 2665 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2988 | 50 | 130 | 55% | 2921 | 40% |
|  |  | E1 | 3006 | 43 | 168 | 55% | 2939 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2889 | 57 | 116 | 63% | 2622 | 33% |
|  |  | E1 | 2931 | 40 | 218 | 57% | 2785 | 35% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2381 | 62 | 90 | 43% | 2445 | 24% |
|  |  | E1 | 2376 | 46 | 184 | 57% | 2255 | 23% |