# Engine: Rarog

Author: Miloslav Macůrek

Home: https://github.com/maelic13/rarog

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2977<sub>(+4) | 3268<sub>(-11) | 3366<sub>(-5) |  |
| 2.6.0 | 2026-10-22 | 2973<sub>(+120) | 3279<sub>(+139) | 3371<sub>(+122) |  |
| 2.5.0 | 2026-10-05 | 2853<sub>(+353) | 3140<sub>(+269) | 3249<sub>(+233) |  |
| 2.4.0 | 2026-09-11 | 2500 | 2871 | 3016 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2948<sub>(-118) | 3299<sub>(+64) | 3335<sub>(-1) |  |
| 2.6.0 | 2026-10-22 | 3066<sub>(+215) | 3235<sub>(+80) | 3336<sub>(+85) |  |
| 2.5.0 | 2026-10-05 | 2851<sub>(+298) | 3155<sub>(+231) | 3251<sub>(+274) |  |
| 2.4.0 | 2026-09-11 | 2553 | 2924 | 2977 |  |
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

Generated: 2026-12-02 05:42:23

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.4.0", "2.5.0", "2.6.0", "2.7.0"]
  y-axis "Elo Rating" 2500 --> 3400
  line "E1: STC (8.0+0.08s)" [2500, 2853, 2973, 2977]
  line "E1: LTC (60.0+0.60s)" [2871, 3140, 3279, 3268]
  line "E1: VLTC (2m24s+1.12s)" [3016, 3249, 3371, 3366]
  line "P1: STC (8.0+0.08s)" [2553, 2851, 3066, 2948]
  line "P1: LTC (60.0+0.60s)" [2924, 3155, 3235, 3299]
  line "P1: VLTC (2m24s+1.12s)" [2977, 3251, 3336, 3335]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3335 | 36 | 208 | 51% | 3326 | 60% |
|  |  | E1 | 3366 | 32 | 252 | 49% | 3374 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3299 | 42 | 148 | 50% | 3298 | 61% |
|  |  | E1 | 3268 | 32 | 264 | 49% | 3276 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2948 | 35 | 254 | 54% | 2919 | 40% |
|  |  | E1 | 2977 | 28 | 378 | 53% | 2948 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3336 | 36 | 204 | 50% | 3335 | 62% |
|  |  | E1 | 3371 | 27 | 354 | 49% | 3378 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3235 | 33 | 258 | 52% | 3217 | 53% |
|  |  | E1 | 3279 | 28 | 356 | 51% | 3268 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3066 | 40 | 194 | 51% | 3063 | 42% |
|  |  | E1 | 2973 | 29 | 352 | 50% | 2969 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3251 | 36 | 206 | 53% | 3229 | 61% |
|  |  | E1 | 3249 | 29 | 320 | 53% | 3225 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3155 | 35 | 238 | 47% | 3178 | 52% |
|  |  | E1 | 3140 | 32 | 280 | 54% | 3112 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2851 | 43 | 170 | 50% | 2855 | 41% |
|  |  | E1 | 2853 | 32 | 320 | 55% | 2808 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2977 | 39 | 198 | 51% | 2969 | 42% |
|  |  | E1 | 3016 | 29 | 367 | 52% | 3004 | 41% |
|  |  | T1 | 3015 | 35 | 256 | 53% | 2984 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2871 | 32 | 310 | 47% | 2903 | 38% |
|  |  | T1 | 2930 | 33 | 292 | 57% | 2861 | 38% |
|  |  | P1 | 2924 | 42 | 168 | 53% | 2892 | 43% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2500 | 36 | 252 | 41% | 2593 | 33% |
|  |  | T1 | 2614 | 36 | 266 | 52% | 2564 | 29% |
|  |  | P1 | 2553 | 46 | 156 | 46% | 2589 | 31% |