# Engine: Hobbes

Author: Dan Kelsey

Home: https://github.com/kelseyde/hobbes-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0 | 2026-11-13 | 3432<sub>(+8) | 3650<sub>(+23) | 3677<sub>(+4) |  |
| 3.0 | 2026-07-22 | 3424<sub>(+38) | 3627<sub>(+83) | 3673<sub>(-31) |  |
| 2.1 | 2026-05-26 | 3386 | 3544 | 3704 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0 | 2026-11-13 | 3444<sub>(+24) | 3591<sub>(-3) | 3605<sub>(+3) |  |
| 3.0 | 2026-07-22 | 3420<sub>(+94) | 3594<sub>(+192) | 3602<sub>(+150) |  |
| 2.1 | 2026-05-26 | 3326 | 3402 | 3452 |  |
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

Generated: 2026-12-04 05:39:13

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.1", "3.0", "4.0"]
  y-axis "Elo Rating" 3300 --> 3800
  line "E1: STC (8.0+0.08s)" [3386, 3424, 3432]
  line "E1: LTC (60.0+0.60s)" [3544, 3627, 3650]
  line "E1: VLTC (2m24s+1.12s)" [3704, 3673, 3677]
  line "P1: STC (8.0+0.08s)" [3326, 3420, 3444]
  line "P1: LTC (60.0+0.60s)" [3402, 3594, 3591]
  line "P1: VLTC (2m24s+1.12s)" [3452, 3602, 3605]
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
| 4.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3677 | 25 | 356 | 48% | 3688 | 89% |
|  |  | P1 | 3605 | 83 | 30 | 50% | 3605 | 100% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3650 | 37 | 164 | 50% | 3650 | 87% |
|  |  | P1 | 3591 | 54 | 76 | 51% | 3586 | 88% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3432 | 30 | 264 | 48% | 3443 | 75% |
|  |  | P1 | 3444 | 41 | 140 | 53% | 3425 | 78% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3587 | 29 | 278 | 51% | 3576 | 88% |
|  |  | P1 | 3602 | 41 | 132 | 49% | 3610 | 96% |
|  |  | E1 | 3673 | 27 | 298 | 50% | 3671 | 96% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3563 | 25 | 350 | 51% | 3557 | 90% |
|  |  | P1 | 3594 | 39 | 142 | 51% | 3587 | 96% |
|  |  | E1 | 3627 | 31 | 234 | 50% | 3629 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3426 | 26 | 350 | 49% | 3432 | 76% |
|  |  | P1 | 3420 | 35 | 196 | 50% | 3418 | 83% |
|  |  | E1 | 3424 | 27 | 326 | 49% | 3432 | 77% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3555 | 31 | 232 | 51% | 3549 | 90% |
|  |  | P1 | 3452 | 147 | 28 | 88% | 2726 | 25% |
|  |  | E1 | 3704 | 169 | 32 | 92% | 2705 | 9% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3402 | 308 | 20 | 100% | 2471 | 0% |
|  |  | E1 | 3544 | 120 | 32 | 80% | 2934 | 34% |
|  |  | T1 | 3544 | 30 | 260 | 52% | 3530 | 88% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3326 | 332 | 10 | 100% | 2589 | 0% |
|  |  | E1 | 3386 | 96 | 36 | 63% | 3106 | 47% |
|  |  | T1 | 3413 | 28 | 296 | 52% | 3401 | 80% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3530 | 25 | 378 | 51% | 3521 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3517 | 26 | 350 | 51% | 3506 | 87% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3383 | 23 | 484 | 53% | 3353 | 73% |