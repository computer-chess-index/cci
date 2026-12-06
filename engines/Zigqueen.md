# Engine: Zigqueen

Author: Matthias Stier

Home: https://github.com/stierms/zigqueen

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3312<sub>(+38) | 3561<sub>(+60) | 3603<sub>(+40) |  |
| 6.5.0 | 2026-10-21 | 3274<sub>(+72) | 3501<sub>(+48) | 3563<sub>(+21) |  |
| 6.4.0 | 2026-10-10 | 3202<sub>(+27) | 3453<sub>(+17) | 3542<sub>(+6) |  |
| 6.3.0 | 2026-09-25 | 3175<sub>(+189) | 3436<sub>(+76) | 3536<sub>(+134) |  |
| 6.1.1 | 2026-09-03 | 2986 | 3360 | 3402 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3406<sub>(+9) | 3509<sub>(-63) | 3614<sub>(+16) |  |
| 6.5.0 | 2026-10-21 | 3397<sub>(+75) | 3572<sub>(+80) | 3598<sub>(+52) |  |
| 6.4.0 | 2026-10-10 | 3322<sub>(+129) | 3492<sub>(+45) | 3546<sub>(-25) |  |
| 6.3.0 | 2026-09-25 | 3193<sub>(+45) | 3447<sub>(+37) | 3571<sub>(+101) |  |
| 6.1.1 | 2026-09-03 | 3148 | 3410 | 3470 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.3.0 | 2026-09-25 | 3258<sub>(+85) | 3487<sub>(+55) | 3525<sub>(+47) |  |
| 6.1.1 | 2026-09-03 | 3173<sub>(-27) | 3432<sub>(+81) | 3478<sub>(-13) |  |
| 6.1.0 | 2026-08-31 | 3200<sub>(+75) | 3351<sub>(-12) | 3491<sub>(+88) |  |
| 6.0.0 | 2026-08-19 | 3125<sub>(+116) | 3363<sub>(+37) | 3403<sub>(+17) |  |
| 5.8.3 | 2026-07-25 | 3009 | 3326 | 3386 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Zigqueen+<version>&body=###%20Engine%20name%0AZigqueen%0A%0A###%20Version%0A6.3.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 10:18:43

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.1", "6.3.0", "6.4.0", "6.5.0", "6.6.0"]
  y-axis "Elo Rating" 2900 --> 3700
  line "E1: STC (8.0+0.08s)" [2986, 3175, 3202, 3274, 3312]
  line "E1: LTC (60.0+0.60s)" [3360, 3436, 3453, 3501, 3561]
  line "E1: VLTC (2m24s+1.12s)" [3402, 3536, 3542, 3563, 3603]
  line "P1: STC (8.0+0.08s)" [3148, 3193, 3322, 3397, 3406]
  line "P1: LTC (60.0+0.60s)" [3410, 3447, 3492, 3572, 3509]
  line "P1: VLTC (2m24s+1.12s)" [3470, 3571, 3546, 3598, 3614]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["5.8.3", "6.0.0", "6.1.0", "6.1.1", "6.3.0"]
  y-axis "Elo Rating" 3000 --> 3600
  line "T1: STC (8.0+0.08s)" [3009, 3125, 3200, 3173, 3258]
  line "T1: LTC (60.0+0.60s)" [3326, 3363, 3351, 3432, 3487]
  line "T1: VLTC (2m24s+1.12s)" [3386, 3403, 3491, 3478, 3525]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3614 | 52 | 80 | 50% | 3614 | 95% |
|  |  | E1 | 3603 | 40 | 140 | 52% | 3591 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3509 | 76 | 40 | 45% | 3542 | 80% |
|  |  | E1 | 3561 | 36 | 180 | 52% | 3546 | 81% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3406 | 64 | 56 | 46% | 3429 | 82% |
|  |  | E1 | 3312 | 41 | 146 | 51% | 3303 | 75% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3563 | 37 | 172 | 52% | 3549 | 84% |
|  |  | P1 | 3598 | 50 | 92 | 50% | 3598 | 87% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3501 | 37 | 170 | 52% | 3488 | 82% |
|  |  | P1 | 3572 | 50 | 92 | 49% | 3575 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3274 | 36 | 192 | 52% | 3260 | 72% |
|  |  | P1 | 3397 | 49 | 100 | 53% | 3375 | 80% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3546 | 56 | 72 | 54% | 3518 | 89% |
|  |  | E1 | 3542 | 44 | 120 | 53% | 3525 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3492 | 65 | 56 | 56% | 3449 | 80% |
|  |  | E1 | 3453 | 47 | 108 | 50% | 3447 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3322 | 51 | 100 | 55% | 3283 | 62% |
|  |  | E1 | 3202 | 32 | 250 | 56% | 3156 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3571 | 71 | 44 | 47% | 3594 | 89% |
|  |  | E1 | 3536 | 47 | 104 | 47% | 3555 | 83% |
|  |  | T1 | 3525 | 37 | 174 | 47% | 3544 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3436 | 51 | 92 | 49% | 3443 | 78% |
|  |  | T1 | 3487 | 43 | 126 | 50% | 3488 | 82% |
|  |  | P1 | 3447 | 54 | 76 | 49% | 3456 | 95% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3175 | 42 | 150 | 48% | 3190 | 67% |
|  |  | T1 | 3258 | 41 | 147 | 53% | 3231 | 70% |
|  |  | P1 | 3193 | 45 | 128 | 42% | 3249 | 67% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3478 | 45 | 114 | 50% | 3475 | 85% |
|  |  | P1 | 3470 | 57 | 78 | 58% | 3367 | 73% |
|  |  | E1 | 3402 | 49 | 124 | 59% | 3217 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3432 | 35 | 200 | 48% | 3447 | 78% |
|  |  | P1 | 3410 | 68 | 78 | 70% | 2996 | 47% |
|  |  | E1 | 3360 | 53 | 116 | 68% | 2982 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3173 | 34 | 240 | 52% | 3160 | 57% |
|  |  | P1 | 3148 | 73 | 54 | 56% | 3069 | 56% |
|  |  | E1 | 2986 | 57 | 88 | 54% | 2951 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3491 | 41 | 140 | 53% | 3472 | 81% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3351 | 47 | 112 | 49% | 3357 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3200 | 44 | 136 | 49% | 3209 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3403 | 45 | 120 | 50% | 3399 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3363 | 39 | 160 | 50% | 3362 | 74% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3125 | 45 | 132 | 50% | 3123 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.8.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3386 | 33 | 228 | 48% | 3399 | 76% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3326 | 40 | 160 | 51% | 3318 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3009 | 38 | 188 | 54% | 2977 | 57% |