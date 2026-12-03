# Engine: Pawnstar

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/pawnstar

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2786<sub>(-61) | 3139<sub>(+3) | 3240<sub>(+24) |  |
| 2.3.0 | 2026-11-08 | 2847<sub>(+51) | 3136<sub>(-4) | 3216<sub>(+7) |  |
| 2.2.0 | 2026-11-07 | 2796<sub>(+4) | 3140<sub>(+16) | 3209<sub>(-28) |  |
| 2.1.0 | 2026-10-31 | 2792<sub>(-19) | 3124<sub>(-42) | 3237<sub>(+43) |  |
| 1.0.0 | 2026-10-15 | 2811<sub>(+80) | 3166<sub>(+81) | 3194<sub>(+7) |  |
| 0.13.593 | 2026-06-30 | 2731 | 3085 | 3187 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2805<sub>(-31) | 3174<sub>(+22) | 3227<sub>(-2) |  |
| 2.3.0 | 2026-11-08 | 2836<sub>(+16) | 3152<sub>(-16) | 3229<sub>(+15) |  |
| 2.2.0 | 2026-11-07 | 2820<sub>(-6) | 3168<sub>(0) | 3214<sub>(-8) |  |
| 2.1.0 | 2026-10-31 | 2826<sub>(-40) | 3168<sub>(+14) | 3222<sub>(-19) |  |
| 1.0.0 | 2026-10-15 | 2866<sub>(+71) | 3154<sub>(-13) | 3241<sub>(+66) |  |
| 0.13.593 | 2026-06-30 | 2795 | 3167 | 3175 |  |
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

Generated: 2026-12-03 05:42:01

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.13.593", "1.0.0", "2.1.0", "2.2.0", "2.3.0", "2.3.1"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2731, 2811, 2792, 2796, 2847, 2786]
  line "E1: LTC (60.0+0.60s)" [3085, 3166, 3124, 3140, 3136, 3139]
  line "E1: VLTC (2m24s+1.12s)" [3187, 3194, 3237, 3209, 3216, 3240]
  line "P1: STC (8.0+0.08s)" [2795, 2866, 2826, 2820, 2836, 2805]
  line "P1: LTC (60.0+0.60s)" [3167, 3154, 3168, 3168, 3152, 3174]
  line "P1: VLTC (2m24s+1.12s)" [3175, 3241, 3222, 3214, 3229, 3227]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3227 | 35 | 216 | 49% | 3237 | 59% |
|  |  | E1 | 3240 | 28 | 324 | 51% | 3229 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3174 | 34 | 232 | 48% | 3186 | 60% |
|  |  | E1 | 3139 | 28 | 360 | 52% | 3124 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2805 | 40 | 200 | 49% | 2824 | 37% |
|  |  | E1 | 2786 | 28 | 426 | 47% | 2815 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3229 | 43 | 144 | 48% | 3243 | 59% |
|  |  | E1 | 3216 | 35 | 216 | 49% | 3224 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3152 | 36 | 202 | 52% | 3133 | 59% |
|  |  | E1 | 3136 | 30 | 306 | 46% | 3166 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2836 | 32 | 290 | 46% | 2867 | 41% |
|  |  | E1 | 2847 | 30 | 332 | 48% | 2866 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3209 | 32 | 262 | 51% | 3204 | 57% |
|  |  | P1 | 3214 | 38 | 178 | 53% | 3195 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3140 | 32 | 280 | 53% | 3119 | 53% |
|  |  | P1 | 3168 | 48 | 116 | 48% | 3183 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2796 | 32 | 292 | 53% | 2769 | 43% |
|  |  | P1 | 2820 | 50 | 126 | 51% | 2808 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3222 | 34 | 232 | 47% | 3241 | 64% |
|  |  | E1 | 3237 | 28 | 340 | 53% | 3214 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3168 | 41 | 152 | 49% | 3175 | 63% |
|  |  | E1 | 3124 | 29 | 344 | 54% | 3094 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2826 | 38 | 212 | 45% | 2871 | 40% |
|  |  | E1 | 2792 | 37 | 228 | 49% | 2800 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3194 | 34 | 232 | 50% | 3193 | 62% |
|  |  | P1 | 3241 | 40 | 160 | 50% | 3244 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3154 | 39 | 180 | 50% | 3151 | 58% |
|  |  | E1 | 3166 | 32 | 276 | 51% | 3159 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2866 | 39 | 198 | 52% | 2847 | 45% |
|  |  | E1 | 2811 | 28 | 394 | 47% | 2836 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.13.593 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3200 | 26 | 432 | 50% | 3189 | 53% |
|  |  | P1 | 3175 | 35 | 220 | 46% | 3205 | 56% |
|  |  | E1 | 3187 | 30 | 312 | 47% | 3208 | 51% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3125 | 26 | 450 | 52% | 3089 | 48% |
|  |  | P1 | 3167 | 34 | 248 | 52% | 3148 | 49% |
|  |  | E1 | 3085 | 31 | 300 | 48% | 3104 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2831 | 28 | 436 | 49% | 2822 | 32% |
|  |  | P1 | 2795 | 41 | 192 | 46% | 2831 | 35% |
|  |  | E1 | 2731 | 30 | 382 | 46% | 2769 | 31% |