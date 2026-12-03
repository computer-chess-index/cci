# Engine: Endspiel

Author: Thilo Horstmann

Home: https://github.com/thilo11/endspiel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3021<sub>(+27) | 3343<sub>(-6) | 3403<sub>(+24) |  |
| 2.3.0 | 2026-11-12 | 2994<sub>(-30) | 3349<sub>(+14) | 3379<sub>(-23) |  |
| 2.2.0 | 2026-10-30 | 3024 | 3335 | 3402 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3060<sub>(-3) | 3260<sub>(-72) | 3421<sub>(+49) |  |
| 2.3.0 | 2026-11-12 | 3063<sub>(-38) | 3332<sub>(-21) | 3372<sub>(-4) |  |
| 2.2.0 | 2026-10-30 | 3101 | 3353 | 3376 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.2.0 | 2026-10-30 | 3101 | 3353 | 3376 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Endspiel+<version>&body=###%20Engine%20name%0AEndspiel%0A%0A###%20Version%0A2.4.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-03 05:38:48

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2.0", "2.3.0", "2.4.0"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [3024, 2994, 3021]
  line "E1: LTC (60.0+0.60s)" [3335, 3349, 3343]
  line "E1: VLTC (2m24s+1.12s)" [3402, 3379, 3403]
  line "P1: STC (8.0+0.08s)" [3101, 3063, 3060]
  line "P1: LTC (60.0+0.60s)" [3353, 3332, 3260]
  line "P1: VLTC (2m24s+1.12s)" [3376, 3372, 3421]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3421 | 48 | 108 | 49% | 3429 | 70% |
|  |  | E1 | 3403 | 29 | 294 | 49% | 3413 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3260 | 48 | 108 | 50% | 3256 | 73% |
|  |  | E1 | 3343 | 31 | 268 | 49% | 3351 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3060 | 47 | 120 | 50% | 3060 | 60% |
|  |  | E1 | 3021 | 35 | 224 | 52% | 3009 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3372 | 46 | 136 | 58% | 3186 | 61% |
|  |  | E1 | 3379 | 37 | 200 | 54% | 3305 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3349 | 34 | 225 | 55% | 3287 | 66% |
|  |  | P1 | 3332 | 49 | 116 | 56% | 3181 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2994 | 36 | 240 | 50% | 2994 | 46% |
|  |  | P1 | 3063 | 39 | 206 | 57% | 2989 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3376 | 116 | 16 | 50% | 3374 | 88% |
|  |  | E1 | 3402 | 41 | 148 | 50% | 3401 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3353 | 75 | 44 | 52% | 3339 | 68% |
|  |  | E1 | 3335 | 34 | 224 | 52% | 3320 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3101 | 49 | 108 | 50% | 3097 | 61% |
|  |  | E1 | 3024 | 36 | 208 | 48% | 3038 | 54% |