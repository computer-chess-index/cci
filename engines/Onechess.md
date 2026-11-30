# Engine: Onechess

Author: Julien Orlandini

Home: https://github.com/ovnice-dev/onechess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3085<sub>(+628) | 3398<sub>(+518) | 3519<sub>(+488) |  |
| 1.2 | 2026-11-22 | 2457<sub>(-24) | 2880<sub>(-56) | 3031<sub>(+39) |  |
| 1.0 | 2026-11-15 | 2481 | 2936 | 2992 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3178<sub>(+612) | 3440<sub>(+483) | 3484<sub>(+467) |  |
| 1.2 | 2026-11-22 | 2566<sub>(+58) | 2957<sub>(+42) | 3017<sub>(+4) |  |
| 1.0 | 2026-11-15 | 2508 | 2915 | 3013 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-11-15 | 2508 | 2915 | 3013 |  |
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

Generated: 2026-11-30 05:41:04

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.2", "1.2.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2481, 2457, 3085]
  line "E1: LTC (60.0+0.60s)" [2936, 2880, 3398]
  line "E1: VLTC (2m24s+1.12s)" [2992, 3031, 3519]
  line "P1: STC (8.0+0.08s)" [2508, 2566, 3178]
  line "P1: LTC (60.0+0.60s)" [2915, 2957, 3440]
  line "P1: VLTC (2m24s+1.12s)" [3013, 3017, 3484]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3484 | 34 | 224 | 56% | 3437 | 63% |
|  |  | E1 | 3519 | 29 | 322 | 57% | 3457 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3440 | 33 | 256 | 55% | 3394 | 59% |
|  |  | E1 | 3398 | 26 | 468 | 59% | 3313 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3178 | 32 | 340 | 60% | 3042 | 32% |
|  |  | E1 | 3085 | 28 | 512 | 62% | 2927 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3031 | 42 | 176 | 54% | 2993 | 38% |
|  |  | P1 | 3017 | 49 | 130 | 47% | 3039 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2880 | 25 | 524 | 57% | 2811 | 30% |
|  |  | P1 | 2957 | 74 | 60 | 49% | 2966 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2457 | 32 | 354 | 56% | 2394 | 23% |
|  |  | P1 | 2566 | 55 | 116 | 51% | 2556 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3013 | 45 | 154 | 50% | 3005 | 40% |
|  |  | E1 | 2992 | 32 | 316 | 46% | 3021 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2915 | 40 | 212 | 49% | 2904 | 31% |
|  |  | E1 | 2936 | 36 | 268 | 51% | 2913 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2508 | 40 | 216 | 48% | 2529 | 21% |
|  |  | E1 | 2481 | 37 | 260 | 50% | 2489 | 19% |