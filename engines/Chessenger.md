# Engine: Chessenger

Author: Dariusz Domagała

Home: https://github.com/chessengeriadoteu/chessenger

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3090<sub>(+81) | 3416<sub>(+42) | 3495<sub>(+61) |  |
| 3.6 | 2026-11-01 | 3009<sub>(+165) | 3374<sub>(+147) | 3434<sub>(+114) |  |
| 3.1 | 2026-10-21 | 2844<sub>(+72) | 3227<sub>(+6) | 3320<sub>(-5) |  |
| 3.0 | 2026-10-17 | 2772<sub>(+252) | 3221<sub>(+156) | 3325<sub>(+205) |  |
| 2.9.5 | 2026-10-15 | 2520<sub>(+191) | 3065<sub>(+181) | 3120<sub>(+161) |  |
| 1.6 | 2026-10-07 | 2329 | 2884 | 2959 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-12 | 3187<sub>(+50) | 3476<sub>(+51) | 3537<sub>(+61) |  |
| 3.6 | 2026-11-01 | 3137<sub>(+229) | 3425<sub>(+127) | 3476<sub>(+102) |  |
| 3.1 | 2026-10-21 | 2908<sub>(+11) | 3298<sub>(+42) | 3374<sub>(+17) |  |
| 3.0 | 2026-10-17 | 2897<sub>(+197) | 3256<sub>(+151) | 3357<sub>(+160) |  |
| 2.9.5 | 2026-10-15 | 2700<sub>(+312) | 3105<sub>(+211) | 3197<sub>(+204) |  |
| 1.6 | 2026-10-07 | 2388 | 2894 | 2993 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6 | 2026-10-07 | 2388 | 2894 | 2993 |  |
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

Generated: 2026-12-07 05:59:49

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.6", "2.9.5", "3.0", "3.1", "3.6", "4.2"]
  y-axis "Elo Rating" 2300 --> 3600
  line "E1: STC (8.0+0.08s)" [2329, 2520, 2772, 2844, 3009, 3090]
  line "E1: LTC (60.0+0.60s)" [2884, 3065, 3221, 3227, 3374, 3416]
  line "E1: VLTC (2m24s+1.12s)" [2959, 3120, 3325, 3320, 3434, 3495]
  line "P1: STC (8.0+0.08s)" [2388, 2700, 2897, 2908, 3137, 3187]
  line "P1: LTC (60.0+0.60s)" [2894, 3105, 3256, 3298, 3425, 3476]
  line "P1: VLTC (2m24s+1.12s)" [2993, 3197, 3357, 3374, 3476, 3537]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3537 | 52 | 88 | 52% | 3525 | 81% |
|  |  | E1 | 3495 | 33 | 214 | 51% | 3487 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3476 | 34 | 200 | 52% | 3463 | 83% |
|  |  | E1 | 3416 | 32 | 244 | 50% | 3417 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3187 | 34 | 232 | 50% | 3183 | 59% |
|  |  | E1 | 3090 | 32 | 276 | 51% | 3083 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3476 | 36 | 184 | 52% | 3459 | 77% |
|  |  | E1 | 3434 | 29 | 296 | 53% | 3417 | 76% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3425 | 35 | 200 | 52% | 3409 | 75% |
|  |  | E1 | 3374 | 25 | 394 | 52% | 3362 | 74% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3137 | 36 | 212 | 51% | 3127 | 55% |
|  |  | E1 | 3009 | 29 | 334 | 52% | 2994 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3374 | 29 | 300 | 54% | 3345 | 68% |
|  |  | E1 | 3320 | 29 | 306 | 52% | 3303 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3298 | 34 | 232 | 50% | 3301 | 62% |
|  |  | E1 | 3227 | 35 | 224 | 50% | 3232 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2908 | 50 | 116 | 47% | 2935 | 47% |
|  |  | E1 | 2844 | 33 | 284 | 49% | 2849 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3325 | 31 | 270 | 50% | 3324 | 64% |
|  |  | P1 | 3357 | 46 | 122 | 50% | 3359 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3221 | 31 | 274 | 49% | 3231 | 64% |
|  |  | P1 | 3256 | 49 | 106 | 56% | 3210 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2772 | 41 | 174 | 53% | 2743 | 45% |
|  |  | P1 | 2897 | 52 | 116 | 57% | 2838 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.9.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3197 | 37 | 196 | 52% | 3185 | 61% |
|  |  | E1 | 3120 | 34 | 244 | 50% | 3123 | 48% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3105 | 50 | 118 | 54% | 3073 | 45% |
|  |  | E1 | 3065 | 41 | 168 | 51% | 3054 | 50% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2700 | 41 | 196 | 53% | 2670 | 34% |
|  |  | E1 | 2520 | 37 | 254 | 55% | 2475 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2993 | 50 | 130 | 55% | 2928 | 40% |
|  |  | E1 | 2959 | 43 | 168 | 55% | 2892 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2894 | 57 | 116 | 63% | 2624 | 33% |
|  |  | E1 | 2884 | 40 | 218 | 57% | 2738 | 35% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2388 | 62 | 90 | 43% | 2452 | 24% |
|  |  | E1 | 2329 | 46 | 184 | 57% | 2209 | 23% |