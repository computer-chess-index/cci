# Engine: Sturddle2

Author: Cristian Vlasceanu

Home: https://github.com/cristivlas/sturddle-2

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.8.0 | 2026-11-28 | 2988<sub>(+177) | 3241<sub>(+89) | 3364<sub>(+124) |  |
| 2.7.0 | 2026-10-04 | 2811<sub>(+120) | 3152<sub>(+86) | 3240<sub>(+50) |  |
| 2.6.0 | 2026-08-09 | 2691 | 3066 | 3190 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.8.0 | 2026-11-28 | 2873<sub>(+143) | 3210<sub>(+114) | 3314<sub>(+133) |  |
| 2.7.0 | 2026-10-04 | 2730<sub>(+35) | 3096<sub>(+25) | 3181<sub>(+48) |  |
| 2.6.0 | 2026-08-09 | 2695 | 3071 | 3133 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.6.0 | 2026-08-09 | 2799<sub>(+95) | 3109<sub>(+76) | 3158<sub>(-16) |  |
| 2.5.0 | 2026-02-04 | 2704<sub>(+77) | 3033<sub>(+18) | 3174<sub>(+74) |  |
| 2.4.0 | 2025-12-06 | 2627 | 3015 | 3100 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Sturddle2+<version>&body=###%20Engine%20name%0ASturddle2%0A%0A###%20Version%0A2.6.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:44:03

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.6.0", "2.7.0", "2.8.0"]
  y-axis "Elo Rating" 2600 --> 3400
  line "E1: STC (8.0+0.08s)" [2691, 2811, 2988]
  line "E1: LTC (60.0+0.60s)" [3066, 3152, 3241]
  line "E1: VLTC (2m24s+1.12s)" [3190, 3240, 3364]
  line "P1: STC (8.0+0.08s)" [2695, 2730, 2873]
  line "P1: LTC (60.0+0.60s)" [3071, 3096, 3210]
  line "P1: VLTC (2m24s+1.12s)" [3133, 3181, 3314]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.4.0", "2.5.0", "2.6.0"]
  y-axis "Elo Rating" 2600 --> 3200
  line "T1: STC (8.0+0.08s)" [2627, 2704, 2799]
  line "T1: LTC (60.0+0.60s)" [3015, 3033, 3109]
  line "T1: VLTC (2m24s+1.12s)" [3100, 3174, 3158]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3364 | 34 | 228 | 53% | 3344 | 61% |
|  |  | P1 | 3314 | 44 | 136 | 52% | 3297 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3241 | 35 | 228 | 51% | 3235 | 52% |
|  |  | P1 | 3210 | 46 | 124 | 54% | 3182 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2988 | 34 | 252 | 49% | 2994 | 51% |
|  |  | P1 | 2873 | 63 | 78 | 54% | 2835 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3181 | 30 | 306 | 50% | 3182 | 54% |
|  |  | E1 | 3240 | 27 | 376 | 50% | 3241 | 54% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3096 | 32 | 270 | 49% | 3106 | 54% |
|  |  | E1 | 3152 | 26 | 420 | 50% | 3150 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2730 | 37 | 230 | 50% | 2723 | 35% |
|  |  | E1 | 2811 | 27 | 418 | 48% | 2823 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3190 | 28 | 352 | 50% | 3193 | 53% |
|  |  | T1 | 3158 | 30 | 296 | 50% | 3160 | 56% |
|  |  | P1 | 3133 | 38 | 194 | 48% | 3150 | 54% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3066 | 27 | 380 | 46% | 3097 | 52% |
|  |  | T1 | 3109 | 29 | 332 | 50% | 3110 | 52% |
|  |  | P1 | 3071 | 35 | 230 | 47% | 3104 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2691 | 30 | 362 | 45% | 2728 | 34% |
|  |  | T1 | 2799 | 32 | 312 | 51% | 2790 | 35% |
|  |  | P1 | 2695 | 35 | 272 | 48% | 2714 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3174 | 23 | 514 | 52% | 3155 | 52% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3033 | 25 | 478 | 49% | 3044 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2704 | 23 | 626 | 50% | 2700 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3100 | 34 | 236 | 49% | 3105 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3015 | 37 | 224 | 51% | 2996 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2627 | 36 | 248 | 50% | 2623 | 30% |