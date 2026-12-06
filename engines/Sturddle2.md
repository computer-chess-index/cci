# Engine: Sturddle2

Author: Cristian Vlasceanu

Home: https://github.com/cristivlas/sturddle-2

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.8.0 | 2026-11-28 | 2940<sub>(+181) | 3193<sub>(+92) | 3310<sub>(+123) |  |
| 2.7.0 | 2026-10-04 | 2759<sub>(+117) | 3101<sub>(+86) | 3187<sub>(+48) |  |
| 2.6.0 | 2026-08-09 | 2642 | 3015 | 3139 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.8.0 | 2026-11-28 | 2886<sub>(+162) | 3210<sub>(+114) | 3324<sub>(+143) |  |
| 2.7.0 | 2026-10-04 | 2724<sub>(+29) | 3096<sub>(+25) | 3181<sub>(+48) |  |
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

Generated: 2026-12-06 10:02:00

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.6.0", "2.7.0", "2.8.0"]
  y-axis "Elo Rating" 2600 --> 3400
  line "E1: STC (8.0+0.08s)" [2642, 2759, 2940]
  line "E1: LTC (60.0+0.60s)" [3015, 3101, 3193]
  line "E1: VLTC (2m24s+1.12s)" [3139, 3187, 3310]
  line "P1: STC (8.0+0.08s)" [2695, 2724, 2886]
  line "P1: LTC (60.0+0.60s)" [3071, 3096, 3210]
  line "P1: VLTC (2m24s+1.12s)" [3133, 3181, 3324]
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
| 2.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3310 | 33 | 252 | 52% | 3294 | 59% |
|  |  | P1 | 3324 | 40 | 168 | 53% | 3299 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3193 | 34 | 244 | 51% | 3182 | 52% |
|  |  | P1 | 3210 | 37 | 192 | 52% | 3194 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2940 | 31 | 296 | 49% | 2946 | 50% |
|  |  | P1 | 2886 | 41 | 174 | 52% | 2867 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3181 | 30 | 306 | 50% | 3182 | 54% |
|  |  | E1 | 3187 | 27 | 376 | 50% | 3189 | 54% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3096 | 32 | 270 | 49% | 3106 | 54% |
|  |  | E1 | 3101 | 26 | 424 | 50% | 3098 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2724 | 37 | 238 | 49% | 2724 | 34% |
|  |  | E1 | 2759 | 27 | 422 | 48% | 2773 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3139 | 28 | 352 | 50% | 3141 | 53% |
|  |  | T1 | 3158 | 30 | 296 | 50% | 3160 | 56% |
|  |  | P1 | 3133 | 38 | 194 | 48% | 3150 | 54% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3015 | 27 | 380 | 46% | 3046 | 52% |
|  |  | T1 | 3109 | 29 | 332 | 50% | 3110 | 52% |
|  |  | P1 | 3071 | 35 | 230 | 47% | 3104 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2642 | 30 | 362 | 45% | 2678 | 34% |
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