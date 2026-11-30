# Engine: Incipit

Author: Adam Twiss

Home: https://github.com/adamtwiss/incipit

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-06 | 3456<sub>(+74) | 3611<sub>(+21) | 3657<sub>(+48) |  |
| 0.5.0 | 2026-10-17 | 3382 | 3590 | 3609 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-06 | 3476<sub>(+58) | 3575<sub>(+41) | 3607<sub>(+43) |  |
| 0.5.0 | 2026-10-17 | 3418 | 3534 | 3564 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-10-17 | 3418 | 3534 | 3564 |  |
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

Generated: 2026-11-30 05:39:17

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.5.0", "0.6.0"]
  y-axis "Elo Rating" 3300 --> 3700
  line "E1: STC (8.0+0.08s)" [3382, 3456]
  line "E1: LTC (60.0+0.60s)" [3590, 3611]
  line "E1: VLTC (2m24s+1.12s)" [3609, 3657]
  line "P1: STC (8.0+0.08s)" [3418, 3476]
  line "P1: LTC (60.0+0.60s)" [3534, 3575]
  line "P1: VLTC (2m24s+1.12s)" [3564, 3607]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3607 | 46 | 108 | 50% | 3607 | 85% |
|  |  | E1 | 3657 | 32 | 222 | 51% | 3652 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3575 | 43 | 124 | 52% | 3564 | 82% |
|  |  | E1 | 3611 | 33 | 218 | 51% | 3605 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3456 | 28 | 318 | 50% | 3455 | 73% |
|  |  | P1 | 3476 | 42 | 140 | 51% | 3457 | 77% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3564 | 36 | 212 | 62% | 3405 | 69% |
|  |  | E1 | 3609 | 32 | 250 | 58% | 3472 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3534 | 42 | 164 | 64% | 3275 | 69% |
|  |  | E1 | 3590 | 32 | 264 | 56% | 3420 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3418 | 37 | 208 | 60% | 3205 | 64% |
|  |  | E1 | 3382 | 28 | 360 | 56% | 3247 | 61% |