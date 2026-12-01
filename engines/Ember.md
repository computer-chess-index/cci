# Engine: Ember

Author: Daniel Krețu

Home: https://github.com/ExxDreamerCode/Ember

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4.0 | 2026-10-15 | 2884<sub>(+134) | 3178<sub>(+46) | 3272<sub>(+71) |  |
| 1.3.1 | 2026-09-18 | 2750<sub>(+204) | 3132<sub>(+220) | 3201<sub>(+142) |  |
| 1.3.0 | 2026-08-28 | 2546 | 2912 | 3059 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4.0 | 2026-10-15 | 2943<sub>(+89) | 3186<sub>(+72) | 3290<sub>(+31) |  |
| 1.3.1 | 2026-09-18 | 2854<sub>(+211) | 3114<sub>(+148) | 3259<sub>(+239) |  |
| 1.3.0 | 2026-08-28 | 2643 | 2966 | 3020 |  |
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

Generated: 2026-12-01 05:38:18

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.0", "1.3.1", "1.4.0"]
  y-axis "Elo Rating" 2500 --> 3300
  line "E1: STC (8.0+0.08s)" [2546, 2750, 2884]
  line "E1: LTC (60.0+0.60s)" [2912, 3132, 3178]
  line "E1: VLTC (2m24s+1.12s)" [3059, 3201, 3272]
  line "P1: STC (8.0+0.08s)" [2643, 2854, 2943]
  line "P1: LTC (60.0+0.60s)" [2966, 3114, 3186]
  line "P1: VLTC (2m24s+1.12s)" [3020, 3259, 3290]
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
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3290 | 32 | 260 | 48% | 3302 | 64% |
|  |  | E1 | 3272 | 28 | 334 | 50% | 3268 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3186 | 31 | 280 | 49% | 3189 | 62% |
|  |  | E1 | 3178 | 25 | 430 | 51% | 3173 | 57% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2943 | 34 | 270 | 51% | 2931 | 41% |
|  |  | E1 | 2884 | 27 | 420 | 50% | 2882 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3201 | 31 | 300 | 51% | 3191 | 52% |
|  |  | T1 | 3249 | 62 | 68 | 51% | 3235 | 62% |
|  |  | P1 | 3259 | 44 | 136 | 51% | 3251 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3132 | 32 | 276 | 49% | 3141 | 55% |
|  |  | T1 | 3179 | 50 | 112 | 54% | 3143 | 52% |
|  |  | P1 | 3114 | 41 | 168 | 48% | 3129 | 49% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2750 | 35 | 244 | 48% | 2768 | 43% |
|  |  | T1 | 2842 | 56 | 96 | 54% | 2807 | 42% |
|  |  | P1 | 2854 | 36 | 236 | 51% | 2842 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3050 | 33 | 256 | 51% | 3042 | 53% |
|  |  | P1 | 3020 | 34 | 246 | 48% | 3032 | 50% |
|  |  | E1 | 3059 | 32 | 284 | 47% | 3082 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2973 | 32 | 296 | 53% | 2946 | 45% |
|  |  | P1 | 2966 | 36 | 232 | 52% | 2946 | 46% |
|  |  | E1 | 2912 | 30 | 334 | 47% | 2943 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2635 | 35 | 264 | 52% | 2619 | 33% |
|  |  | P1 | 2643 | 32 | 318 | 48% | 2674 | 35% |
|  |  | E1 | 2546 | 32 | 332 | 44% | 2608 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2873 | 31 | 330 | 50% | 2867 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2796 | 31 | 332 | 51% | 2773 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2354 | 33 | 316 | 49% | 2358 | 25% |