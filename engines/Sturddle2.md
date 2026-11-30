# Engine: Sturddle2

Author: Cristian Vlasceanu

Home: https://github.com/cristivlas/sturddle-2

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.8.0 | 2026-11-28 | 2996<sub>(+184) | 3258<sub>(+106) | 3363<sub>(+122) |  |
| 2.7.0 | 2026-10-04 | 2812<sub>(+120) | 3152<sub>(+86) | 3241<sub>(+51) |  |
| 2.6.0 | 2026-08-09 | 2692 | 3066 | 3190 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.8.0 | 2026-11-28 | 2861<sub>(+127) | 3195<sub>(+95) | 3321<sub>(+136) |  |
| 2.7.0 | 2026-10-04 | 2734<sub>(+35) | 3100<sub>(+25) | 3185<sub>(+46) |  |
| 2.6.0 | 2026-08-09 | 2699 | 3075 | 3139 |  |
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

Generated: 2026-11-30 05:43:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.6.0", "2.7.0", "2.8.0"]
  y-axis "Elo Rating" 2600 --> 3400
  line "E1: STC (8.0+0.08s)" [2692, 2812, 2996]
  line "E1: LTC (60.0+0.60s)" [3066, 3152, 3258]
  line "E1: VLTC (2m24s+1.12s)" [3190, 3241, 3363]
  line "P1: STC (8.0+0.08s)" [2699, 2734, 2861]
  line "P1: LTC (60.0+0.60s)" [3075, 3100, 3195]
  line "P1: VLTC (2m24s+1.12s)" [3139, 3185, 3321]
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
| 2.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3321 | 45 | 132 | 52% | 3301 | 64% |
|  |  | E1 | 3363 | 45 | 128 | 55% | 3325 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3195 | 105 | 24 | 56% | 3152 | 54% |
|  |  | E1 | 3258 | 42 | 152 | 54% | 3229 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2996 | 34 | 240 | 50% | 2996 | 51% |
|  |  | P1 | 2861 | 80 | 48 | 54% | 2820 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3185 | 30 | 306 | 50% | 3186 | 54% |
|  |  | E1 | 3241 | 27 | 372 | 50% | 3241 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3100 | 32 | 270 | 49% | 3110 | 54% |
|  |  | E1 | 3152 | 26 | 420 | 50% | 3150 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2734 | 37 | 230 | 50% | 2728 | 35% |
|  |  | E1 | 2812 | 27 | 418 | 48% | 2824 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3139 | 38 | 194 | 48% | 3155 | 54% |
|  |  | E1 | 3190 | 28 | 352 | 50% | 3193 | 53% |
|  |  | T1 | 3158 | 30 | 296 | 50% | 3160 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3075 | 35 | 230 | 47% | 3108 | 51% |
|  |  | E1 | 3066 | 27 | 380 | 46% | 3097 | 52% |
|  |  | T1 | 3109 | 29 | 332 | 50% | 3110 | 52% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2692 | 30 | 362 | 45% | 2728 | 34% |
|  |  | T1 | 2799 | 32 | 312 | 51% | 2790 | 35% |
|  |  | P1 | 2699 | 35 | 272 | 48% | 2719 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3174 | 23 | 514 | 52% | 3155 | 52% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3033 | 25 | 478 | 49% | 3044 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2704 | 23 | 626 | 50% | 2700 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3100 | 34 | 236 | 49% | 3105 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3015 | 37 | 224 | 51% | 2996 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2627 | 36 | 248 | 50% | 2623 | 30% |