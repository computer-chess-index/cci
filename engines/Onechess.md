# Engine: Onechess

Author: Julien Orlandini

Home: https://github.com/ovnice-dev/onechess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3079<sub>(+613) | 3398<sub>(+522) | 3515<sub>(+488) |  |
| 1.2 | 2026-11-22 | 2466<sub>(-13) | 2876<sub>(-56) | 3027<sub>(+39) |  |
| 1.0 | 2026-11-15 | 2479 | 2932 | 2988 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3170<sub>(+605) | 3438<sub>(+481) | 3482<sub>(+470) |  |
| 1.2 | 2026-11-22 | 2565<sub>(+55) | 2957<sub>(+46) | 3012<sub>(+3) |  |
| 1.0 | 2026-11-15 | 2510 | 2911 | 3009 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-11-15 | 2510 | 2911 | 3009 |  |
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

Generated: 2026-12-03 05:41:47

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.2", "1.2.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2479, 2466, 3079]
  line "E1: LTC (60.0+0.60s)" [2932, 2876, 3398]
  line "E1: VLTC (2m24s+1.12s)" [2988, 3027, 3515]
  line "P1: STC (8.0+0.08s)" [2510, 2565, 3170]
  line "P1: LTC (60.0+0.60s)" [2911, 2957, 3438]
  line "P1: VLTC (2m24s+1.12s)" [3009, 3012, 3482]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3482 | 34 | 224 | 56% | 3433 | 63% |
|  |  | E1 | 3515 | 29 | 338 | 56% | 3457 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3438 | 32 | 272 | 55% | 3393 | 59% |
|  |  | E1 | 3398 | 23 | 564 | 58% | 3325 | 48% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3170 | 31 | 364 | 59% | 3048 | 33% |
|  |  | E1 | 3079 | 27 | 524 | 62% | 2928 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3027 | 41 | 184 | 54% | 2992 | 38% |
|  |  | P1 | 3012 | 49 | 130 | 47% | 3035 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2876 | 25 | 524 | 57% | 2807 | 30% |
|  |  | P1 | 2957 | 66 | 74 | 49% | 2963 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2466 | 31 | 374 | 57% | 2396 | 24% |
|  |  | P1 | 2565 | 55 | 118 | 51% | 2554 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3009 | 45 | 154 | 50% | 3001 | 40% |
|  |  | E1 | 2988 | 32 | 316 | 46% | 3017 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2911 | 40 | 212 | 49% | 2900 | 31% |
|  |  | E1 | 2932 | 36 | 268 | 51% | 2909 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2510 | 40 | 216 | 48% | 2529 | 21% |
|  |  | E1 | 2479 | 37 | 260 | 50% | 2487 | 19% |