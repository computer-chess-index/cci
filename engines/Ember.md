# Engine: Ember

Author: Daniel Krețu

Home: https://github.com/ExxDreamerCode/Ember

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4.0 | 2026-10-15 | 2838<sub>(+134) | 3132<sub>(+50) | 3222<sub>(+76) |  |
| 1.3.1 | 2026-09-18 | 2704<sub>(+208) | 3082<sub>(+216) | 3146<sub>(+137) |  |
| 1.3.0 | 2026-08-28 | 2496 | 2866 | 3009 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4.0 | 2026-10-15 | 2948<sub>(+97) | 3189<sub>(+64) | 3291<sub>(+24) |  |
| 1.3.1 | 2026-09-18 | 2851<sub>(+201) | 3125<sub>(+152) | 3267<sub>(+240) |  |
| 1.3.0 | 2026-08-28 | 2650 | 2973 | 3027 |  |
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

Generated: 2026-12-07 06:14:25

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.0", "1.3.1", "1.4.0"]
  y-axis "Elo Rating" 2400 --> 3300
  line "E1: STC (8.0+0.08s)" [2496, 2704, 2838]
  line "E1: LTC (60.0+0.60s)" [2866, 3082, 3132]
  line "E1: VLTC (2m24s+1.12s)" [3009, 3146, 3222]
  line "P1: STC (8.0+0.08s)" [2650, 2851, 2948]
  line "P1: LTC (60.0+0.60s)" [2973, 3125, 3189]
  line "P1: VLTC (2m24s+1.12s)" [3027, 3267, 3291]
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
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3291 | 31 | 268 | 48% | 3306 | 65% |
|  |  | E1 | 3222 | 27 | 354 | 50% | 3220 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3189 | 31 | 284 | 49% | 3194 | 62% |
|  |  | E1 | 3132 | 25 | 450 | 51% | 3123 | 57% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2948 | 32 | 294 | 51% | 2940 | 40% |
|  |  | E1 | 2838 | 27 | 432 | 50% | 2835 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3146 | 29 | 340 | 51% | 3141 | 53% |
|  |  | T1 | 3249 | 62 | 68 | 51% | 3235 | 62% |
|  |  | P1 | 3267 | 39 | 176 | 51% | 3258 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3082 | 30 | 312 | 49% | 3090 | 55% |
|  |  | T1 | 3179 | 50 | 112 | 54% | 3143 | 52% |
|  |  | P1 | 3125 | 37 | 208 | 48% | 3137 | 50% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2842 | 56 | 96 | 54% | 2807 | 42% |
|  |  | P1 | 2851 | 33 | 280 | 50% | 2849 | 44% |
|  |  | E1 | 2704 | 35 | 248 | 48% | 2719 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3050 | 33 | 256 | 51% | 3042 | 53% |
|  |  | P1 | 3027 | 34 | 246 | 48% | 3039 | 50% |
|  |  | E1 | 3009 | 32 | 284 | 47% | 3032 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2973 | 32 | 296 | 53% | 2946 | 45% |
|  |  | P1 | 2973 | 36 | 232 | 52% | 2952 | 46% |
|  |  | E1 | 2866 | 30 | 334 | 47% | 2896 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2635 | 35 | 264 | 52% | 2619 | 33% |
|  |  | P1 | 2650 | 32 | 318 | 48% | 2681 | 35% |
|  |  | E1 | 2496 | 32 | 332 | 44% | 2558 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2873 | 31 | 330 | 50% | 2867 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2796 | 31 | 332 | 51% | 2773 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2354 | 33 | 316 | 49% | 2358 | 25% |