# Engine: Rarog

Author: Miloslav Macůrek

Home: https://github.com/maelic13/rarog

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2973<sub>(+3) | 3260<sub>(-15) | 3362<sub>(-4) |  |
| 2.6.0 | 2026-10-22 | 2970<sub>(+121) | 3275<sub>(+139) | 3366<sub>(+121) |  |
| 2.5.0 | 2026-10-05 | 2849<sub>(+351) | 3136<sub>(+267) | 3245<sub>(+233) |  |
| 2.4.0 | 2026-09-11 | 2498 | 2869 | 3012 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2948<sub>(-118) | 3305<sub>(+69) | 3337<sub>(0) |  |
| 2.6.0 | 2026-10-22 | 3066<sub>(+212) | 3236<sub>(+80) | 3337<sub>(+85) |  |
| 2.5.0 | 2026-10-05 | 2854<sub>(+297) | 3156<sub>(+229) | 3252<sub>(+274) |  |
| 2.4.0 | 2026-09-11 | 2557 | 2927 | 2978 |  |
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

Generated: 2026-12-03 05:43:00

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.4.0", "2.5.0", "2.6.0", "2.7.0"]
  y-axis "Elo Rating" 2400 --> 3400
  line "E1: STC (8.0+0.08s)" [2498, 2849, 2970, 2973]
  line "E1: LTC (60.0+0.60s)" [2869, 3136, 3275, 3260]
  line "E1: VLTC (2m24s+1.12s)" [3012, 3245, 3366, 3362]
  line "P1: STC (8.0+0.08s)" [2557, 2854, 3066, 2948]
  line "P1: LTC (60.0+0.60s)" [2927, 3156, 3236, 3305]
  line "P1: VLTC (2m24s+1.12s)" [2978, 3252, 3337, 3337]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3337 | 36 | 212 | 51% | 3328 | 59% |
|  |  | E1 | 3362 | 32 | 258 | 49% | 3370 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3305 | 39 | 168 | 51% | 3299 | 63% |
|  |  | E1 | 3260 | 32 | 270 | 49% | 3272 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2948 | 34 | 262 | 53% | 2921 | 40% |
|  |  | E1 | 2973 | 28 | 382 | 53% | 2946 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3366 | 27 | 362 | 49% | 3374 | 63% |
|  |  | P1 | 3337 | 36 | 204 | 50% | 3336 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3236 | 33 | 258 | 52% | 3218 | 53% |
|  |  | E1 | 3275 | 28 | 356 | 51% | 3264 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3066 | 39 | 198 | 51% | 3065 | 43% |
|  |  | E1 | 2970 | 29 | 352 | 50% | 2966 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3252 | 36 | 206 | 53% | 3231 | 61% |
|  |  | E1 | 3245 | 29 | 320 | 53% | 3221 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3156 | 35 | 238 | 47% | 3179 | 52% |
|  |  | E1 | 3136 | 32 | 280 | 54% | 3109 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2854 | 43 | 170 | 50% | 2858 | 41% |
|  |  | E1 | 2849 | 32 | 320 | 55% | 2804 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2978 | 39 | 198 | 51% | 2970 | 42% |
|  |  | E1 | 3012 | 29 | 367 | 52% | 3001 | 41% |
|  |  | T1 | 3015 | 35 | 256 | 53% | 2984 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2927 | 42 | 168 | 53% | 2894 | 43% |
|  |  | E1 | 2869 | 32 | 310 | 47% | 2898 | 38% |
|  |  | T1 | 2930 | 33 | 292 | 57% | 2861 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2557 | 46 | 156 | 46% | 2593 | 31% |
|  |  | E1 | 2498 | 36 | 252 | 41% | 2591 | 33% |
|  |  | T1 | 2614 | 36 | 266 | 52% | 2564 | 29% |