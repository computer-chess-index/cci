# Engine: Hobbes

Author: Dan Kelsey

Home: https://github.com/kelseyde/hobbes-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0 | 2026-11-13 | 3384<sub>(+6) | 3605<sub>(+23) | 3630<sub>(+4) |  |
| 3.0 | 2026-07-22 | 3378<sub>(+38) | 3582<sub>(+84) | 3626<sub>(-34) |  |
| 2.1 | 2026-05-26 | 3340 | 3498 | 3660 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0 | 2026-11-13 | 3449<sub>(+24) | 3596<sub>(-4) | 3611<sub>(+2) |  |
| 3.0 | 2026-07-22 | 3425<sub>(+90) | 3600<sub>(+190) | 3609<sub>(+154) |  |
| 2.1 | 2026-05-26 | 3335 | 3410 | 3455 |  |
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

Generated: 2026-12-07 06:28:43

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.1", "3.0", "4.0"]
  y-axis "Elo Rating" 3300 --> 3700
  line "E1: STC (8.0+0.08s)" [3340, 3378, 3384]
  line "E1: LTC (60.0+0.60s)" [3498, 3582, 3605]
  line "E1: VLTC (2m24s+1.12s)" [3660, 3626, 3630]
  line "P1: STC (8.0+0.08s)" [3335, 3425, 3449]
  line "P1: LTC (60.0+0.60s)" [3410, 3600, 3596]
  line "P1: VLTC (2m24s+1.12s)" [3455, 3609, 3611]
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
| 4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3611 | 83 | 30 | 50% | 3611 | 100% |
|  |  | E1 | 3630 | 24 | 390 | 48% | 3641 | 89% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3596 | 54 | 76 | 51% | 3592 | 88% |
|  |  | E1 | 3605 | 36 | 180 | 50% | 3602 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3449 | 41 | 140 | 53% | 3430 | 78% |
|  |  | E1 | 3384 | 30 | 276 | 48% | 3395 | 75% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3587 | 29 | 278 | 51% | 3576 | 88% |
|  |  | P1 | 3609 | 40 | 136 | 49% | 3617 | 96% |
|  |  | E1 | 3626 | 27 | 298 | 50% | 3625 | 96% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3563 | 25 | 350 | 51% | 3557 | 90% |
|  |  | P1 | 3600 | 39 | 146 | 51% | 3594 | 97% |
|  |  | E1 | 3582 | 31 | 238 | 50% | 3582 | 87% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3426 | 26 | 350 | 49% | 3432 | 76% |
|  |  | P1 | 3425 | 34 | 202 | 50% | 3424 | 82% |
|  |  | E1 | 3378 | 27 | 330 | 49% | 3386 | 77% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3455 | 147 | 28 | 88% | 2731 | 25% |
|  |  | E1 | 3660 | 169 | 32 | 92% | 2660 | 9% |
|  |  | T1 | 3555 | 31 | 232 | 51% | 3549 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3498 | 120 | 32 | 80% | 2888 | 34% |
|  |  | T1 | 3544 | 30 | 260 | 52% | 3530 | 88% |
|  |  | P1 | 3410 | 309 | 20 | 100% | 2476 | 0% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3340 | 96 | 36 | 63% | 3060 | 47% |
|  |  | T1 | 3413 | 28 | 296 | 52% | 3401 | 80% |
|  |  | P1 | 3335 | 332 | 10 | 100% | 2599 | 0% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3530 | 25 | 378 | 51% | 3521 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3517 | 26 | 350 | 51% | 3506 | 87% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3383 | 23 | 484 | 53% | 3353 | 73% |