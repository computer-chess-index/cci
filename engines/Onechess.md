# Engine: Onechess

Author: Julien Orlandini

Home: https://github.com/ovnice-dev/onechess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3052<sub>(+631) | 3351<sub>(+520) | 3465<sub>(+475) |  |
| 1.2 | 2026-11-22 | 2421<sub>(-13) | 2831<sub>(-57) | 2990<sub>(+48) |  |
| 1.0 | 2026-11-15 | 2434 | 2888 | 2942 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3173<sub>(+608) | 3441<sub>(+483) | 3484<sub>(+468) |  |
| 1.2 | 2026-11-22 | 2565<sub>(+51) | 2958<sub>(+45) | 3016<sub>(+3) |  |
| 1.0 | 2026-11-15 | 2514 | 2913 | 3013 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-11-15 | 2514 | 2913 | 3013 |  |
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

Generated: 2026-12-05 08:20:21

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.2", "1.2.1"]
  y-axis "Elo Rating" 2400 --> 3500
  line "E1: STC (8.0+0.08s)" [2434, 2421, 3052]
  line "E1: LTC (60.0+0.60s)" [2888, 2831, 3351]
  line "E1: VLTC (2m24s+1.12s)" [2942, 2990, 3465]
  line "P1: STC (8.0+0.08s)" [2514, 2565, 3173]
  line "P1: LTC (60.0+0.60s)" [2913, 2958, 3441]
  line "P1: VLTC (2m24s+1.12s)" [3013, 3016, 3484]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3484 | 34 | 224 | 56% | 3437 | 63% |
|  |  | E1 | 3465 | 28 | 354 | 56% | 3413 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3441 | 31 | 284 | 55% | 3398 | 59% |
|  |  | E1 | 3351 | 23 | 572 | 58% | 3281 | 48% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3052 | 25 | 616 | 61% | 2908 | 23% |
|  |  | P1 | 3173 | 30 | 374 | 59% | 3055 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3016 | 49 | 130 | 47% | 3039 | 38% |
|  |  | E1 | 2990 | 40 | 192 | 55% | 2948 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2958 | 59 | 90 | 49% | 2965 | 32% |
|  |  | E1 | 2831 | 25 | 524 | 57% | 2762 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2565 | 54 | 120 | 51% | 2560 | 20% |
|  |  | E1 | 2421 | 31 | 374 | 57% | 2352 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3013 | 45 | 154 | 50% | 3005 | 40% |
|  |  | E1 | 2942 | 32 | 316 | 46% | 2973 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2913 | 40 | 212 | 49% | 2903 | 31% |
|  |  | E1 | 2888 | 36 | 268 | 51% | 2865 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2514 | 40 | 216 | 48% | 2533 | 21% |
|  |  | E1 | 2434 | 37 | 260 | 50% | 2442 | 19% |