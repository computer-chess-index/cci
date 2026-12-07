# Engine: Sturddle2

Author: Cristian Vlasceanu

Home: https://github.com/cristivlas/sturddle-2

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.8.0 | 2026-11-28 | 2947<sub>(+186) | 3194<sub>(+92) | 3306<sub>(+116) |  |
| 2.7.0 | 2026-10-04 | 2761<sub>(+118) | 3102<sub>(+86) | 3190<sub>(+49) |  |
| 2.6.0 | 2026-08-09 | 2643 | 3016 | 3141 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.8.0 | 2026-11-28 | 2888<sub>(+156) | 3217<sub>(+112) | 3325<sub>(+136) |  |
| 2.7.0 | 2026-10-04 | 2732<sub>(+28) | 3105<sub>(+24) | 3189<sub>(+48) |  |
| 2.6.0 | 2026-08-09 | 2704 | 3081 | 3141 |  |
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

Generated: 2026-12-07 07:26:36

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.6.0", "2.7.0", "2.8.0"]
  y-axis "Elo Rating" 2600 --> 3400
  line "E1: STC (8.0+0.08s)" [2643, 2761, 2947]
  line "E1: LTC (60.0+0.60s)" [3016, 3102, 3194]
  line "E1: VLTC (2m24s+1.12s)" [3141, 3190, 3306]
  line "P1: STC (8.0+0.08s)" [2704, 2732, 2888]
  line "P1: LTC (60.0+0.60s)" [3081, 3105, 3217]
  line "P1: VLTC (2m24s+1.12s)" [3141, 3189, 3325]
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
| 2.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3306 | 32 | 268 | 51% | 3297 | 59% |
|  |  | P1 | 3325 | 39 | 176 | 52% | 3309 | 59% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3194 | 34 | 244 | 51% | 3185 | 52% |
|  |  | P1 | 3217 | 36 | 204 | 52% | 3204 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2947 | 30 | 312 | 50% | 2947 | 50% |
|  |  | P1 | 2888 | 41 | 182 | 51% | 2877 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3189 | 30 | 306 | 50% | 3190 | 54% |
|  |  | E1 | 3190 | 27 | 376 | 50% | 3191 | 54% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3105 | 32 | 270 | 49% | 3116 | 54% |
|  |  | E1 | 3102 | 26 | 424 | 50% | 3100 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2732 | 37 | 238 | 49% | 2732 | 34% |
|  |  | E1 | 2761 | 27 | 422 | 48% | 2776 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3141 | 28 | 352 | 50% | 3144 | 53% |
|  |  | T1 | 3158 | 30 | 296 | 50% | 3160 | 56% |
|  |  | P1 | 3141 | 38 | 194 | 48% | 3158 | 54% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3016 | 27 | 380 | 46% | 3048 | 52% |
|  |  | T1 | 3109 | 29 | 332 | 50% | 3110 | 52% |
|  |  | P1 | 3081 | 35 | 230 | 47% | 3113 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2643 | 30 | 362 | 45% | 2681 | 34% |
|  |  | T1 | 2799 | 32 | 312 | 51% | 2790 | 35% |
|  |  | P1 | 2704 | 35 | 272 | 48% | 2723 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3174 | 23 | 514 | 52% | 3155 | 52% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3033 | 25 | 478 | 49% | 3044 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2704 | 23 | 626 | 50% | 2700 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3100 | 34 | 236 | 49% | 3105 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3015 | 37 | 224 | 51% | 2996 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2627 | 36 | 248 | 50% | 2623 | 30% |