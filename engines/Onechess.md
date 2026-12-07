# Engine: Onechess

Author: Julien Orlandini

Home: https://github.com/ovnice-dev/onechess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3054<sub>(+633) | 3352<sub>(+520) | 3468<sub>(+480) |  |
| 1.2 | 2026-11-22 | 2421<sub>(-13) | 2832<sub>(-57) | 2988<sub>(+45) |  |
| 1.0 | 2026-11-15 | 2434 | 2889 | 2943 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3183<sub>(+617) | 3445<sub>(+494) | 3488<sub>(+455) |  |
| 1.2 | 2026-11-22 | 2566<sub>(+50) | 2951<sub>(+34) | 3033<sub>(+14) |  |
| 1.0 | 2026-11-15 | 2516 | 2917 | 3019 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-11-15 | 2516 | 2917 | 3019 |  |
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

Generated: 2026-12-07 06:58:08

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.2", "1.2.1"]
  y-axis "Elo Rating" 2400 --> 3500
  line "E1: STC (8.0+0.08s)" [2434, 2421, 3054]
  line "E1: LTC (60.0+0.60s)" [2889, 2832, 3352]
  line "E1: VLTC (2m24s+1.12s)" [2943, 2988, 3468]
  line "P1: STC (8.0+0.08s)" [2516, 2566, 3183]
  line "P1: LTC (60.0+0.60s)" [2917, 2951, 3445]
  line "P1: VLTC (2m24s+1.12s)" [3019, 3033, 3488]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3468 | 28 | 362 | 56% | 3416 | 58% |
|  |  | P1 | 3488 | 34 | 228 | 56% | 3441 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3352 | 23 | 572 | 58% | 3282 | 48% |
|  |  | P1 | 3445 | 30 | 296 | 55% | 3403 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3183 | 30 | 390 | 59% | 3063 | 34% |
|  |  | E1 | 3054 | 24 | 648 | 61% | 2917 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3033 | 47 | 138 | 49% | 3042 | 37% |
|  |  | E1 | 2988 | 38 | 216 | 54% | 2954 | 39% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2951 | 55 | 106 | 49% | 2967 | 33% |
|  |  | E1 | 2832 | 25 | 524 | 57% | 2763 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2566 | 54 | 120 | 51% | 2561 | 20% |
|  |  | E1 | 2421 | 31 | 374 | 57% | 2352 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2943 | 32 | 316 | 46% | 2973 | 32% |
|  |  | P1 | 3019 | 45 | 154 | 50% | 3011 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2889 | 36 | 268 | 51% | 2866 | 29% |
|  |  | P1 | 2917 | 40 | 212 | 49% | 2908 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2434 | 37 | 260 | 50% | 2442 | 19% |
|  |  | P1 | 2516 | 40 | 216 | 48% | 2535 | 21% |