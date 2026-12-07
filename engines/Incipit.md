# Engine: Incipit

Author: Adam Twiss

Home: https://github.com/adamtwiss/incipit

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-06 | 3406<sub>(+74) | 3561<sub>(+25) | 3607<sub>(+50) |  |
| 0.5.0 | 2026-10-17 | 3332 | 3536 | 3557 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-06 | 3476<sub>(+55) | 3578<sub>(+41) | 3610<sub>(+45) |  |
| 0.5.0 | 2026-10-17 | 3421 | 3537 | 3565 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-10-17 | 3421 | 3537 | 3565 |  |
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

Generated: 2026-12-07 06:31:27

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.5.0", "0.6.0"]
  y-axis "Elo Rating" 3300 --> 3700
  line "E1: STC (8.0+0.08s)" [3332, 3406]
  line "E1: LTC (60.0+0.60s)" [3536, 3561]
  line "E1: VLTC (2m24s+1.12s)" [3557, 3607]
  line "P1: STC (8.0+0.08s)" [3421, 3476]
  line "P1: LTC (60.0+0.60s)" [3537, 3578]
  line "P1: VLTC (2m24s+1.12s)" [3565, 3610]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3607 | 31 | 238 | 51% | 3602 | 90% |
|  |  | P1 | 3610 | 46 | 108 | 50% | 3610 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3561 | 31 | 242 | 51% | 3555 | 80% |
|  |  | P1 | 3578 | 43 | 124 | 52% | 3567 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3406 | 27 | 338 | 50% | 3406 | 72% |
|  |  | P1 | 3476 | 39 | 160 | 51% | 3463 | 78% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3565 | 36 | 212 | 62% | 3406 | 69% |
|  |  | E1 | 3557 | 32 | 250 | 58% | 3421 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3537 | 41 | 168 | 63% | 3283 | 70% |
|  |  | E1 | 3536 | 32 | 272 | 56% | 3375 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3421 | 36 | 216 | 59% | 3214 | 65% |
|  |  | E1 | 3332 | 27 | 388 | 56% | 3208 | 62% |