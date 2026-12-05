# Engine: Incipit

Author: Adam Twiss

Home: https://github.com/adamtwiss/incipit

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-06 | 3405<sub>(+76) | 3561<sub>(+27) | 3606<sub>(+49) |  |
| 0.5.0 | 2026-10-17 | 3329 | 3534 | 3557 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-06 | 3476<sub>(+56) | 3575<sub>(+41) | 3606<sub>(+43) |  |
| 0.5.0 | 2026-10-17 | 3420 | 3534 | 3563 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-10-17 | 3420 | 3534 | 3563 |  |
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

Generated: 2026-12-05 08:17:12

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.5.0", "0.6.0"]
  y-axis "Elo Rating" 3300 --> 3700
  line "E1: STC (8.0+0.08s)" [3329, 3405]
  line "E1: LTC (60.0+0.60s)" [3534, 3561]
  line "E1: VLTC (2m24s+1.12s)" [3557, 3606]
  line "P1: STC (8.0+0.08s)" [3420, 3476]
  line "P1: LTC (60.0+0.60s)" [3534, 3575]
  line "P1: VLTC (2m24s+1.12s)" [3563, 3606]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3606 | 46 | 108 | 50% | 3607 | 85% |
|  |  | E1 | 3606 | 31 | 230 | 51% | 3600 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3575 | 43 | 124 | 52% | 3563 | 82% |
|  |  | E1 | 3561 | 32 | 234 | 51% | 3553 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3476 | 41 | 144 | 51% | 3457 | 78% |
|  |  | E1 | 3405 | 27 | 338 | 50% | 3405 | 72% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3563 | 36 | 212 | 62% | 3403 | 69% |
|  |  | E1 | 3557 | 32 | 250 | 58% | 3420 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3534 | 41 | 168 | 63% | 3281 | 70% |
|  |  | E1 | 3534 | 32 | 272 | 56% | 3374 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3420 | 36 | 216 | 59% | 3213 | 65% |
|  |  | E1 | 3329 | 27 | 380 | 56% | 3204 | 61% |