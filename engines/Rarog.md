# Engine: Rarog

Author: Miloslav Macůrek

Home: https://github.com/maelic13/rarog

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2973<sub>(+3) | 3260<sub>(-15) | 3362<sub>(-4) |  |
| 2.6.0 | 2026-10-22 | 2970<sub>(+120) | 3275<sub>(+139) | 3366<sub>(+121) |  |
| 2.5.0 | 2026-10-05 | 2850<sub>(+352) | 3136<sub>(+267) | 3245<sub>(+232) |  |
| 2.4.0 | 2026-09-11 | 2498 | 2869 | 3013 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2957<sub>(-110) | 3297<sub>(+60) | 3339<sub>(+2) |  |
| 2.6.0 | 2026-10-22 | 3067<sub>(+212) | 3237<sub>(+81) | 3337<sub>(+83) |  |
| 2.5.0 | 2026-10-05 | 2855<sub>(+297) | 3156<sub>(+228) | 3254<sub>(+275) |  |
| 2.4.0 | 2026-09-11 | 2558 | 2928 | 2979 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-09-11 | 2614 | 2930 | 3015 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Rarog+<version>&body=###%20Engine%20name%0ARarog%0A%0A###%20Version%0A2.4.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:42:26

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.4.0", "2.5.0", "2.6.0", "2.7.0"]
  y-axis "Elo Rating" 2400 --> 3400
  line "E1: STC (8.0+0.08s)" [2498, 2850, 2970, 2973]
  line "E1: LTC (60.0+0.60s)" [2869, 3136, 3275, 3260]
  line "E1: VLTC (2m24s+1.12s)" [3013, 3245, 3366, 3362]
  line "P1: STC (8.0+0.08s)" [2558, 2855, 3067, 2957]
  line "P1: LTC (60.0+0.60s)" [2928, 3156, 3237, 3297]
  line "P1: VLTC (2m24s+1.12s)" [2979, 3254, 3337, 3339]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3339 | 36 | 212 | 51% | 3328 | 59% |
|  |  | E1 | 3362 | 32 | 258 | 49% | 3370 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3297 | 35 | 208 | 50% | 3299 | 63% |
|  |  | E1 | 3260 | 31 | 282 | 49% | 3271 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2957 | 33 | 274 | 54% | 2925 | 41% |
|  |  | E1 | 2973 | 27 | 398 | 53% | 2950 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3366 | 27 | 362 | 49% | 3374 | 63% |
|  |  | P1 | 3337 | 36 | 204 | 50% | 3337 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3275 | 28 | 356 | 51% | 3264 | 55% |
|  |  | P1 | 3237 | 33 | 258 | 52% | 3218 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3067 | 39 | 198 | 51% | 3065 | 43% |
|  |  | E1 | 2970 | 29 | 352 | 50% | 2967 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3254 | 36 | 206 | 53% | 3232 | 61% |
|  |  | E1 | 3245 | 29 | 320 | 53% | 3221 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3156 | 35 | 238 | 47% | 3179 | 52% |
|  |  | E1 | 3136 | 32 | 280 | 54% | 3109 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2855 | 43 | 170 | 50% | 2858 | 41% |
|  |  | E1 | 2850 | 32 | 320 | 55% | 2805 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3015 | 35 | 256 | 53% | 2984 | 40% |
|  |  | P1 | 2979 | 39 | 198 | 51% | 2973 | 42% |
|  |  | E1 | 3013 | 29 | 367 | 52% | 3002 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2928 | 42 | 168 | 53% | 2896 | 43% |
|  |  | E1 | 2869 | 32 | 310 | 47% | 2900 | 38% |
|  |  | T1 | 2930 | 33 | 292 | 57% | 2861 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2558 | 46 | 156 | 46% | 2595 | 31% |
|  |  | E1 | 2498 | 36 | 252 | 41% | 2592 | 33% |
|  |  | T1 | 2614 | 36 | 266 | 52% | 2564 | 29% |