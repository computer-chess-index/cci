# Engine: Ravager

Author: Abhinav Tiwari

Home: https://github.com/erensh27/Ravager

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3355<sub>(+413) | 3598<sub>(+293) | 3638<sub>(+205) |  |
| 3.3.0 | 2026-10-09 | 2942<sub>(+409) | 3305<sub>(+327) | 3433<sub>(+320) |  |
| 2.0 | 2026-08-23 | 2533 | 2978 | 3113 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3384<sub>(+360) | 3586<sub>(+268) | 3599<sub>(+192) |  |
| 3.3.0 | 2026-10-09 | 3024<sub>(+362) | 3318<sub>(+256) | 3407<sub>(+199) |  |
| 2.0 | 2026-08-23 | 2662 | 3062 | 3208 |  |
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

Generated: 2026-12-02 05:42:29

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0", "3.3.0", "3"]
  y-axis "Elo Rating" 2500 --> 3700
  line "E1: STC (8.0+0.08s)" [2533, 2942, 3355]
  line "E1: LTC (60.0+0.60s)" [2978, 3305, 3598]
  line "E1: VLTC (2m24s+1.12s)" [3113, 3433, 3638]
  line "P1: STC (8.0+0.08s)" [2662, 3024, 3384]
  line "P1: LTC (60.0+0.60s)" [3062, 3318, 3586]
  line "P1: VLTC (2m24s+1.12s)" [3208, 3407, 3599]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3599 | 38 | 164 | 55% | 3565 | 82% |
|  |  | E1 | 3638 | 28 | 298 | 48% | 3650 | 86% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3586 | 34 | 200 | 47% | 3606 | 82% |
|  |  | E1 | 3598 | 31 | 250 | 53% | 3573 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3384 | 37 | 184 | 53% | 3360 | 71% |
|  |  | E1 | 3355 | 24 | 464 | 54% | 3325 | 63% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3407 | 40 | 154 | 53% | 3389 | 71% |
|  |  | E1 | 3433 | 31 | 260 | 50% | 3432 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3318 | 27 | 354 | 56% | 3272 | 68% |
|  |  | E1 | 3305 | 27 | 360 | 54% | 3268 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3024 | 33 | 260 | 49% | 3009 | 53% |
|  |  | E1 | 2942 | 31 | 310 | 52% | 2925 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3220 | 31 | 274 | 50% | 3218 | 64% |
|  |  | P1 | 3208 | 37 | 204 | 49% | 3218 | 54% |
|  |  | E1 | 3113 | 30 | 302 | 44% | 3163 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3109 | 30 | 302 | 50% | 3109 | 57% |
|  |  | P1 | 3062 | 39 | 184 | 48% | 3075 | 52% |
|  |  | E1 | 2978 | 30 | 322 | 42% | 3042 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2757 | 35 | 256 | 49% | 2761 | 38% |
|  |  | P1 | 2662 | 37 | 216 | 48% | 2673 | 43% |
|  |  | E1 | 2533 | 35 | 298 | 39% | 2651 | 26% |