# Engine: Chessenger

Author: Dariusz Domagała

Home: https://github.com/chessengeriadoteu/chessenger

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3089<sub>(+80) | 3416<sub>(+44) | 3494<sub>(+61) |  |
| 3.6 | 2026-11-01 | 3009<sub>(+166) | 3372<sub>(+147) | 3433<sub>(+115) |  |
| 3.1 | 2026-10-21 | 2843<sub>(+71) | 3225<sub>(+5) | 3318<sub>(-6) |  |
| 3.0 | 2026-10-17 | 2772<sub>(+252) | 3220<sub>(+157) | 3324<sub>(+205) |  |
| 2.9.5 | 2026-10-15 | 2520<sub>(+191) | 3063<sub>(+179) | 3119<sub>(+161) |  |
| 1.6 | 2026-10-07 | 2329 | 2884 | 2958 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3185<sub>(+52) | 3476<sub>(+56) | 3533<sub>(+59) |  |
| 3.6 | 2026-11-01 | 3133<sub>(+229) | 3420<sub>(+126) | 3474<sub>(+104) |  |
| 3.1 | 2026-10-21 | 2904<sub>(+11) | 3294<sub>(+40) | 3370<sub>(+15) |  |
| 3.0 | 2026-10-17 | 2893<sub>(+194) | 3254<sub>(+153) | 3355<sub>(+161) |  |
| 2.9.5 | 2026-10-15 | 2699<sub>(+314) | 3101<sub>(+209) | 3194<sub>(+205) |  |
| 1.6 | 2026-10-07 | 2385 | 2892 | 2989 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6 | 2026-10-07 | 2385 | 2892 | 2989 |  |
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

Generated: 2026-12-05 08:13:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.6", "2.9.5", "3.0", "3.1", "3.6", "4.2"]
  y-axis "Elo Rating" 2300 --> 3600
  line "E1: STC (8.0+0.08s)" [2329, 2520, 2772, 2843, 3009, 3089]
  line "E1: LTC (60.0+0.60s)" [2884, 3063, 3220, 3225, 3372, 3416]
  line "E1: VLTC (2m24s+1.12s)" [2958, 3119, 3324, 3318, 3433, 3494]
  line "P1: STC (8.0+0.08s)" [2385, 2699, 2893, 2904, 3133, 3185]
  line "P1: LTC (60.0+0.60s)" [2892, 3101, 3254, 3294, 3420, 3476]
  line "P1: VLTC (2m24s+1.12s)" [2989, 3194, 3355, 3370, 3474, 3533]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3533 | 52 | 88 | 52% | 3522 | 81% |
|  |  | E1 | 3494 | 34 | 206 | 51% | 3486 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3476 | 36 | 184 | 53% | 3457 | 82% |
|  |  | E1 | 3416 | 32 | 236 | 50% | 3416 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3185 | 36 | 212 | 51% | 3179 | 59% |
|  |  | E1 | 3089 | 32 | 272 | 51% | 3082 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3433 | 29 | 292 | 53% | 3416 | 76% |
|  |  | P1 | 3474 | 36 | 184 | 52% | 3456 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3372 | 25 | 390 | 52% | 3360 | 74% |
|  |  | P1 | 3420 | 35 | 196 | 52% | 3406 | 75% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3133 | 36 | 212 | 51% | 3123 | 55% |
|  |  | E1 | 3009 | 29 | 330 | 52% | 2993 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3370 | 29 | 300 | 54% | 3343 | 68% |
|  |  | E1 | 3318 | 29 | 306 | 52% | 3302 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3294 | 34 | 232 | 50% | 3297 | 62% |
|  |  | E1 | 3225 | 35 | 224 | 50% | 3231 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2904 | 50 | 116 | 47% | 2932 | 47% |
|  |  | E1 | 2843 | 33 | 284 | 49% | 2847 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3355 | 46 | 122 | 50% | 3357 | 68% |
|  |  | E1 | 3324 | 31 | 270 | 50% | 3322 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3254 | 49 | 106 | 56% | 3208 | 69% |
|  |  | E1 | 3220 | 31 | 274 | 49% | 3229 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2893 | 52 | 116 | 57% | 2835 | 38% |
|  |  | E1 | 2772 | 41 | 174 | 53% | 2742 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.9.5 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3119 | 34 | 244 | 50% | 3121 | 48% |
|  |  | P1 | 3194 | 37 | 196 | 52% | 3181 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3101 | 50 | 118 | 54% | 3069 | 45% |
|  |  | E1 | 3063 | 41 | 168 | 51% | 3052 | 50% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2699 | 41 | 196 | 53% | 2669 | 34% |
|  |  | E1 | 2520 | 37 | 254 | 55% | 2475 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2958 | 43 | 168 | 55% | 2890 | 43% |
|  |  | P1 | 2989 | 50 | 130 | 55% | 2924 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2884 | 40 | 218 | 57% | 2736 | 35% |
|  |  | P1 | 2892 | 57 | 116 | 63% | 2622 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2385 | 62 | 90 | 43% | 2449 | 24% |
|  |  | E1 | 2329 | 46 | 184 | 57% | 2209 | 23% |