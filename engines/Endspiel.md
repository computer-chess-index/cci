# Engine: Endspiel

Author: Thilo Horstmann

Home: https://github.com/thilo11/endspiel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 2967<sub>(+19) | 3297<sub>(-13) | 3356<sub>(+24) |  |
| 2.3.0 | 2026-11-12 | 2948<sub>(-31) | 3310<sub>(+21) | 3332<sub>(-24) |  |
| 2.2.0 | 2026-10-30 | 2979 | 3289 | 3356 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3062<sub>(-5) | 3263<sub>(-57) | 3426<sub>(+48) |  |
| 2.3.0 | 2026-11-12 | 3067<sub>(-37) | 3320<sub>(-35) | 3378<sub>(-1) |  |
| 2.2.0 | 2026-10-30 | 3104 | 3355 | 3379 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.2.0 | 2026-10-30 | 3104 | 3355 | 3379 |  |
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

Generated: 2026-12-05 05:38:23

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2.0", "2.3.0", "2.4.0"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [2979, 2948, 2967]
  line "E1: LTC (60.0+0.60s)" [3289, 3310, 3297]
  line "E1: VLTC (2m24s+1.12s)" [3356, 3332, 3356]
  line "P1: STC (8.0+0.08s)" [3104, 3067, 3062]
  line "P1: LTC (60.0+0.60s)" [3355, 3320, 3263]
  line "P1: VLTC (2m24s+1.12s)" [3379, 3378, 3426]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3426 | 45 | 124 | 50% | 3432 | 72% |
|  |  | E1 | 3356 | 28 | 306 | 49% | 3366 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3263 | 48 | 108 | 50% | 3259 | 73% |
|  |  | E1 | 3297 | 31 | 272 | 49% | 3303 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2967 | 34 | 244 | 50% | 2966 | 52% |
|  |  | P1 | 3062 | 45 | 132 | 50% | 3060 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3378 | 45 | 140 | 59% | 3194 | 61% |
|  |  | E1 | 3332 | 37 | 200 | 54% | 3259 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3320 | 47 | 128 | 54% | 3198 | 61% |
|  |  | E1 | 3310 | 33 | 245 | 56% | 3247 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3067 | 38 | 210 | 56% | 2994 | 46% |
|  |  | E1 | 2948 | 35 | 248 | 50% | 2950 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3356 | 41 | 148 | 50% | 3355 | 70% |
|  |  | P1 | 3379 | 116 | 16 | 50% | 3376 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3289 | 34 | 224 | 52% | 3274 | 64% |
|  |  | P1 | 3355 | 75 | 44 | 52% | 3340 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2979 | 36 | 208 | 48% | 2993 | 54% |
|  |  | P1 | 3104 | 49 | 108 | 50% | 3100 | 61% |