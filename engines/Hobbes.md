# Engine: Hobbes

Author: Dan Kelsey

Home: https://github.com/kelseyde/hobbes-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0 | 2026-11-13 | 3436<sub>(+10) | 3659<sub>(+26) | 3679<sub>(0) |  |
| 3.0 | 2026-07-22 | 3426<sub>(+36) | 3633<sub>(+85) | 3679<sub>(-25) |  |
| 2.1 | 2026-05-26 | 3390 | 3548 | 3704 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0 | 2026-11-13 | 3443<sub>(+22) | 3592<sub>(-4) | 3606<sub>(+1) |  |
| 3.0 | 2026-07-22 | 3421<sub>(+91) | 3596<sub>(+198) | 3605<sub>(+153) |  |
| 2.1 | 2026-05-26 | 3330 | 3398 | 3452 |  |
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

Generated: 2026-12-01 05:39:09

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.1", "3.0", "4.0"]
  y-axis "Elo Rating" 3300 --> 3800
  line "E1: STC (8.0+0.08s)" [3390, 3426, 3436]
  line "E1: LTC (60.0+0.60s)" [3548, 3633, 3659]
  line "E1: VLTC (2m24s+1.12s)" [3704, 3679, 3679]
  line "P1: STC (8.0+0.08s)" [3330, 3421, 3443]
  line "P1: LTC (60.0+0.60s)" [3398, 3596, 3592]
  line "P1: VLTC (2m24s+1.12s)" [3452, 3605, 3606]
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
| 4.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3679 | 28 | 288 | 48% | 3692 | 88% |
|  |  | P1 | 3606 | 83 | 30 | 50% | 3606 | 100% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3592 | 54 | 76 | 51% | 3587 | 88% |
|  |  | E1 | 3659 | 39 | 152 | 50% | 3656 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3443 | 42 | 136 | 52% | 3426 | 78% |
|  |  | E1 | 3436 | 31 | 248 | 48% | 3448 | 75% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3587 | 29 | 278 | 51% | 3576 | 88% |
|  |  | P1 | 3605 | 41 | 132 | 49% | 3611 | 96% |
|  |  | E1 | 3679 | 27 | 298 | 50% | 3676 | 96% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3563 | 25 | 350 | 51% | 3557 | 90% |
|  |  | P1 | 3596 | 39 | 142 | 51% | 3590 | 96% |
|  |  | E1 | 3633 | 31 | 234 | 50% | 3633 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3426 | 26 | 350 | 49% | 3432 | 76% |
|  |  | P1 | 3421 | 35 | 196 | 50% | 3420 | 83% |
|  |  | E1 | 3426 | 27 | 322 | 48% | 3437 | 77% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3452 | 147 | 28 | 88% | 2731 | 25% |
|  |  | E1 | 3704 | 169 | 32 | 92% | 2705 | 9% |
|  |  | T1 | 3555 | 31 | 232 | 51% | 3549 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3398 | 306 | 20 | 100% | 2473 | 0% |
|  |  | E1 | 3548 | 120 | 32 | 80% | 2938 | 34% |
|  |  | T1 | 3544 | 30 | 260 | 52% | 3530 | 88% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3390 | 96 | 36 | 63% | 3110 | 47% |
|  |  | T1 | 3413 | 28 | 296 | 52% | 3401 | 80% |
|  |  | P1 | 3330 | 330 | 10 | 100% | 2599 | 0% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3530 | 25 | 378 | 51% | 3521 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3517 | 26 | 350 | 51% | 3506 | 87% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3383 | 23 | 484 | 53% | 3353 | 73% |