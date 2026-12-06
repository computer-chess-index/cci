# Engine: Ravager

Author: Abhinav Tiwari

Home: https://github.com/erensh27/Ravager

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3305<sub>(+411) | 3544<sub>(+289) | 3586<sub>(+204) |  |
| 3.3.0 | 2026-10-09 | 2894<sub>(+410) | 3255<sub>(+327) | 3382<sub>(+320) |  |
| 2.0 | 2026-08-23 | 2484 | 2928 | 3062 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3382<sub>(+358) | 3586<sub>(+268) | 3598<sub>(+193) |  |
| 3.3.0 | 2026-10-09 | 3024<sub>(+360) | 3318<sub>(+256) | 3405<sub>(+199) |  |
| 2.0 | 2026-08-23 | 2664 | 3062 | 3206 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-08-23 | 2757 | 3109 | 3220 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Ravager+<version>&body=###%20Engine%20name%0ARavager%0A%0A###%20Version%0A2.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:44:52

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0", "3.3.0", "3"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2484, 2894, 3305]
  line "E1: LTC (60.0+0.60s)" [2928, 3255, 3544]
  line "E1: VLTC (2m24s+1.12s)" [3062, 3382, 3586]
  line "P1: STC (8.0+0.08s)" [2664, 3024, 3382]
  line "P1: LTC (60.0+0.60s)" [3062, 3318, 3586]
  line "P1: VLTC (2m24s+1.12s)" [3206, 3405, 3598]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3598 | 38 | 164 | 55% | 3565 | 82% |
|  |  | E1 | 3586 | 27 | 306 | 48% | 3598 | 87% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3586 | 34 | 204 | 47% | 3606 | 82% |
|  |  | E1 | 3544 | 30 | 258 | 53% | 3522 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3382 | 37 | 188 | 53% | 3359 | 71% |
|  |  | E1 | 3305 | 24 | 476 | 54% | 3274 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3405 | 40 | 154 | 53% | 3387 | 71% |
|  |  | E1 | 3382 | 31 | 260 | 50% | 3380 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3318 | 26 | 374 | 56% | 3274 | 68% |
|  |  | E1 | 3255 | 26 | 384 | 54% | 3218 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2894 | 30 | 322 | 52% | 2877 | 47% |
|  |  | P1 | 3024 | 33 | 264 | 49% | 3011 | 54% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3220 | 31 | 274 | 50% | 3218 | 64% |
|  |  | P1 | 3206 | 37 | 204 | 49% | 3217 | 54% |
|  |  | E1 | 3062 | 30 | 302 | 44% | 3112 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3109 | 30 | 302 | 50% | 3109 | 57% |
|  |  | P1 | 3062 | 39 | 184 | 48% | 3075 | 52% |
|  |  | E1 | 2928 | 30 | 322 | 42% | 2992 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2757 | 35 | 256 | 49% | 2761 | 38% |
|  |  | P1 | 2664 | 37 | 216 | 48% | 2674 | 43% |
|  |  | E1 | 2484 | 35 | 298 | 39% | 2603 | 26% |