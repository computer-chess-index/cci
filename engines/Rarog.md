# Engine: Rarog

Author: Miloslav Macůrek

Home: https://github.com/maelic13/rarog

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2927<sub>(+2) | 3214<sub>(-14) | 3316<sub>(-2) |  |
| 2.6.0 | 2026-10-22 | 2925<sub>(+120) | 3228<sub>(+138) | 3318<sub>(+118) |  |
| 2.5.0 | 2026-10-05 | 2805<sub>(+352) | 3090<sub>(+266) | 3200<sub>(+233) |  |
| 2.4.0 | 2026-09-11 | 2453 | 2824 | 2967 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2959<sub>(-111) | 3290<sub>(+50) | 3340<sub>(0) |  |
| 2.6.0 | 2026-10-22 | 3070<sub>(+213) | 3240<sub>(+80) | 3340<sub>(+84) |  |
| 2.5.0 | 2026-10-05 | 2857<sub>(+296) | 3160<sub>(+229) | 3256<sub>(+274) |  |
| 2.4.0 | 2026-09-11 | 2561 | 2931 | 2982 |  |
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

Generated: 2026-12-05 05:42:23

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.4.0", "2.5.0", "2.6.0", "2.7.0"]
  y-axis "Elo Rating" 2400 --> 3400
  line "E1: STC (8.0+0.08s)" [2453, 2805, 2925, 2927]
  line "E1: LTC (60.0+0.60s)" [2824, 3090, 3228, 3214]
  line "E1: VLTC (2m24s+1.12s)" [2967, 3200, 3318, 3316]
  line "P1: STC (8.0+0.08s)" [2561, 2857, 3070, 2959]
  line "P1: LTC (60.0+0.60s)" [2931, 3160, 3240, 3290]
  line "P1: VLTC (2m24s+1.12s)" [2982, 3256, 3340, 3340]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3340 | 36 | 212 | 51% | 3329 | 59% |
|  |  | E1 | 3316 | 32 | 258 | 49% | 3322 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3290 | 34 | 228 | 49% | 3301 | 61% |
|  |  | E1 | 3214 | 31 | 286 | 49% | 3224 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2959 | 33 | 274 | 54% | 2928 | 41% |
|  |  | E1 | 2927 | 27 | 398 | 53% | 2904 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3340 | 36 | 204 | 50% | 3339 | 62% |
|  |  | E1 | 3318 | 27 | 362 | 49% | 3328 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3240 | 33 | 262 | 52% | 3222 | 53% |
|  |  | E1 | 3228 | 28 | 356 | 51% | 3217 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3070 | 39 | 202 | 50% | 3069 | 44% |
|  |  | E1 | 2925 | 29 | 352 | 50% | 2921 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3200 | 29 | 320 | 53% | 3175 | 55% |
|  |  | P1 | 3256 | 36 | 206 | 53% | 3233 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3090 | 32 | 280 | 54% | 3063 | 55% |
|  |  | P1 | 3160 | 35 | 238 | 47% | 3183 | 52% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2857 | 43 | 170 | 50% | 2861 | 41% |
|  |  | E1 | 2805 | 32 | 320 | 55% | 2761 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3015 | 35 | 256 | 53% | 2984 | 40% |
|  |  | P1 | 2982 | 39 | 198 | 51% | 2974 | 42% |
|  |  | E1 | 2967 | 29 | 367 | 52% | 2957 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2930 | 33 | 292 | 57% | 2861 | 38% |
|  |  | P1 | 2931 | 42 | 168 | 53% | 2897 | 43% |
|  |  | E1 | 2824 | 32 | 310 | 47% | 2855 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2614 | 36 | 266 | 52% | 2564 | 29% |
|  |  | P1 | 2561 | 46 | 156 | 46% | 2597 | 31% |
|  |  | E1 | 2453 | 36 | 252 | 41% | 2546 | 33% |