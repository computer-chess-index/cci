# Engine: Incipit

Author: Adam Twiss

Home: https://github.com/adamtwiss/incipit

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-06 | 3405<sub>(+77) | 3560<sub>(+27) | 3606<sub>(+50) |  |
| 0.5.0 | 2026-10-17 | 3328 | 3533 | 3556 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-06 | 3472<sub>(+59) | 3568<sub>(+40) | 3600<sub>(+43) |  |
| 0.5.0 | 2026-10-17 | 3413 | 3528 | 3557 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-10-17 | 3413 | 3528 | 3557 |  |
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

Generated: 2026-12-06 09:04:53

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.5.0", "0.6.0"]
  y-axis "Elo Rating" 3300 --> 3700
  line "E1: STC (8.0+0.08s)" [3328, 3405]
  line "E1: LTC (60.0+0.60s)" [3533, 3560]
  line "E1: VLTC (2m24s+1.12s)" [3556, 3606]
  line "P1: STC (8.0+0.08s)" [3413, 3472]
  line "P1: LTC (60.0+0.60s)" [3528, 3568]
  line "P1: VLTC (2m24s+1.12s)" [3557, 3600]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3600 | 46 | 108 | 50% | 3602 | 85% |
|  |  | E1 | 3606 | 31 | 234 | 51% | 3599 | 90% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3560 | 32 | 238 | 51% | 3553 | 80% |
|  |  | P1 | 3568 | 43 | 124 | 52% | 3557 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3405 | 27 | 338 | 50% | 3405 | 72% |
|  |  | P1 | 3472 | 41 | 148 | 52% | 3452 | 78% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3557 | 36 | 212 | 62% | 3398 | 69% |
|  |  | E1 | 3556 | 32 | 250 | 58% | 3420 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3528 | 41 | 168 | 63% | 3275 | 70% |
|  |  | E1 | 3533 | 32 | 272 | 56% | 3372 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3413 | 36 | 216 | 59% | 3206 | 65% |
|  |  | E1 | 3328 | 27 | 380 | 56% | 3204 | 61% |