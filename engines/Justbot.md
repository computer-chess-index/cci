# Engine: Justbot

Author: Hassan Fakih

Home: https://github.com/HasanFakih21/JustBot

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-25 | 3421<sub>(+47) | 3614<sub>(+43) | 3668<sub>(+55) |  |
| 0.5.0 | 2026-09-24 | 3374<sub>(+376) | 3571<sub>(+288) | 3613<sub>(+269) |  |
| 0.3.0 | 2026-07-19 | 2998 | 3283 | 3344 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-25 | 3444<sub>(+47) | 3582<sub>(+37) | 3586<sub>(+21) |  |
| 0.5.0 | 2026-09-24 | 3397<sub>(+359) | 3545<sub>(+258) | 3565<sub>(+232) |  |
| 0.3.0 | 2026-07-19 | 3038 | 3287 | 3333 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-09-24 | 3382<sub>(+84) | 3542<sub>(+86) | 3552<sub>(+28) |  |
| 0.4.0 | 2026-08-11 | 3298<sub>(+231) | 3456<sub>(+178) | 3524<sub>(+192) |  |
| 0.3.0 | 2026-07-19 | 3067<sub>(+484) | 3278<sub>(+380) | 3332<sub>(+365) |  |
| 0.2.0 | 2026-06-24 | 2583<sub>(+555) | 2898<sub>(+577) | 2967<sub>(+550) |  |
| 0.1.0 | 2026-06-09 | 2028 | 2321 | 2417 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Justbot+<version>&body=###%20Engine%20name%0AJustbot%0A%0A###%20Version%0A0.5.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:39:38

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.0", "0.5.0", "0.6.0"]
  y-axis "Elo Rating" 2900 --> 3700
  line "E1: STC (8.0+0.08s)" [2998, 3374, 3421]
  line "E1: LTC (60.0+0.60s)" [3283, 3571, 3614]
  line "E1: VLTC (2m24s+1.12s)" [3344, 3613, 3668]
  line "P1: STC (8.0+0.08s)" [3038, 3397, 3444]
  line "P1: LTC (60.0+0.60s)" [3287, 3545, 3582]
  line "P1: VLTC (2m24s+1.12s)" [3333, 3565, 3586]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.1.0", "0.2.0", "0.3.0", "0.4.0", "0.5.0"]
  y-axis "Elo Rating" 2000 --> 3600
  line "T1: STC (8.0+0.08s)" [2028, 2583, 3067, 3298, 3382]
  line "T1: LTC (60.0+0.60s)" [2321, 2898, 3278, 3456, 3542]
  line "T1: VLTC (2m24s+1.12s)" [2417, 2967, 3332, 3524, 3552]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3586 | 105 | 20 | 53% | 3565 | 85% |
|  |  | E1 | 3668 | 39 | 150 | 50% | 3668 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3582 | 91 | 28 | 54% | 3559 | 79% |
|  |  | E1 | 3614 | 47 | 104 | 51% | 3605 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3444 | 33 | 224 | 53% | 3424 | 78% |
|  |  | E1 | 3421 | 25 | 392 | 52% | 3406 | 72% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3613 | 31 | 246 | 51% | 3607 | 79% |
|  |  | T1 | 3552 | 36 | 178 | 52% | 3542 | 88% |
|  |  | P1 | 3565 | 45 | 116 | 53% | 3538 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3571 | 30 | 268 | 51% | 3564 | 81% |
|  |  | T1 | 3542 | 31 | 244 | 55% | 3511 | 83% |
|  |  | P1 | 3545 | 35 | 188 | 53% | 3525 | 83% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3374 | 25 | 396 | 51% | 3364 | 68% |
|  |  | T1 | 3382 | 36 | 194 | 53% | 3364 | 74% |
|  |  | P1 | 3397 | 37 | 178 | 51% | 3386 | 74% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3524 | 81 | 36 | 56% | 3482 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3456 | 66 | 56 | 51% | 3445 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3298 | 59 | 76 | 47% | 3316 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3344 | 27 | 350 | 50% | 3341 | 65% |
|  |  | T1 | 3332 | 26 | 376 | 53% | 3310 | 65% |
|  |  | P1 | 3333 | 36 | 208 | 51% | 3326 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3283 | 28 | 340 | 50% | 3286 | 63% |
|  |  | T1 | 3278 | 27 | 352 | 50% | 3275 | 68% |
|  |  | P1 | 3287 | 32 | 252 | 50% | 3290 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2998 | 27 | 400 | 45% | 3035 | 47% |
|  |  | T1 | 3067 | 27 | 384 | 51% | 3059 | 50% |
|  |  | P1 | 3038 | 34 | 242 | 48% | 3063 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2967 | 37 | 212 | 50% | 2957 | 50% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2898 | 32 | 296 | 47% | 2917 | 42% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2583 | 36 | 252 | 46% | 2622 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2417 | 36 | 278 | 49% | 2438 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2321 | 35 | 284 | 49% | 2327 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2028 | 37 | 266 | 48% | 2041 | 21% |