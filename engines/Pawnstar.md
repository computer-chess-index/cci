# Engine: Pawnstar

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/pawnstar

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2786<sub>(-61) | 3139<sub>(+4) | 3239<sub>(+23) |  |
| 2.3.0 | 2026-11-08 | 2847<sub>(+50) | 3135<sub>(-5) | 3216<sub>(+8) |  |
| 2.2.0 | 2026-11-07 | 2797<sub>(+5) | 3140<sub>(+16) | 3208<sub>(-28) |  |
| 2.1.0 | 2026-10-31 | 2792<sub>(-19) | 3124<sub>(-42) | 3236<sub>(+42) |  |
| 1.0.0 | 2026-10-15 | 2811<sub>(+80) | 3166<sub>(+81) | 3194<sub>(+7) |  |
| 0.13.593 | 2026-06-30 | 2731 | 3085 | 3187 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2807<sub>(-31) | 3163<sub>(+13) | 3228<sub>(-1) |  |
| 2.3.0 | 2026-11-08 | 2838<sub>(+18) | 3150<sub>(-18) | 3229<sub>(+13) |  |
| 2.2.0 | 2026-11-07 | 2820<sub>(-7) | 3168<sub>(-2) | 3216<sub>(-6) |  |
| 2.1.0 | 2026-10-31 | 2827<sub>(-40) | 3170<sub>(+15) | 3222<sub>(-19) |  |
| 1.0.0 | 2026-10-15 | 2867<sub>(+72) | 3155<sub>(-13) | 3241<sub>(+66) |  |
| 0.13.593 | 2026-06-30 | 2795 | 3168 | 3175 |  |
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

Generated: 2026-12-04 05:41:30

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.13.593", "1.0.0", "2.1.0", "2.2.0", "2.3.0", "2.3.1"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2731, 2811, 2792, 2797, 2847, 2786]
  line "E1: LTC (60.0+0.60s)" [3085, 3166, 3124, 3140, 3135, 3139]
  line "E1: VLTC (2m24s+1.12s)" [3187, 3194, 3236, 3208, 3216, 3239]
  line "P1: STC (8.0+0.08s)" [2795, 2867, 2827, 2820, 2838, 2807]
  line "P1: LTC (60.0+0.60s)" [3168, 3155, 3170, 3168, 3150, 3163]
  line "P1: VLTC (2m24s+1.12s)" [3175, 3241, 3222, 3216, 3229, 3228]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3228 | 35 | 216 | 49% | 3237 | 59% |
|  |  | E1 | 3239 | 28 | 328 | 51% | 3229 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3163 | 32 | 256 | 47% | 3185 | 61% |
|  |  | E1 | 3139 | 28 | 360 | 52% | 3124 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2807 | 40 | 200 | 49% | 2826 | 37% |
|  |  | E1 | 2786 | 28 | 426 | 47% | 2815 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3229 | 43 | 144 | 48% | 3244 | 59% |
|  |  | E1 | 3216 | 35 | 216 | 49% | 3224 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3150 | 36 | 210 | 52% | 3135 | 60% |
|  |  | E1 | 3135 | 30 | 306 | 46% | 3166 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2838 | 32 | 290 | 46% | 2869 | 41% |
|  |  | E1 | 2847 | 30 | 332 | 48% | 2867 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3216 | 38 | 178 | 53% | 3195 | 63% |
|  |  | E1 | 3208 | 32 | 262 | 51% | 3204 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3140 | 32 | 280 | 53% | 3119 | 53% |
|  |  | P1 | 3168 | 48 | 116 | 48% | 3183 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2797 | 32 | 292 | 53% | 2770 | 43% |
|  |  | P1 | 2820 | 50 | 126 | 51% | 2809 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3222 | 34 | 232 | 47% | 3243 | 64% |
|  |  | E1 | 3236 | 28 | 340 | 53% | 3214 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3170 | 41 | 152 | 49% | 3175 | 63% |
|  |  | E1 | 3124 | 29 | 344 | 54% | 3094 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2827 | 38 | 212 | 45% | 2873 | 40% |
|  |  | E1 | 2792 | 37 | 228 | 49% | 2801 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3194 | 34 | 232 | 50% | 3191 | 62% |
|  |  | P1 | 3241 | 40 | 160 | 50% | 3245 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3166 | 32 | 276 | 51% | 3159 | 53% |
|  |  | P1 | 3155 | 39 | 180 | 50% | 3152 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2867 | 39 | 198 | 52% | 2849 | 45% |
|  |  | E1 | 2811 | 28 | 394 | 47% | 2836 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.13.593 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3200 | 26 | 432 | 50% | 3189 | 53% |
|  |  | P1 | 3175 | 35 | 220 | 46% | 3205 | 56% |
|  |  | E1 | 3187 | 30 | 312 | 47% | 3208 | 51% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3125 | 26 | 450 | 52% | 3089 | 48% |
|  |  | P1 | 3168 | 34 | 248 | 52% | 3150 | 49% |
|  |  | E1 | 3085 | 31 | 300 | 48% | 3104 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2831 | 28 | 436 | 49% | 2822 | 32% |
|  |  | P1 | 2795 | 41 | 192 | 46% | 2831 | 35% |
|  |  | E1 | 2731 | 30 | 382 | 46% | 2769 | 31% |