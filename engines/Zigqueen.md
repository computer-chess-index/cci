# Engine: Zigqueen

Author: Matthias Stier

Home: https://github.com/stierms/zigqueen

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3313<sub>(+38) | 3563<sub>(+61) | 3599<sub>(+35) |  |
| 6.5.0 | 2026-10-21 | 3275<sub>(+71) | 3502<sub>(+46) | 3564<sub>(+20) |  |
| 6.4.0 | 2026-10-10 | 3204<sub>(+26) | 3456<sub>(+19) | 3544<sub>(+7) |  |
| 6.3.0 | 2026-09-25 | 3178<sub>(+190) | 3437<sub>(+75) | 3537<sub>(+134) |  |
| 6.1.1 | 2026-09-03 | 2988 | 3362 | 3403 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3411<sub>(+9) | 3515<sub>(-63) | 3621<sub>(+18) |  |
| 6.5.0 | 2026-10-21 | 3402<sub>(+73) | 3578<sub>(+79) | 3603<sub>(+51) |  |
| 6.4.0 | 2026-10-10 | 3329<sub>(+129) | 3499<sub>(+46) | 3552<sub>(-24) |  |
| 6.3.0 | 2026-09-25 | 3200<sub>(+48) | 3453<sub>(+37) | 3576<sub>(+101) |  |
| 6.1.1 | 2026-09-03 | 3152 | 3416 | 3475 |  |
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

Generated: 2026-12-05 05:45:33

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.1", "6.3.0", "6.4.0", "6.5.0", "6.6.0"]
  y-axis "Elo Rating" 2900 --> 3700
  line "E1: STC (8.0+0.08s)" [2988, 3178, 3204, 3275, 3313]
  line "E1: LTC (60.0+0.60s)" [3362, 3437, 3456, 3502, 3563]
  line "E1: VLTC (2m24s+1.12s)" [3403, 3537, 3544, 3564, 3599]
  line "P1: STC (8.0+0.08s)" [3152, 3200, 3329, 3402, 3411]
  line "P1: LTC (60.0+0.60s)" [3416, 3453, 3499, 3578, 3515]
  line "P1: VLTC (2m24s+1.12s)" [3475, 3576, 3552, 3603, 3621]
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
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3621 | 52 | 80 | 50% | 3621 | 95% |
|  |  | E1 | 3599 | 41 | 136 | 51% | 3592 | 89% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3515 | 76 | 40 | 45% | 3549 | 80% |
|  |  | E1 | 3563 | 36 | 180 | 52% | 3548 | 81% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3411 | 66 | 52 | 46% | 3437 | 85% |
|  |  | E1 | 3313 | 41 | 146 | 51% | 3306 | 75% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3564 | 37 | 172 | 52% | 3551 | 84% |
|  |  | P1 | 3603 | 50 | 92 | 50% | 3603 | 87% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3502 | 37 | 170 | 52% | 3490 | 82% |
|  |  | P1 | 3578 | 50 | 92 | 49% | 3580 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3275 | 36 | 192 | 52% | 3262 | 72% |
|  |  | P1 | 3402 | 49 | 100 | 53% | 3380 | 80% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3552 | 56 | 72 | 54% | 3524 | 89% |
|  |  | E1 | 3544 | 44 | 120 | 53% | 3528 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3499 | 65 | 56 | 56% | 3456 | 80% |
|  |  | E1 | 3456 | 47 | 108 | 50% | 3449 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3329 | 51 | 100 | 55% | 3290 | 62% |
|  |  | E1 | 3204 | 32 | 250 | 56% | 3158 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3576 | 71 | 44 | 47% | 3599 | 89% |
|  |  | E1 | 3537 | 47 | 104 | 47% | 3556 | 83% |
|  |  | T1 | 3525 | 37 | 174 | 47% | 3544 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3437 | 51 | 92 | 49% | 3444 | 78% |
|  |  | T1 | 3487 | 43 | 126 | 50% | 3488 | 82% |
|  |  | P1 | 3453 | 54 | 76 | 49% | 3461 | 95% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3178 | 42 | 146 | 48% | 3191 | 66% |
|  |  | T1 | 3258 | 41 | 147 | 53% | 3231 | 70% |
|  |  | P1 | 3200 | 45 | 128 | 42% | 3256 | 67% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3478 | 45 | 114 | 50% | 3475 | 85% |
|  |  | P1 | 3475 | 57 | 78 | 58% | 3372 | 73% |
|  |  | E1 | 3403 | 49 | 124 | 59% | 3218 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3432 | 35 | 200 | 48% | 3447 | 78% |
|  |  | P1 | 3416 | 68 | 78 | 70% | 3001 | 47% |
|  |  | E1 | 3362 | 53 | 116 | 68% | 2984 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3173 | 34 | 240 | 52% | 3160 | 57% |
|  |  | P1 | 3152 | 73 | 54 | 56% | 3073 | 56% |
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