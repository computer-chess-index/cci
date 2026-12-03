# Engine: Arabica

Author: Genio Mo

Home: https://github.com/geniomdev/arabica-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3013<sub>(+93) | 3276<sub>(+36) | 3366<sub>(+41) |  |
| 0.4.12 | 2026-11-26 | 2920<sub>(+120) | 3240<sub>(+99) | 3325<sub>(+69) |  |
| 0.4.7 | 2026-11-11 | 2800<sub>(-17) | 3141<sub>(-10) | 3256<sub>(-11) |  |
| 0.4.1 | 2026-11-01 | 2817<sub>(+62) | 3151<sub>(-15) | 3267<sub>(+80) |  |
| 0.3.2 | 2026-10-27 | 2755 | 3166 | 3187 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3017<sub>(+55) | 3293<sub>(+50) | 3363<sub>(+55) |  |
| 0.4.12 | 2026-11-26 | 2962<sub>(+78) | 3243<sub>(+14) | 3308<sub>(+15) |  |
| 0.4.7 | 2026-11-11 | 2884<sub>(+65) | 3229<sub>(+43) | 3293<sub>(+50) |  |
| 0.4.1 | 2026-11-01 | 2819<sub>(+62) | 3186<sub>(+62) | 3243<sub>(+7) |  |
| 0.3.2 | 2026-10-27 | 2757 | 3124 | 3236 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3.2 | 2026-10-27 | 2757 | 3124 | 3236 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Arabica+<version>&body=###%20Engine%20name%0AArabica%0A%0A###%20Version%0A0.4.14" target="_blank">Submit new version</a>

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

Generated: 2026-12-03 05:35:57

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.2", "0.4.1", "0.4.7", "0.4.12", "0.4.14"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2755, 2817, 2800, 2920, 3013]
  line "E1: LTC (60.0+0.60s)" [3166, 3151, 3141, 3240, 3276]
  line "E1: VLTC (2m24s+1.12s)" [3187, 3267, 3256, 3325, 3366]
  line "P1: STC (8.0+0.08s)" [2757, 2819, 2884, 2962, 3017]
  line "P1: LTC (60.0+0.60s)" [3124, 3186, 3229, 3243, 3293]
  line "P1: VLTC (2m24s+1.12s)" [3236, 3243, 3293, 3308, 3363]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.14 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3366 | 44 | 144 | 52% | 3351 | 54% |
|  |  | P1 | 3363 | 41 | 148 | 53% | 3343 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3276 | 31 | 272 | 51% | 3267 | 61% |
|  |  | P1 | 3293 | 40 | 164 | 48% | 3308 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3017 | 38 | 190 | 50% | 3020 | 51% |
|  |  | E1 | 3013 | 34 | 254 | 50% | 3013 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.12 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3308 | 42 | 148 | 46% | 3336 | 63% |
|  |  | E1 | 3325 | 43 | 144 | 52% | 3310 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3243 | 100 | 24 | 52% | 3228 | 71% |
|  |  | E1 | 3240 | 40 | 168 | 49% | 3244 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2962 | 44 | 148 | 47% | 2984 | 47% |
|  |  | E1 | 2920 | 38 | 216 | 53% | 2893 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.7 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3256 | 32 | 268 | 49% | 3268 | 57% |
|  |  | P1 | 3293 | 38 | 190 | 51% | 3283 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3141 | 39 | 192 | 49% | 3148 | 47% |
|  |  | P1 | 3229 | 46 | 128 | 51% | 3221 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2884 | 39 | 188 | 53% | 2855 | 47% |
|  |  | E1 | 2800 | 32 | 298 | 47% | 2823 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3243 | 34 | 240 | 51% | 3221 | 57% |
|  |  | E1 | 3267 | 32 | 270 | 51% | 3249 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3186 | 34 | 252 | 52% | 3137 | 53% |
|  |  | E1 | 3151 | 29 | 358 | 56% | 3079 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2819 | 37 | 232 | 52% | 2770 | 39% |
|  |  | E1 | 2817 | 30 | 384 | 57% | 2716 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3236 | 41 | 164 | 54% | 3208 | 57% |
|  |  | E1 | 3187 | 32 | 272 | 48% | 3200 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3166 | 39 | 188 | 50% | 3162 | 51% |
|  |  | P1 | 3124 | 44 | 140 | 50% | 3128 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2755 | 33 | 290 | 46% | 2790 | 37% |
|  |  | P1 | 2757 | 43 | 164 | 50% | 2758 | 39% |