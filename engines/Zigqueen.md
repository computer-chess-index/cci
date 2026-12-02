# Engine: Zigqueen

Author: Matthias Stier

Home: https://github.com/stierms/zigqueen

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3363<sub>(+39) | 3614<sub>(+62) | 3650<sub>(+36) |  |
| 6.5.0 | 2026-10-21 | 3324<sub>(+72) | 3552<sub>(+46) | 3614<sub>(+19) |  |
| 6.4.0 | 2026-10-10 | 3252<sub>(+36) | 3506<sub>(+19) | 3595<sub>(+1) |  |
| 6.3.0 | 2026-09-25 | 3216<sub>(+181) | 3487<sub>(+77) | 3594<sub>(+141) |  |
| 6.1.1 | 2026-09-03 | 3035 | 3410 | 3453 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.6.0 | 2026-11-18 | 3407<sub>(+9) | 3510<sub>(-63) | 3615<sub>(+17) |  |
| 6.5.0 | 2026-10-21 | 3398<sub>(+73) | 3573<sub>(+79) | 3598<sub>(+50) |  |
| 6.4.0 | 2026-10-10 | 3325<sub>(+128) | 3494<sub>(+47) | 3548<sub>(-20) |  |
| 6.3.0 | 2026-09-25 | 3197<sub>(+49) | 3447<sub>(+36) | 3568<sub>(+97) |  |
| 6.1.1 | 2026-09-03 | 3148 | 3411 | 3471 |  |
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

Generated: 2026-12-02 05:45:35

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.1", "6.3.0", "6.4.0", "6.5.0", "6.6.0"]
  y-axis "Elo Rating" 3000 --> 3700
  line "E1: STC (8.0+0.08s)" [3035, 3216, 3252, 3324, 3363]
  line "E1: LTC (60.0+0.60s)" [3410, 3487, 3506, 3552, 3614]
  line "E1: VLTC (2m24s+1.12s)" [3453, 3594, 3595, 3614, 3650]
  line "P1: STC (8.0+0.08s)" [3148, 3197, 3325, 3398, 3407]
  line "P1: LTC (60.0+0.60s)" [3411, 3447, 3494, 3573, 3510]
  line "P1: VLTC (2m24s+1.12s)" [3471, 3568, 3548, 3598, 3615]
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
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3650 | 41 | 136 | 51% | 3642 | 89% |
|  |  | P1 | 3615 | 53 | 76 | 50% | 3615 | 95% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3614 | 36 | 180 | 52% | 3599 | 81% |
|  |  | P1 | 3510 | 76 | 40 | 45% | 3542 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3407 | 66 | 52 | 46% | 3433 | 85% |
|  |  | E1 | 3363 | 42 | 142 | 51% | 3355 | 74% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3598 | 50 | 92 | 50% | 3598 | 87% |
|  |  | E1 | 3614 | 37 | 172 | 52% | 3600 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3573 | 50 | 92 | 49% | 3575 | 86% |
|  |  | E1 | 3552 | 37 | 170 | 52% | 3540 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3398 | 49 | 100 | 53% | 3376 | 80% |
|  |  | E1 | 3324 | 36 | 192 | 52% | 3310 | 72% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3548 | 56 | 72 | 54% | 3519 | 89% |
|  |  | E1 | 3595 | 44 | 120 | 53% | 3578 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3494 | 65 | 56 | 56% | 3451 | 80% |
|  |  | E1 | 3506 | 47 | 108 | 50% | 3499 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3325 | 51 | 100 | 55% | 3286 | 62% |
|  |  | E1 | 3252 | 32 | 250 | 56% | 3208 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3525 | 37 | 174 | 47% | 3544 | 79% |
|  |  | P1 | 3568 | 78 | 36 | 46% | 3595 | 92% |
|  |  | E1 | 3594 | 48 | 100 | 48% | 3607 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3487 | 43 | 126 | 50% | 3488 | 82% |
|  |  | P1 | 3447 | 55 | 72 | 49% | 3456 | 94% |
|  |  | E1 | 3487 | 51 | 92 | 49% | 3494 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3258 | 41 | 147 | 53% | 3231 | 70% |
|  |  | P1 | 3197 | 47 | 116 | 42% | 3255 | 66% |
|  |  | E1 | 3216 | 44 | 134 | 47% | 3236 | 64% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3471 | 57 | 78 | 58% | 3368 | 73% |
|  |  | E1 | 3453 | 49 | 124 | 59% | 3267 | 57% |
|  |  | T1 | 3478 | 45 | 114 | 50% | 3475 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3411 | 68 | 78 | 70% | 2997 | 47% |
|  |  | E1 | 3410 | 53 | 116 | 68% | 3032 | 55% |
|  |  | T1 | 3432 | 35 | 200 | 48% | 3447 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3148 | 73 | 54 | 56% | 3069 | 56% |
|  |  | E1 | 3035 | 57 | 88 | 54% | 3000 | 58% |
|  |  | T1 | 3173 | 34 | 240 | 52% | 3160 | 57% |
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