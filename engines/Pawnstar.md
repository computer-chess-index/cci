# Engine: Pawnstar

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/pawnstar

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2742<sub>(-59) | 3092<sub>(+3) | 3189<sub>(+22) |  |
| 2.3.0 | 2026-11-08 | 2801<sub>(+51) | 3089<sub>(-3) | 3167<sub>(+7) |  |
| 2.2.0 | 2026-11-07 | 2750<sub>(+4) | 3092<sub>(+17) | 3160<sub>(-29) |  |
| 2.1.0 | 2026-10-31 | 2746<sub>(-19) | 3075<sub>(-44) | 3189<sub>(+42) |  |
| 1.0.0 | 2026-10-15 | 2765<sub>(+80) | 3119<sub>(+81) | 3147<sub>(+8) |  |
| 0.13.593 | 2026-06-30 | 2685 | 3038 | 3139 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2807<sub>(-27) | 3158<sub>(+11) | 3225<sub>(-3) |  |
| 2.3.0 | 2026-11-08 | 2834<sub>(+18) | 3147<sub>(-20) | 3228<sub>(+15) |  |
| 2.2.0 | 2026-11-07 | 2816<sub>(-8) | 3167<sub>(0) | 3213<sub>(-7) |  |
| 2.1.0 | 2026-10-31 | 2824<sub>(-41) | 3167<sub>(+15) | 3220<sub>(-19) |  |
| 1.0.0 | 2026-10-15 | 2865<sub>(+73) | 3152<sub>(-14) | 3239<sub>(+66) |  |
| 0.13.593 | 2026-06-30 | 2792 | 3166 | 3173 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.13.593 | 2026-06-30 | 2831 | 3125 | 3200 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Pawnstar+<version>&body=###%20Engine%20name%0APawnstar%0A%0A###%20Version%0A0.13.593" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:34:55

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.13.593", "1.0.0", "2.1.0", "2.2.0", "2.3.0", "2.3.1"]
  y-axis "Elo Rating" 2600 --> 3300
  line "E1: STC (8.0+0.08s)" [2685, 2765, 2746, 2750, 2801, 2742]
  line "E1: LTC (60.0+0.60s)" [3038, 3119, 3075, 3092, 3089, 3092]
  line "E1: VLTC (2m24s+1.12s)" [3139, 3147, 3189, 3160, 3167, 3189]
  line "P1: STC (8.0+0.08s)" [2792, 2865, 2824, 2816, 2834, 2807]
  line "P1: LTC (60.0+0.60s)" [3166, 3152, 3167, 3167, 3147, 3158]
  line "P1: VLTC (2m24s+1.12s)" [3173, 3239, 3220, 3213, 3228, 3225]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3225 | 35 | 216 | 49% | 3236 | 59% |
|  |  | E1 | 3189 | 28 | 336 | 51% | 3181 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3158 | 31 | 284 | 47% | 3181 | 60% |
|  |  | E1 | 3092 | 28 | 364 | 52% | 3075 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2807 | 38 | 212 | 49% | 2822 | 38% |
|  |  | E1 | 2742 | 28 | 430 | 47% | 2768 | 35% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3228 | 43 | 144 | 48% | 3241 | 59% |
|  |  | E1 | 3167 | 35 | 216 | 49% | 3175 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3147 | 36 | 210 | 52% | 3133 | 60% |
|  |  | E1 | 3089 | 30 | 306 | 46% | 3119 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2834 | 32 | 290 | 46% | 2865 | 41% |
|  |  | E1 | 2801 | 30 | 332 | 48% | 2820 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3160 | 32 | 262 | 51% | 3155 | 57% |
|  |  | P1 | 3213 | 38 | 178 | 53% | 3194 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3092 | 32 | 280 | 53% | 3071 | 53% |
|  |  | P1 | 3167 | 48 | 116 | 48% | 3181 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2816 | 50 | 126 | 51% | 2805 | 36% |
|  |  | E1 | 2750 | 32 | 292 | 53% | 2723 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3220 | 34 | 232 | 47% | 3240 | 64% |
|  |  | E1 | 3189 | 28 | 340 | 53% | 3166 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3167 | 41 | 152 | 49% | 3173 | 63% |
|  |  | E1 | 3075 | 29 | 344 | 54% | 3046 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2824 | 38 | 212 | 45% | 2870 | 40% |
|  |  | E1 | 2746 | 37 | 228 | 49% | 2754 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3239 | 40 | 160 | 50% | 3243 | 66% |
|  |  | E1 | 3147 | 34 | 232 | 50% | 3144 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3152 | 39 | 180 | 50% | 3150 | 58% |
|  |  | E1 | 3119 | 32 | 276 | 51% | 3110 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2865 | 39 | 198 | 52% | 2846 | 45% |
|  |  | E1 | 2765 | 28 | 394 | 47% | 2790 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.13.593 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3200 | 26 | 432 | 50% | 3189 | 53% |
|  |  | P1 | 3173 | 35 | 220 | 46% | 3202 | 56% |
|  |  | E1 | 3139 | 30 | 312 | 47% | 3159 | 51% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3125 | 26 | 450 | 52% | 3089 | 48% |
|  |  | P1 | 3166 | 34 | 248 | 52% | 3147 | 49% |
|  |  | E1 | 3038 | 31 | 300 | 48% | 3056 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2831 | 28 | 436 | 49% | 2822 | 32% |
|  |  | P1 | 2792 | 41 | 192 | 46% | 2828 | 35% |
|  |  | E1 | 2685 | 30 | 382 | 46% | 2723 | 31% |