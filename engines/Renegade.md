# Engine: Renegade

Author: Krisztián Peőcz

Home: https://github.com/pkrisz99/Renegade

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.1 | 2026-07-14 | 3298<sub>(-12) | 3551<sub>(+10) | 3613<sub>(-1) |  |
| 1.3.0 | 2026-06-17 | 3310 | 3541 | 3614 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.1 | 2026-07-14 | 3356<sub>(+16) | 3528<sub>(+50) | 3569<sub>(+27) |  |
| 1.3.0 | 2026-06-17 | 3340 | 3478 | 3542 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.1 | 2026-07-14 | 3359<sub>(+4) | 3524<sub>(-1) | 3549<sub>(-2) |  |
| 1.3.0 | 2026-06-17 | 3355 | 3525 | 3551 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Renegade+<version>&body=###%20Engine%20name%0ARenegade%0A%0A###%20Version%0A1.3.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:42:39

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.0", "1.3.1"]
  y-axis "Elo Rating" 3200 --> 3700
  line "E1: STC (8.0+0.08s)" [3310, 3298]
  line "E1: LTC (60.0+0.60s)" [3541, 3551]
  line "E1: VLTC (2m24s+1.12s)" [3614, 3613]
  line "P1: STC (8.0+0.08s)" [3340, 3356]
  line "P1: LTC (60.0+0.60s)" [3478, 3528]
  line "P1: VLTC (2m24s+1.12s)" [3542, 3569]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.0", "1.3.1"]
  y-axis "Elo Rating" 3300 --> 3600
  line "T1: STC (8.0+0.08s)" [3355, 3359]
  line "T1: LTC (60.0+0.60s)" [3525, 3524]
  line "T1: VLTC (2m24s+1.12s)" [3551, 3549]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3569 | 37 | 186 | 55% | 3502 | 77% |
|  |  | E1 | 3613 | 29 | 288 | 53% | 3526 | 79% |
|  |  | T1 | 3549 | 33 | 206 | 50% | 3553 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3528 | 34 | 228 | 56% | 3449 | 74% |
|  |  | E1 | 3551 | 28 | 328 | 55% | 3480 | 73% |
|  |  | T1 | 3524 | 31 | 244 | 49% | 3530 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3298 | 22 | 558 | 46% | 3324 | 64% |
|  |  | T1 | 3359 | 26 | 380 | 52% | 3347 | 70% |
|  |  | P1 | 3356 | 31 | 260 | 49% | 3360 | 70% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3551 | 33 | 226 | 54% | 3511 | 81% |
|  |  | P1 | 3542 | 96 | 40 | 78% | 3127 | 40% |
|  |  | E1 | 3614 | 66 | 66 | 61% | 3347 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3525 | 31 | 260 | 53% | 3474 | 77% |
|  |  | P1 | 3478 | 101 | 32 | 73% | 3231 | 53% |
|  |  | E1 | 3541 | 50 | 104 | 56% | 3456 | 71% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3355 | 35 | 218 | 53% | 3297 | 66% |
|  |  | P1 | 3340 | 59 | 76 | 56% | 3291 | 64% |
|  |  | E1 | 3310 | 44 | 144 | 52% | 3255 | 55% |