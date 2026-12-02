# Engine: Onechess

Author: Julien Orlandini

Home: https://github.com/ovnice-dev/onechess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3082<sub>(+618) | 3403<sub>(+523) | 3519<sub>(+490) |  |
| 1.2 | 2026-11-22 | 2464<sub>(-16) | 2880<sub>(-55) | 3029<sub>(+39) |  |
| 1.0 | 2026-11-15 | 2480 | 2935 | 2990 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3174<sub>(+613) | 3436<sub>(+488) | 3480<sub>(+469) |  |
| 1.2 | 2026-11-22 | 2561<sub>(+55) | 2948<sub>(+40) | 3011<sub>(+3) |  |
| 1.0 | 2026-11-15 | 2506 | 2908 | 3008 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-11-15 | 2506 | 2908 | 3008 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Onechess+<version>&body=###%20Engine%20name%0AOnechess%0A%0A###%20Version%0A1.2.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:41:17

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.2", "1.2.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2480, 2464, 3082]
  line "E1: LTC (60.0+0.60s)" [2935, 2880, 3403]
  line "E1: VLTC (2m24s+1.12s)" [2990, 3029, 3519]
  line "P1: STC (8.0+0.08s)" [2506, 2561, 3174]
  line "P1: LTC (60.0+0.60s)" [2908, 2948, 3436]
  line "P1: VLTC (2m24s+1.12s)" [3008, 3011, 3480]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3480 | 34 | 224 | 56% | 3433 | 63% |
|  |  | E1 | 3519 | 29 | 326 | 57% | 3457 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3436 | 32 | 260 | 55% | 3390 | 60% |
|  |  | E1 | 3403 | 23 | 544 | 58% | 3326 | 48% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3174 | 31 | 360 | 60% | 3046 | 33% |
|  |  | E1 | 3082 | 27 | 524 | 62% | 2931 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3029 | 41 | 184 | 54% | 2994 | 38% |
|  |  | P1 | 3011 | 49 | 130 | 47% | 3033 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2948 | 68 | 70 | 49% | 2963 | 29% |
|  |  | E1 | 2880 | 25 | 524 | 57% | 2809 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2561 | 55 | 116 | 51% | 2550 | 20% |
|  |  | E1 | 2464 | 31 | 366 | 57% | 2396 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3008 | 45 | 154 | 50% | 3000 | 40% |
|  |  | E1 | 2990 | 32 | 316 | 46% | 3020 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2908 | 40 | 212 | 49% | 2898 | 31% |
|  |  | E1 | 2935 | 36 | 268 | 51% | 2913 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2506 | 40 | 216 | 48% | 2525 | 21% |
|  |  | E1 | 2480 | 37 | 260 | 50% | 2488 | 19% |