# Engine: Pawnstar

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/pawnstar

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2788<sub>(-62) | 3139<sub>(-2) | 3244<sub>(+26) |  |
| 2.3.0 | 2026-11-08 | 2850<sub>(+51) | 3141<sub>(-2) | 3218<sub>(+6) |  |
| 2.2.0 | 2026-11-07 | 2799<sub>(+4) | 3143<sub>(+16) | 3212<sub>(-28) |  |
| 2.1.0 | 2026-10-31 | 2795<sub>(-18) | 3127<sub>(-43) | 3240<sub>(+42) |  |
| 1.0.0 | 2026-10-15 | 2813<sub>(+79) | 3170<sub>(+81) | 3198<sub>(+8) |  |
| 0.13.593 | 2026-06-30 | 2734 | 3089 | 3190 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2804<sub>(-32) | 3174<sub>(+23) | 3227<sub>(-1) |  |
| 2.3.0 | 2026-11-08 | 2836<sub>(+16) | 3151<sub>(-17) | 3228<sub>(+12) |  |
| 2.2.0 | 2026-11-07 | 2820<sub>(-6) | 3168<sub>(0) | 3216<sub>(-6) |  |
| 2.1.0 | 2026-10-31 | 2826<sub>(-41) | 3168<sub>(+14) | 3222<sub>(-19) |  |
| 1.0.0 | 2026-10-15 | 2867<sub>(+74) | 3154<sub>(-13) | 3241<sub>(+67) |  |
| 0.13.593 | 2026-06-30 | 2793 | 3167 | 3174 |  |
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

Generated: 2026-11-29 05:41:07

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.13.593", "1.0.0", "2.1.0", "2.2.0", "2.3.0", "2.3.1"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2734, 2813, 2795, 2799, 2850, 2788]
  line "E1: LTC (60.0+0.60s)" [3089, 3170, 3127, 3143, 3141, 3139]
  line "E1: VLTC (2m24s+1.12s)" [3190, 3198, 3240, 3212, 3218, 3244]
  line "P1: STC (8.0+0.08s)" [2793, 2867, 2826, 2820, 2836, 2804]
  line "P1: LTC (60.0+0.60s)" [3167, 3154, 3168, 3168, 3151, 3174]
  line "P1: VLTC (2m24s+1.12s)" [3174, 3241, 3222, 3216, 3228, 3227]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3244 | 29 | 312 | 52% | 3232 | 64% |
|  |  | P1 | 3227 | 35 | 216 | 49% | 3236 | 59% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3139 | 28 | 344 | 52% | 3127 | 57% |
|  |  | P1 | 3174 | 35 | 220 | 48% | 3186 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2788 | 28 | 418 | 47% | 2819 | 36% |
|  |  | P1 | 2804 | 40 | 192 | 48% | 2826 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3228 | 43 | 144 | 48% | 3243 | 59% |
|  |  | E1 | 3218 | 35 | 216 | 49% | 3227 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3151 | 37 | 198 | 52% | 3132 | 58% |
|  |  | E1 | 3141 | 30 | 302 | 46% | 3170 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2836 | 33 | 286 | 46% | 2869 | 41% |
|  |  | E1 | 2850 | 30 | 332 | 48% | 2869 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3216 | 38 | 178 | 53% | 3195 | 63% |
|  |  | E1 | 3212 | 32 | 262 | 51% | 3208 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3168 | 48 | 116 | 48% | 3183 | 60% |
|  |  | E1 | 3143 | 32 | 280 | 53% | 3123 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2820 | 50 | 126 | 51% | 2808 | 36% |
|  |  | E1 | 2799 | 32 | 292 | 53% | 2773 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3222 | 34 | 232 | 47% | 3241 | 64% |
|  |  | E1 | 3240 | 28 | 340 | 53% | 3218 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3168 | 41 | 152 | 49% | 3175 | 63% |
|  |  | E1 | 3127 | 29 | 344 | 54% | 3097 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2795 | 37 | 228 | 49% | 2803 | 40% |
|  |  | P1 | 2826 | 38 | 212 | 45% | 2871 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3241 | 40 | 160 | 50% | 3244 | 66% |
|  |  | E1 | 3198 | 34 | 232 | 50% | 3195 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3154 | 39 | 180 | 50% | 3151 | 58% |
|  |  | E1 | 3170 | 32 | 276 | 51% | 3162 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2867 | 39 | 198 | 52% | 2847 | 45% |
|  |  | E1 | 2813 | 28 | 394 | 47% | 2839 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.13.593 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3174 | 35 | 220 | 46% | 3205 | 56% |
|  |  | E1 | 3190 | 30 | 312 | 47% | 3210 | 51% |
|  |  | T1 | 3200 | 26 | 432 | 50% | 3189 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3167 | 34 | 248 | 52% | 3148 | 49% |
|  |  | E1 | 3089 | 31 | 300 | 48% | 3106 | 53% |
|  |  | T1 | 3125 | 26 | 450 | 52% | 3089 | 48% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2793 | 41 | 192 | 46% | 2831 | 35% |
|  |  | E1 | 2734 | 30 | 382 | 46% | 2772 | 31% |
|  |  | T1 | 2831 | 28 | 436 | 49% | 2822 | 32% |