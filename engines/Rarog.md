# Engine: Rarog

Author: Miloslav Macůrek

Home: https://github.com/maelic13/rarog

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2975<sub>(+2) | 3272<sub>(-3) | 3371<sub>(0) |  |
| 2.6.0 | 2026-10-22 | 2973<sub>(+119) | 3275<sub>(+135) | 3371<sub>(+123) |  |
| 2.5.0 | 2026-10-05 | 2854<sub>(+352) | 3140<sub>(+269) | 3248<sub>(+232) |  |
| 2.4.0 | 2026-09-11 | 2502 | 2871 | 3016 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2947<sub>(-123) | 3308<sub>(+69) | 3345<sub>(+5) |  |
| 2.6.0 | 2026-10-22 | 3070<sub>(+213) | 3239<sub>(+80) | 3340<sub>(+84) |  |
| 2.5.0 | 2026-10-05 | 2857<sub>(+297) | 3159<sub>(+229) | 3256<sub>(+274) |  |
| 2.4.0 | 2026-09-11 | 2560 | 2930 | 2982 |  |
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

Generated: 2026-11-30 05:42:10

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.4.0", "2.5.0", "2.6.0", "2.7.0"]
  y-axis "Elo Rating" 2500 --> 3400
  line "E1: STC (8.0+0.08s)" [2502, 2854, 2973, 2975]
  line "E1: LTC (60.0+0.60s)" [2871, 3140, 3275, 3272]
  line "E1: VLTC (2m24s+1.12s)" [3016, 3248, 3371, 3371]
  line "P1: STC (8.0+0.08s)" [2560, 2857, 3070, 2947]
  line "P1: LTC (60.0+0.60s)" [2930, 3159, 3239, 3308]
  line "P1: VLTC (2m24s+1.12s)" [2982, 3256, 3340, 3345]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3345 | 38 | 188 | 52% | 3329 | 60% |
|  |  | E1 | 3371 | 36 | 198 | 49% | 3376 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3308 | 44 | 136 | 51% | 3303 | 62% |
|  |  | E1 | 3272 | 33 | 248 | 49% | 3278 | 57% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2947 | 37 | 222 | 53% | 2920 | 39% |
|  |  | E1 | 2975 | 28 | 374 | 53% | 2950 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3371 | 27 | 354 | 49% | 3378 | 63% |
|  |  | P1 | 3340 | 36 | 204 | 50% | 3339 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3239 | 33 | 258 | 52% | 3221 | 53% |
|  |  | E1 | 3275 | 28 | 348 | 51% | 3267 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3070 | 40 | 192 | 50% | 3070 | 42% |
|  |  | E1 | 2973 | 29 | 352 | 50% | 2969 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3256 | 36 | 206 | 53% | 3235 | 61% |
|  |  | E1 | 3248 | 29 | 320 | 53% | 3225 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3159 | 35 | 238 | 47% | 3182 | 52% |
|  |  | E1 | 3140 | 32 | 280 | 54% | 3113 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2857 | 43 | 170 | 50% | 2861 | 41% |
|  |  | E1 | 2854 | 32 | 320 | 55% | 2809 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2982 | 39 | 198 | 51% | 2975 | 42% |
|  |  | E1 | 3016 | 29 | 367 | 52% | 3005 | 41% |
|  |  | T1 | 3015 | 35 | 256 | 53% | 2984 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2930 | 42 | 168 | 53% | 2897 | 43% |
|  |  | E1 | 2871 | 32 | 310 | 47% | 2903 | 38% |
|  |  | T1 | 2930 | 33 | 292 | 57% | 2861 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2560 | 46 | 156 | 46% | 2596 | 31% |
|  |  | E1 | 2502 | 36 | 252 | 41% | 2596 | 33% |
|  |  | T1 | 2614 | 36 | 266 | 52% | 2564 | 29% |