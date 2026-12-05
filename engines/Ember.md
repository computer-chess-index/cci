# Engine: Ember

Author: Daniel Krețu

Home: https://github.com/ExxDreamerCode/Ember

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4.0 | 2026-10-15 | 2836<sub>(+133) | 3128<sub>(+47) | 3224<sub>(+73) |  |
| 1.3.1 | 2026-09-18 | 2703<sub>(+207) | 3081<sub>(+216) | 3151<sub>(+143) |  |
| 1.3.0 | 2026-08-28 | 2496 | 2865 | 3008 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4.0 | 2026-10-15 | 2946<sub>(+97) | 3186<sub>(+61) | 3290<sub>(+30) |  |
| 1.3.1 | 2026-09-18 | 2849<sub>(+202) | 3125<sub>(+156) | 3260<sub>(+237) |  |
| 1.3.0 | 2026-08-28 | 2647 | 2969 | 3023 |  |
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

Generated: 2026-12-05 05:38:21

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.0", "1.3.1", "1.4.0"]
  y-axis "Elo Rating" 2400 --> 3300
  line "E1: STC (8.0+0.08s)" [2496, 2703, 2836]
  line "E1: LTC (60.0+0.60s)" [2865, 3081, 3128]
  line "E1: VLTC (2m24s+1.12s)" [3008, 3151, 3224]
  line "P1: STC (8.0+0.08s)" [2647, 2849, 2946]
  line "P1: LTC (60.0+0.60s)" [2969, 3125, 3186]
  line "P1: VLTC (2m24s+1.12s)" [3023, 3260, 3290]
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
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3224 | 27 | 346 | 51% | 3218 | 68% |
|  |  | P1 | 3290 | 31 | 264 | 48% | 3303 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3128 | 25 | 434 | 51% | 3121 | 57% |
|  |  | P1 | 3186 | 31 | 284 | 49% | 3191 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2946 | 33 | 286 | 51% | 2935 | 41% |
|  |  | E1 | 2836 | 27 | 432 | 50% | 2835 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3249 | 62 | 68 | 51% | 3235 | 62% |
|  |  | P1 | 3260 | 40 | 168 | 51% | 3255 | 61% |
|  |  | E1 | 3151 | 30 | 312 | 51% | 3141 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3179 | 50 | 112 | 54% | 3143 | 52% |
|  |  | P1 | 3125 | 38 | 200 | 49% | 3133 | 51% |
|  |  | E1 | 3081 | 31 | 292 | 49% | 3090 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2842 | 56 | 96 | 54% | 2807 | 42% |
|  |  | P1 | 2849 | 33 | 272 | 50% | 2844 | 44% |
|  |  | E1 | 2703 | 35 | 248 | 48% | 2718 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3023 | 34 | 246 | 48% | 3033 | 50% |
|  |  | E1 | 3008 | 32 | 284 | 47% | 3031 | 49% |
|  |  | T1 | 3050 | 33 | 256 | 51% | 3042 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2969 | 36 | 232 | 52% | 2948 | 46% |
|  |  | E1 | 2865 | 30 | 334 | 47% | 2894 | 40% |
|  |  | T1 | 2973 | 32 | 296 | 53% | 2946 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2647 | 32 | 318 | 48% | 2678 | 35% |
|  |  | E1 | 2496 | 32 | 332 | 44% | 2558 | 31% |
|  |  | T1 | 2635 | 35 | 264 | 52% | 2619 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2873 | 31 | 330 | 50% | 2867 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2796 | 31 | 332 | 51% | 2773 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2354 | 33 | 316 | 49% | 2358 | 25% |