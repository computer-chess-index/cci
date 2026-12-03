# Engine: Incipit

Author: Adam Twiss

Home: https://github.com/adamtwiss/incipit

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-06 | 3453<sub>(+75) | 3607<sub>(+24) | 3654<sub>(+49) |  |
| 0.5.0 | 2026-10-17 | 3378 | 3583 | 3605 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-06 | 3472<sub>(+54) | 3571<sub>(+41) | 3602<sub>(+43) |  |
| 0.5.0 | 2026-10-17 | 3418 | 3530 | 3559 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-10-17 | 3418 | 3530 | 3559 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Incipit+<version>&body=###%20Engine%20name%0AIncipit%0A%0A###%20Version%0A0.6.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-03 05:39:54

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.5.0", "0.6.0"]
  y-axis "Elo Rating" 3300 --> 3700
  line "E1: STC (8.0+0.08s)" [3378, 3453]
  line "E1: LTC (60.0+0.60s)" [3583, 3607]
  line "E1: VLTC (2m24s+1.12s)" [3605, 3654]
  line "P1: STC (8.0+0.08s)" [3418, 3472]
  line "P1: LTC (60.0+0.60s)" [3530, 3571]
  line "P1: VLTC (2m24s+1.12s)" [3559, 3602]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3602 | 46 | 108 | 50% | 3603 | 85% |
|  |  | E1 | 3654 | 31 | 230 | 51% | 3648 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3571 | 43 | 124 | 52% | 3560 | 82% |
|  |  | E1 | 3607 | 33 | 218 | 51% | 3600 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3453 | 27 | 334 | 50% | 3452 | 72% |
|  |  | P1 | 3472 | 42 | 140 | 51% | 3453 | 77% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3559 | 36 | 212 | 62% | 3399 | 69% |
|  |  | E1 | 3605 | 32 | 250 | 58% | 3468 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3530 | 41 | 168 | 63% | 3276 | 70% |
|  |  | E1 | 3583 | 32 | 268 | 56% | 3418 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3418 | 37 | 212 | 60% | 3206 | 65% |
|  |  | E1 | 3378 | 28 | 368 | 56% | 3247 | 61% |