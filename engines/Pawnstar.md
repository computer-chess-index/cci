# Engine: Pawnstar

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/pawnstar

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2789<sub>(-61) | 3140<sub>(-1) | 3247<sub>(+29) |  |
| 2.3.0 | 2026-11-08 | 2850<sub>(+50) | 3141<sub>(-3) | 3218<sub>(+6) |  |
| 2.2.0 | 2026-11-07 | 2800<sub>(+4) | 3144<sub>(+16) | 3212<sub>(-29) |  |
| 2.1.0 | 2026-10-31 | 2796<sub>(-19) | 3128<sub>(-42) | 3241<sub>(+43) |  |
| 1.0.0 | 2026-10-15 | 2815<sub>(+80) | 3170<sub>(+81) | 3198<sub>(+8) |  |
| 0.13.593 | 2026-06-30 | 2735 | 3089 | 3190 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2808<sub>(-31) | 3177<sub>(+22) | 3229<sub>(-3) |  |
| 2.3.0 | 2026-11-08 | 2839<sub>(+16) | 3155<sub>(-16) | 3232<sub>(+14) |  |
| 2.2.0 | 2026-11-07 | 2823<sub>(-5) | 3171<sub>(-2) | 3218<sub>(-7) |  |
| 2.1.0 | 2026-10-31 | 2828<sub>(-42) | 3173<sub>(+15) | 3225<sub>(-19) |  |
| 1.0.0 | 2026-10-15 | 2870<sub>(+74) | 3158<sub>(-12) | 3244<sub>(+66) |  |
| 0.13.593 | 2026-06-30 | 2796 | 3170 | 3178 |  |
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

Generated: 2026-11-30 05:41:18

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.13.593", "1.0.0", "2.1.0", "2.2.0", "2.3.0", "2.3.1"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2735, 2815, 2796, 2800, 2850, 2789]
  line "E1: LTC (60.0+0.60s)" [3089, 3170, 3128, 3144, 3141, 3140]
  line "E1: VLTC (2m24s+1.12s)" [3190, 3198, 3241, 3212, 3218, 3247]
  line "P1: STC (8.0+0.08s)" [2796, 2870, 2828, 2823, 2839, 2808]
  line "P1: LTC (60.0+0.60s)" [3170, 3158, 3173, 3171, 3155, 3177]
  line "P1: VLTC (2m24s+1.12s)" [3178, 3244, 3225, 3218, 3232, 3229]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3229 | 35 | 216 | 49% | 3239 | 59% |
|  |  | E1 | 3247 | 29 | 316 | 52% | 3232 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3177 | 35 | 220 | 48% | 3189 | 60% |
|  |  | E1 | 3140 | 28 | 344 | 52% | 3127 | 57% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2808 | 40 | 192 | 48% | 2828 | 37% |
|  |  | E1 | 2789 | 28 | 418 | 47% | 2820 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3232 | 43 | 144 | 48% | 3245 | 59% |
|  |  | E1 | 3218 | 35 | 216 | 49% | 3228 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3155 | 37 | 198 | 52% | 3136 | 58% |
|  |  | E1 | 3141 | 30 | 302 | 46% | 3170 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2839 | 33 | 286 | 46% | 2871 | 41% |
|  |  | E1 | 2850 | 30 | 332 | 48% | 2870 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3212 | 32 | 262 | 51% | 3208 | 57% |
|  |  | P1 | 3218 | 38 | 178 | 53% | 3198 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3144 | 32 | 280 | 53% | 3123 | 53% |
|  |  | P1 | 3171 | 48 | 116 | 48% | 3186 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2800 | 32 | 292 | 53% | 2773 | 43% |
|  |  | P1 | 2823 | 50 | 126 | 51% | 2811 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3225 | 34 | 232 | 47% | 3245 | 64% |
|  |  | E1 | 3241 | 28 | 340 | 53% | 3218 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3173 | 41 | 152 | 49% | 3178 | 63% |
|  |  | E1 | 3128 | 29 | 344 | 54% | 3098 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2828 | 38 | 212 | 45% | 2874 | 40% |
|  |  | E1 | 2796 | 37 | 228 | 49% | 2804 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3198 | 34 | 232 | 50% | 3195 | 62% |
|  |  | P1 | 3244 | 40 | 160 | 50% | 3248 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3158 | 39 | 180 | 50% | 3154 | 58% |
|  |  | E1 | 3170 | 32 | 276 | 51% | 3163 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2870 | 39 | 198 | 52% | 2851 | 45% |
|  |  | E1 | 2815 | 28 | 394 | 47% | 2840 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.13.593 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3200 | 26 | 432 | 50% | 3189 | 53% |
|  |  | P1 | 3178 | 35 | 220 | 46% | 3208 | 56% |
|  |  | E1 | 3190 | 30 | 312 | 47% | 3210 | 51% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3125 | 26 | 450 | 52% | 3089 | 48% |
|  |  | P1 | 3170 | 34 | 248 | 52% | 3151 | 49% |
|  |  | E1 | 3089 | 31 | 300 | 48% | 3108 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2831 | 28 | 436 | 49% | 2822 | 32% |
|  |  | P1 | 2796 | 41 | 192 | 46% | 2834 | 35% |
|  |  | E1 | 2735 | 30 | 382 | 46% | 2773 | 31% |