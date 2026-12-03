# Engine: Ember

Author: Daniel Krețu

Home: https://github.com/ExxDreamerCode/Ember

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4.0 | 2026-10-15 | 2880<sub>(+133) | 3174<sub>(+47) | 3271<sub>(+73) |  |
| 1.3.1 | 2026-09-18 | 2747<sub>(+205) | 3127<sub>(+218) | 3198<sub>(+144) |  |
| 1.3.0 | 2026-08-28 | 2542 | 2909 | 3054 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4.0 | 2026-10-15 | 2944<sub>(+101) | 3182<sub>(+61) | 3289<sub>(+31) |  |
| 1.3.1 | 2026-09-18 | 2843<sub>(+200) | 3121<sub>(+156) | 3258<sub>(+239) |  |
| 1.3.0 | 2026-08-28 | 2643 | 2965 | 3019 |  |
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

Generated: 2026-12-03 05:38:45

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.0", "1.3.1", "1.4.0"]
  y-axis "Elo Rating" 2500 --> 3300
  line "E1: STC (8.0+0.08s)" [2542, 2747, 2880]
  line "E1: LTC (60.0+0.60s)" [2909, 3127, 3174]
  line "E1: VLTC (2m24s+1.12s)" [3054, 3198, 3271]
  line "P1: STC (8.0+0.08s)" [2643, 2843, 2944]
  line "P1: LTC (60.0+0.60s)" [2965, 3121, 3182]
  line "P1: VLTC (2m24s+1.12s)" [3019, 3258, 3289]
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
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3289 | 32 | 260 | 48% | 3301 | 64% |
|  |  | E1 | 3271 | 27 | 346 | 51% | 3264 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3182 | 31 | 284 | 49% | 3187 | 62% |
|  |  | E1 | 3174 | 25 | 430 | 51% | 3167 | 57% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2944 | 33 | 274 | 51% | 2931 | 42% |
|  |  | E1 | 2880 | 27 | 420 | 50% | 2878 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3258 | 44 | 136 | 51% | 3248 | 63% |
|  |  | E1 | 3198 | 30 | 312 | 51% | 3187 | 53% |
|  |  | T1 | 3249 | 62 | 68 | 51% | 3235 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3127 | 31 | 284 | 49% | 3136 | 55% |
|  |  | T1 | 3179 | 50 | 112 | 54% | 3143 | 52% |
|  |  | P1 | 3121 | 39 | 184 | 49% | 3127 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2747 | 35 | 248 | 48% | 2762 | 44% |
|  |  | T1 | 2842 | 56 | 96 | 54% | 2807 | 42% |
|  |  | P1 | 2843 | 33 | 264 | 50% | 2842 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3050 | 33 | 256 | 51% | 3042 | 53% |
|  |  | P1 | 3019 | 34 | 246 | 48% | 3029 | 50% |
|  |  | E1 | 3054 | 32 | 284 | 47% | 3078 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2973 | 32 | 296 | 53% | 2946 | 45% |
|  |  | P1 | 2965 | 36 | 232 | 52% | 2944 | 46% |
|  |  | E1 | 2909 | 30 | 334 | 47% | 2939 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2635 | 35 | 264 | 52% | 2619 | 33% |
|  |  | P1 | 2643 | 32 | 318 | 48% | 2674 | 35% |
|  |  | E1 | 2542 | 32 | 332 | 44% | 2603 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2873 | 31 | 330 | 50% | 2867 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2796 | 31 | 332 | 51% | 2773 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2354 | 33 | 316 | 49% | 2358 | 25% |