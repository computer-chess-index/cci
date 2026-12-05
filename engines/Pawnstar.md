# Engine: Pawnstar

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/pawnstar

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2743<sub>(-60) | 3093<sub>(+3) | 3193<sub>(+25) |  |
| 2.3.0 | 2026-11-08 | 2803<sub>(+50) | 3090<sub>(-3) | 3168<sub>(+6) |  |
| 2.2.0 | 2026-11-07 | 2753<sub>(+6) | 3093<sub>(+16) | 3162<sub>(-28) |  |
| 2.1.0 | 2026-10-31 | 2747<sub>(-19) | 3077<sub>(-43) | 3190<sub>(+42) |  |
| 1.0.0 | 2026-10-15 | 2766<sub>(+79) | 3120<sub>(+81) | 3148<sub>(+8) |  |
| 0.13.593 | 2026-06-30 | 2687 | 3039 | 3140 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2812<sub>(-27) | 3167<sub>(+15) | 3231<sub>(-1) |  |
| 2.3.0 | 2026-11-08 | 2839<sub>(+16) | 3152<sub>(-21) | 3232<sub>(+14) |  |
| 2.2.0 | 2026-11-07 | 2823<sub>(-7) | 3173<sub>(0) | 3218<sub>(-7) |  |
| 2.1.0 | 2026-10-31 | 2830<sub>(-40) | 3173<sub>(+15) | 3225<sub>(-19) |  |
| 1.0.0 | 2026-10-15 | 2870<sub>(+73) | 3158<sub>(-13) | 3244<sub>(+66) |  |
| 0.13.593 | 2026-06-30 | 2797 | 3171 | 3178 |  |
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

Generated: 2026-12-05 05:41:30

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.13.593", "1.0.0", "2.1.0", "2.2.0", "2.3.0", "2.3.1"]
  y-axis "Elo Rating" 2600 --> 3300
  line "E1: STC (8.0+0.08s)" [2687, 2766, 2747, 2753, 2803, 2743]
  line "E1: LTC (60.0+0.60s)" [3039, 3120, 3077, 3093, 3090, 3093]
  line "E1: VLTC (2m24s+1.12s)" [3140, 3148, 3190, 3162, 3168, 3193]
  line "P1: STC (8.0+0.08s)" [2797, 2870, 2830, 2823, 2839, 2812]
  line "P1: LTC (60.0+0.60s)" [3171, 3158, 3173, 3173, 3152, 3167]
  line "P1: VLTC (2m24s+1.12s)" [3178, 3244, 3225, 3218, 3232, 3231]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3231 | 35 | 216 | 49% | 3240 | 59% |
|  |  | E1 | 3193 | 28 | 328 | 51% | 3183 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3167 | 31 | 268 | 47% | 3187 | 61% |
|  |  | E1 | 3093 | 28 | 360 | 52% | 3077 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2812 | 38 | 212 | 49% | 2827 | 38% |
|  |  | E1 | 2743 | 28 | 430 | 47% | 2770 | 35% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3232 | 43 | 144 | 48% | 3247 | 59% |
|  |  | E1 | 3168 | 35 | 216 | 49% | 3178 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3152 | 36 | 210 | 52% | 3139 | 60% |
|  |  | E1 | 3090 | 30 | 306 | 46% | 3120 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2803 | 30 | 332 | 48% | 2823 | 40% |
|  |  | P1 | 2839 | 32 | 290 | 46% | 2870 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3218 | 38 | 178 | 53% | 3200 | 63% |
|  |  | E1 | 3162 | 32 | 262 | 51% | 3158 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3173 | 48 | 116 | 48% | 3186 | 60% |
|  |  | E1 | 3093 | 32 | 280 | 53% | 3073 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2823 | 50 | 126 | 51% | 2811 | 36% |
|  |  | E1 | 2753 | 32 | 292 | 53% | 2726 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3190 | 28 | 340 | 53% | 3168 | 64% |
|  |  | P1 | 3225 | 34 | 232 | 47% | 3245 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3173 | 41 | 152 | 49% | 3178 | 63% |
|  |  | E1 | 3077 | 29 | 344 | 54% | 3047 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2830 | 38 | 212 | 45% | 2876 | 40% |
|  |  | E1 | 2747 | 37 | 228 | 49% | 2755 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3244 | 40 | 160 | 50% | 3248 | 66% |
|  |  | E1 | 3148 | 34 | 232 | 50% | 3147 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3158 | 39 | 180 | 50% | 3155 | 58% |
|  |  | E1 | 3120 | 32 | 276 | 51% | 3113 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2870 | 39 | 198 | 52% | 2851 | 45% |
|  |  | E1 | 2766 | 28 | 394 | 47% | 2792 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.13.593 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3140 | 30 | 312 | 47% | 3162 | 51% |
|  |  | T1 | 3200 | 26 | 432 | 50% | 3189 | 53% |
|  |  | P1 | 3178 | 35 | 220 | 46% | 3209 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3039 | 31 | 300 | 48% | 3058 | 53% |
|  |  | T1 | 3125 | 26 | 450 | 52% | 3089 | 48% |
|  |  | P1 | 3171 | 34 | 248 | 52% | 3152 | 49% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2831 | 28 | 436 | 49% | 2822 | 32% |
|  |  | P1 | 2797 | 41 | 192 | 46% | 2834 | 35% |
|  |  | E1 | 2687 | 30 | 382 | 46% | 2724 | 31% |