# Engine: Ember

Author: Daniel Krețu

Home: https://github.com/ExxDreamerCode/Ember

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4.0 | 2026-10-15 | 2835<sub>(+134) | 3129<sub>(+50) | 3220<sub>(+79) |  |
| 1.3.1 | 2026-09-18 | 2701<sub>(+206) | 3079<sub>(+216) | 3141<sub>(+135) |  |
| 1.3.0 | 2026-08-28 | 2495 | 2863 | 3006 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4.0 | 2026-10-15 | 2944<sub>(+104) | 3181<sub>(+65) | 3283<sub>(+27) |  |
| 1.3.1 | 2026-09-18 | 2840<sub>(+199) | 3116<sub>(+153) | 3256<sub>(+239) |  |
| 1.3.0 | 2026-08-28 | 2641 | 2963 | 3017 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.1 | 2026-09-18 | 2842<sub>(+207) | 3179<sub>(+206) | 3249<sub>(+199) |  |
| 1.3.0 | 2026-08-28 | 2635<sub>(+281) | 2973<sub>(+177) | 3050<sub>(+177) |  |
| 1.1.2 | 2026-07-08 | 2354 | 2796 | 2873 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Ember+<version>&body=###%20Engine%20name%0AEmber%0A%0A###%20Version%0A1.3.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 05:39:14

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.0", "1.3.1", "1.4.0"]
  y-axis "Elo Rating" 2400 --> 3300
  line "E1: STC (8.0+0.08s)" [2495, 2701, 2835]
  line "E1: LTC (60.0+0.60s)" [2863, 3079, 3129]
  line "E1: VLTC (2m24s+1.12s)" [3006, 3141, 3220]
  line "P1: STC (8.0+0.08s)" [2641, 2840, 2944]
  line "P1: LTC (60.0+0.60s)" [2963, 3116, 3181]
  line "P1: VLTC (2m24s+1.12s)" [3017, 3256, 3283]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.2", "1.3.0", "1.3.1"]
  y-axis "Elo Rating" 2300 --> 3300
  line "T1: STC (8.0+0.08s)" [2354, 2635, 2842]
  line "T1: LTC (60.0+0.60s)" [2796, 2973, 3179]
  line "T1: VLTC (2m24s+1.12s)" [2873, 3050, 3249]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3220 | 27 | 350 | 50% | 3217 | 67% |
|  |  | P1 | 3283 | 31 | 268 | 48% | 3298 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3129 | 25 | 446 | 51% | 3120 | 57% |
|  |  | P1 | 3181 | 31 | 284 | 49% | 3185 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2835 | 27 | 432 | 50% | 2832 | 42% |
|  |  | P1 | 2944 | 32 | 290 | 51% | 2931 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3249 | 62 | 68 | 51% | 3235 | 62% |
|  |  | P1 | 3256 | 39 | 172 | 51% | 3249 | 61% |
|  |  | E1 | 3141 | 29 | 336 | 50% | 3139 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3179 | 50 | 112 | 54% | 3143 | 52% |
|  |  | P1 | 3116 | 37 | 204 | 48% | 3128 | 50% |
|  |  | E1 | 3079 | 31 | 292 | 49% | 3089 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2842 | 56 | 96 | 54% | 2807 | 42% |
|  |  | P1 | 2840 | 33 | 276 | 50% | 2840 | 44% |
|  |  | E1 | 2701 | 35 | 248 | 48% | 2716 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3050 | 33 | 256 | 51% | 3042 | 53% |
|  |  | P1 | 3017 | 34 | 246 | 48% | 3029 | 50% |
|  |  | E1 | 3006 | 32 | 284 | 47% | 3029 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2963 | 36 | 232 | 52% | 2943 | 46% |
|  |  | E1 | 2863 | 30 | 334 | 47% | 2893 | 40% |
|  |  | T1 | 2973 | 32 | 296 | 53% | 2946 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2641 | 32 | 318 | 48% | 2673 | 35% |
|  |  | E1 | 2495 | 32 | 332 | 44% | 2556 | 31% |
|  |  | T1 | 2635 | 35 | 264 | 52% | 2619 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2873 | 31 | 330 | 50% | 2867 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2796 | 31 | 332 | 51% | 2773 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2354 | 33 | 316 | 49% | 2358 | 25% |