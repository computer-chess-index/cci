# Engine: Pawnstar

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/pawnstar

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2745<sub>(-58) | 3094<sub>(+4) | 3190<sub>(+19) |  |
| 2.3.0 | 2026-11-08 | 2803<sub>(+50) | 3090<sub>(-4) | 3171<sub>(+9) |  |
| 2.2.0 | 2026-11-07 | 2753<sub>(+6) | 3094<sub>(+16) | 3162<sub>(-29) |  |
| 2.1.0 | 2026-10-31 | 2747<sub>(-21) | 3078<sub>(-42) | 3191<sub>(+41) |  |
| 1.0.0 | 2026-10-15 | 2768<sub>(+81) | 3120<sub>(+81) | 3150<sub>(+9) |  |
| 0.13.593 | 2026-06-30 | 2687 | 3039 | 3141 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2822<sub>(-21) | 3170<sub>(+14) | 3235<sub>(-1) |  |
| 2.3.0 | 2026-11-08 | 2843<sub>(+17) | 3156<sub>(-19) | 3236<sub>(+15) |  |
| 2.2.0 | 2026-11-07 | 2826<sub>(-6) | 3175<sub>(0) | 3221<sub>(-8) |  |
| 2.1.0 | 2026-10-31 | 2832<sub>(-41) | 3175<sub>(+13) | 3229<sub>(-19) |  |
| 1.0.0 | 2026-10-15 | 2873<sub>(+73) | 3162<sub>(-12) | 3248<sub>(+67) |  |
| 0.13.593 | 2026-06-30 | 2800 | 3174 | 3181 |  |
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

Generated: 2026-12-07 07:00:32

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.13.593", "1.0.0", "2.1.0", "2.2.0", "2.3.0", "2.3.1"]
  y-axis "Elo Rating" 2600 --> 3300
  line "E1: STC (8.0+0.08s)" [2687, 2768, 2747, 2753, 2803, 2745]
  line "E1: LTC (60.0+0.60s)" [3039, 3120, 3078, 3094, 3090, 3094]
  line "E1: VLTC (2m24s+1.12s)" [3141, 3150, 3191, 3162, 3171, 3190]
  line "P1: STC (8.0+0.08s)" [2800, 2873, 2832, 2826, 2843, 2822]
  line "P1: LTC (60.0+0.60s)" [3174, 3162, 3175, 3175, 3156, 3170]
  line "P1: VLTC (2m24s+1.12s)" [3181, 3248, 3229, 3221, 3236, 3235]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3235 | 35 | 216 | 49% | 3244 | 59% |
|  |  | E1 | 3190 | 28 | 336 | 51% | 3183 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3170 | 31 | 288 | 47% | 3189 | 59% |
|  |  | E1 | 3094 | 28 | 364 | 52% | 3078 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2822 | 37 | 224 | 50% | 2830 | 38% |
|  |  | E1 | 2745 | 28 | 430 | 47% | 2770 | 35% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3236 | 43 | 144 | 48% | 3251 | 59% |
|  |  | E1 | 3171 | 35 | 220 | 49% | 3177 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3156 | 36 | 210 | 52% | 3143 | 60% |
|  |  | E1 | 3090 | 30 | 306 | 46% | 3121 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2803 | 30 | 332 | 48% | 2823 | 40% |
|  |  | P1 | 2843 | 32 | 290 | 46% | 2874 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3221 | 38 | 178 | 53% | 3202 | 63% |
|  |  | E1 | 3162 | 32 | 262 | 51% | 3158 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3175 | 48 | 116 | 48% | 3190 | 60% |
|  |  | E1 | 3094 | 32 | 280 | 53% | 3073 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2826 | 50 | 126 | 51% | 2815 | 36% |
|  |  | E1 | 2753 | 32 | 292 | 53% | 2726 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3191 | 28 | 340 | 53% | 3168 | 64% |
|  |  | P1 | 3229 | 34 | 232 | 47% | 3248 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3175 | 41 | 152 | 49% | 3181 | 63% |
|  |  | E1 | 3078 | 29 | 344 | 54% | 3048 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2832 | 38 | 212 | 45% | 2878 | 40% |
|  |  | E1 | 2747 | 37 | 228 | 49% | 2757 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3248 | 40 | 160 | 50% | 3251 | 66% |
|  |  | E1 | 3150 | 34 | 232 | 50% | 3147 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3162 | 39 | 180 | 50% | 3158 | 58% |
|  |  | E1 | 3120 | 32 | 276 | 51% | 3113 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2873 | 39 | 198 | 52% | 2854 | 45% |
|  |  | E1 | 2768 | 28 | 394 | 47% | 2793 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.13.593 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3141 | 30 | 312 | 47% | 3162 | 51% |
|  |  | T1 | 3200 | 26 | 432 | 50% | 3189 | 53% |
|  |  | P1 | 3181 | 35 | 220 | 46% | 3212 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3039 | 31 | 300 | 48% | 3058 | 53% |
|  |  | T1 | 3125 | 26 | 450 | 52% | 3089 | 48% |
|  |  | P1 | 3174 | 34 | 248 | 52% | 3155 | 49% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2831 | 28 | 436 | 49% | 2822 | 32% |
|  |  | P1 | 2800 | 41 | 192 | 46% | 2838 | 35% |
|  |  | E1 | 2687 | 30 | 382 | 46% | 2724 | 31% |