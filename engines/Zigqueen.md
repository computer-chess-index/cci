# Engine: Zigqueen

Author: Matthias Stier

Home: https://github.com/stierms/zigqueen

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3314<sub>(+38) | 3563<sub>(+61) | 3605<sub>(+41) |  |
| 6.5.0 | 2026-10-21 | 3276<sub>(+71) | 3502<sub>(+46) | 3564<sub>(+19) |  |
| 6.4.0 | 2026-10-10 | 3205<sub>(+27) | 3456<sub>(+18) | 3545<sub>(+9) |  |
| 6.3.0 | 2026-09-25 | 3178<sub>(+190) | 3438<sub>(+76) | 3536<sub>(+131) |  |
| 6.1.1 | 2026-09-03 | 2988 | 3362 | 3405 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3414<sub>(+8) | 3518<sub>(-64) | 3623<sub>(+16) |  |
| 6.5.0 | 2026-10-21 | 3406<sub>(+74) | 3582<sub>(+80) | 3607<sub>(+51) |  |
| 6.4.0 | 2026-10-10 | 3332<sub>(+130) | 3502<sub>(+46) | 3556<sub>(-24) |  |
| 6.3.0 | 2026-09-25 | 3202<sub>(+46) | 3456<sub>(+36) | 3580<sub>(+101) |  |
| 6.1.1 | 2026-09-03 | 3156 | 3420 | 3479 |  |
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

Generated: 2026-12-07 07:42:35

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.1", "6.3.0", "6.4.0", "6.5.0", "6.6.0"]
  y-axis "Elo Rating" 2900 --> 3700
  line "E1: STC (8.0+0.08s)" [2988, 3178, 3205, 3276, 3314]
  line "E1: LTC (60.0+0.60s)" [3362, 3438, 3456, 3502, 3563]
  line "E1: VLTC (2m24s+1.12s)" [3405, 3536, 3545, 3564, 3605]
  line "P1: STC (8.0+0.08s)" [3156, 3202, 3332, 3406, 3414]
  line "P1: LTC (60.0+0.60s)" [3420, 3456, 3502, 3582, 3518]
  line "P1: VLTC (2m24s+1.12s)" [3479, 3580, 3556, 3607, 3623]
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
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3623 | 52 | 80 | 50% | 3623 | 95% |
|  |  | E1 | 3605 | 40 | 140 | 52% | 3592 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3518 | 76 | 40 | 45% | 3552 | 80% |
|  |  | E1 | 3563 | 36 | 180 | 52% | 3549 | 81% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3414 | 64 | 56 | 46% | 3438 | 82% |
|  |  | E1 | 3314 | 41 | 146 | 51% | 3306 | 75% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3564 | 37 | 172 | 52% | 3551 | 84% |
|  |  | P1 | 3607 | 50 | 92 | 50% | 3607 | 87% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3502 | 37 | 170 | 52% | 3491 | 82% |
|  |  | P1 | 3582 | 50 | 92 | 49% | 3583 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3276 | 36 | 192 | 52% | 3262 | 72% |
|  |  | P1 | 3406 | 49 | 100 | 53% | 3384 | 80% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3556 | 56 | 72 | 54% | 3528 | 89% |
|  |  | E1 | 3545 | 44 | 120 | 53% | 3528 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3502 | 65 | 56 | 56% | 3459 | 80% |
|  |  | E1 | 3456 | 47 | 108 | 50% | 3449 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3332 | 51 | 100 | 55% | 3293 | 62% |
|  |  | E1 | 3205 | 32 | 250 | 56% | 3159 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3580 | 71 | 44 | 47% | 3602 | 89% |
|  |  | E1 | 3536 | 46 | 108 | 47% | 3555 | 83% |
|  |  | T1 | 3525 | 37 | 174 | 47% | 3544 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3438 | 51 | 92 | 49% | 3444 | 78% |
|  |  | T1 | 3487 | 43 | 126 | 50% | 3488 | 82% |
|  |  | P1 | 3456 | 54 | 76 | 49% | 3464 | 95% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3178 | 42 | 150 | 48% | 3191 | 67% |
|  |  | T1 | 3258 | 41 | 147 | 53% | 3231 | 70% |
|  |  | P1 | 3202 | 44 | 132 | 42% | 3256 | 68% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3478 | 45 | 114 | 50% | 3475 | 85% |
|  |  | P1 | 3479 | 57 | 78 | 58% | 3375 | 73% |
|  |  | E1 | 3405 | 49 | 124 | 59% | 3218 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3432 | 35 | 200 | 48% | 3447 | 78% |
|  |  | P1 | 3420 | 68 | 78 | 70% | 3004 | 47% |
|  |  | E1 | 3362 | 53 | 116 | 68% | 2985 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3173 | 34 | 240 | 52% | 3160 | 57% |
|  |  | P1 | 3156 | 73 | 54 | 56% | 3077 | 56% |
|  |  | E1 | 2988 | 57 | 88 | 54% | 2952 | 58% |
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