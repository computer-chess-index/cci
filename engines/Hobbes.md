# Engine: Hobbes

Author: Dan Kelsey

Home: https://github.com/kelseyde/hobbes-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0 | 2026-11-13 | 3436<sub>(+11) | 3656<sub>(+24) | 3679<sub>(+2) |  |
| 3.0 | 2026-07-22 | 3425<sub>(+36) | 3632<sub>(+86) | 3677<sub>(-27) |  |
| 2.1 | 2026-05-26 | 3389 | 3546 | 3704 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0 | 2026-11-13 | 3440<sub>(+22) | 3588<sub>(-4) | 3603<sub>(+3) |  |
| 3.0 | 2026-07-22 | 3418<sub>(+90) | 3592<sub>(+194) | 3600<sub>(+148) |  |
| 2.1 | 2026-05-26 | 3328 | 3398 | 3452 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0 | 2026-07-22 | 3426<sub>(+13) | 3563<sub>(+19) | 3587<sub>(+32) |  |
| 2.1 | 2026-05-26 | 3413<sub>(+30) | 3544<sub>(+27) | 3555<sub>(+25) |  |
| 1.0 | 2026-03-05 | 3383 | 3517 | 3530 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Hobbes+<version>&body=###%20Engine%20name%0AHobbes%0A%0A###%20Version%0A3.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:39:11

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.1", "3.0", "4.0"]
  y-axis "Elo Rating" 3300 --> 3800
  line "E1: STC (8.0+0.08s)" [3389, 3425, 3436]
  line "E1: LTC (60.0+0.60s)" [3546, 3632, 3656]
  line "E1: VLTC (2m24s+1.12s)" [3704, 3677, 3679]
  line "P1: STC (8.0+0.08s)" [3328, 3418, 3440]
  line "P1: LTC (60.0+0.60s)" [3398, 3592, 3588]
  line "P1: VLTC (2m24s+1.12s)" [3452, 3600, 3603]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "2.1", "3.0"]
  y-axis "Elo Rating" 3300 --> 3600
  line "T1: STC (8.0+0.08s)" [3383, 3413, 3426]
  line "T1: LTC (60.0+0.60s)" [3517, 3544, 3563]
  line "T1: VLTC (2m24s+1.12s)" [3530, 3555, 3587]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3603 | 83 | 30 | 50% | 3603 | 100% |
|  |  | E1 | 3679 | 28 | 296 | 48% | 3691 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3588 | 54 | 76 | 51% | 3583 | 88% |
|  |  | E1 | 3656 | 38 | 156 | 50% | 3654 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3440 | 42 | 136 | 52% | 3424 | 78% |
|  |  | E1 | 3436 | 31 | 248 | 48% | 3447 | 75% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3587 | 29 | 278 | 51% | 3576 | 88% |
|  |  | P1 | 3600 | 41 | 132 | 49% | 3607 | 96% |
|  |  | E1 | 3677 | 27 | 298 | 50% | 3675 | 96% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3563 | 25 | 350 | 51% | 3557 | 90% |
|  |  | P1 | 3592 | 39 | 142 | 51% | 3586 | 96% |
|  |  | E1 | 3632 | 31 | 234 | 50% | 3632 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3426 | 26 | 350 | 49% | 3432 | 76% |
|  |  | P1 | 3418 | 35 | 196 | 50% | 3417 | 83% |
|  |  | E1 | 3425 | 27 | 322 | 48% | 3436 | 77% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3452 | 147 | 28 | 88% | 2727 | 25% |
|  |  | E1 | 3704 | 169 | 32 | 92% | 2705 | 9% |
|  |  | T1 | 3555 | 31 | 232 | 51% | 3549 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3546 | 120 | 32 | 80% | 2936 | 34% |
|  |  | T1 | 3544 | 30 | 260 | 52% | 3530 | 88% |
|  |  | P1 | 3398 | 307 | 20 | 100% | 2469 | 0% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3389 | 96 | 36 | 63% | 3108 | 47% |
|  |  | T1 | 3413 | 28 | 296 | 52% | 3401 | 80% |
|  |  | P1 | 3328 | 330 | 10 | 100% | 2596 | 0% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3530 | 25 | 378 | 51% | 3521 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3517 | 26 | 350 | 51% | 3506 | 87% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3383 | 23 | 484 | 53% | 3353 | 73% |