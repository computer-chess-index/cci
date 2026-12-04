# Engine: Endspiel

Author: Thilo Horstmann

Home: https://github.com/thilo11/endspiel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3017<sub>(+23) | 3344<sub>(-12) | 3403<sub>(+24) |  |
| 2.3.0 | 2026-11-12 | 2994<sub>(-30) | 3356<sub>(+21) | 3379<sub>(-23) |  |
| 2.2.0 | 2026-10-30 | 3024 | 3335 | 3402 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3062<sub>(-3) | 3260<sub>(-66) | 3418<sub>(+46) |  |
| 2.3.0 | 2026-11-12 | 3065<sub>(-36) | 3326<sub>(-27) | 3372<sub>(-4) |  |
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

Generated: 2026-12-04 05:38:24

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2.0", "2.3.0", "2.4.0"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [3024, 2994, 3017]
  line "E1: LTC (60.0+0.60s)" [3335, 3356, 3344]
  line "E1: VLTC (2m24s+1.12s)" [3402, 3379, 3403]
  line "P1: STC (8.0+0.08s)" [3101, 3065, 3062]
  line "P1: LTC (60.0+0.60s)" [3353, 3326, 3260]
  line "P1: VLTC (2m24s+1.12s)" [3376, 3372, 3418]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3418 | 46 | 116 | 49% | 3429 | 72% |
|  |  | E1 | 3403 | 28 | 304 | 49% | 3411 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3260 | 48 | 108 | 50% | 3256 | 73% |
|  |  | E1 | 3344 | 31 | 272 | 49% | 3349 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3062 | 46 | 124 | 50% | 3059 | 60% |
|  |  | E1 | 3017 | 34 | 240 | 51% | 3011 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3372 | 46 | 136 | 58% | 3186 | 61% |
|  |  | E1 | 3379 | 37 | 200 | 54% | 3305 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3326 | 48 | 120 | 55% | 3186 | 61% |
|  |  | E1 | 3356 | 33 | 245 | 56% | 3293 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2994 | 35 | 248 | 50% | 2994 | 46% |
|  |  | P1 | 3065 | 38 | 210 | 56% | 2992 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3376 | 116 | 16 | 50% | 3374 | 88% |
|  |  | E1 | 3402 | 41 | 148 | 50% | 3401 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3353 | 75 | 44 | 52% | 3339 | 68% |
|  |  | E1 | 3335 | 34 | 224 | 52% | 3321 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3101 | 49 | 108 | 50% | 3098 | 61% |
|  |  | E1 | 3024 | 36 | 208 | 48% | 3038 | 54% |