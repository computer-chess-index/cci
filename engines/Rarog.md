# Engine: Rarog

Author: Miloslav Macůrek

Home: https://github.com/maelic13/rarog

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2925<sub>(+1) | 3214<sub>(-13) | 3312<sub>(-6) |  |
| 2.6.0 | 2026-10-22 | 2924<sub>(+120) | 3227<sub>(+138) | 3318<sub>(+121) |  |
| 2.5.0 | 2026-10-05 | 2804<sub>(+352) | 3089<sub>(+266) | 3197<sub>(+231) |  |
| 2.4.0 | 2026-09-11 | 2452 | 2823 | 2966 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2963<sub>(-102) | 3285<sub>(+50) | 3332<sub>(-3) |  |
| 2.6.0 | 2026-10-22 | 3065<sub>(+214) | 3235<sub>(+81) | 3335<sub>(+84) |  |
| 2.5.0 | 2026-10-05 | 2851<sub>(+297) | 3154<sub>(+229) | 3251<sub>(+274) |  |
| 2.4.0 | 2026-09-11 | 2554 | 2925 | 2977 |  |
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

Generated: 2026-12-06 09:44:13

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.4.0", "2.5.0", "2.6.0", "2.7.0"]
  y-axis "Elo Rating" 2400 --> 3400
  line "E1: STC (8.0+0.08s)" [2452, 2804, 2924, 2925]
  line "E1: LTC (60.0+0.60s)" [2823, 3089, 3227, 3214]
  line "E1: VLTC (2m24s+1.12s)" [2966, 3197, 3318, 3312]
  line "P1: STC (8.0+0.08s)" [2554, 2851, 3065, 2963]
  line "P1: LTC (60.0+0.60s)" [2925, 3154, 3235, 3285]
  line "P1: VLTC (2m24s+1.12s)" [2977, 3251, 3335, 3332]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3332 | 35 | 216 | 51% | 3325 | 59% |
|  |  | E1 | 3312 | 30 | 290 | 49% | 3320 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3285 | 33 | 240 | 49% | 3295 | 63% |
|  |  | E1 | 3214 | 31 | 290 | 49% | 3222 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2963 | 32 | 308 | 54% | 2927 | 41% |
|  |  | E1 | 2925 | 27 | 402 | 53% | 2903 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3335 | 36 | 204 | 50% | 3333 | 62% |
|  |  | E1 | 3318 | 27 | 366 | 49% | 3326 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3235 | 33 | 262 | 52% | 3217 | 53% |
|  |  | E1 | 3227 | 28 | 356 | 51% | 3216 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3065 | 39 | 202 | 50% | 3063 | 44% |
|  |  | E1 | 2924 | 29 | 352 | 50% | 2920 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3251 | 36 | 206 | 53% | 3229 | 61% |
|  |  | E1 | 3197 | 29 | 320 | 53% | 3173 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3154 | 35 | 238 | 47% | 3178 | 52% |
|  |  | E1 | 3089 | 32 | 280 | 54% | 3062 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2851 | 43 | 170 | 50% | 2855 | 41% |
|  |  | E1 | 2804 | 32 | 320 | 55% | 2759 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2977 | 39 | 198 | 51% | 2970 | 42% |
|  |  | E1 | 2966 | 29 | 367 | 52% | 2955 | 41% |
|  |  | T1 | 3015 | 35 | 256 | 53% | 2984 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2823 | 32 | 310 | 47% | 2854 | 38% |
|  |  | T1 | 2930 | 33 | 292 | 57% | 2861 | 38% |
|  |  | P1 | 2925 | 42 | 168 | 53% | 2893 | 43% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2452 | 36 | 252 | 41% | 2545 | 33% |
|  |  | T1 | 2614 | 36 | 266 | 52% | 2564 | 29% |
|  |  | P1 | 2554 | 46 | 156 | 46% | 2591 | 31% |