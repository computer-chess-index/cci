# Engine: Ravager

Author: Abhinav Tiwari

Home: https://github.com/erensh27/Ravager

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3306<sub>(+412) | 3546<sub>(+291) | 3588<sub>(+205) |  |
| 3.3.0 | 2026-10-09 | 2894<sub>(+409) | 3255<sub>(+325) | 3383<sub>(+320) |  |
| 2.0 | 2026-08-23 | 2485 | 2930 | 3063 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3386<sub>(+358) | 3591<sub>(+267) | 3605<sub>(+194) |  |
| 3.3.0 | 2026-10-09 | 3028<sub>(+359) | 3324<sub>(+257) | 3411<sub>(+199) |  |
| 2.0 | 2026-08-23 | 2669 | 3067 | 3212 |  |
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

Generated: 2026-12-05 05:42:28

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0", "3.3.0", "3"]
  y-axis "Elo Rating" 2400 --> 3700
  line "E1: STC (8.0+0.08s)" [2485, 2894, 3306]
  line "E1: LTC (60.0+0.60s)" [2930, 3255, 3546]
  line "E1: VLTC (2m24s+1.12s)" [3063, 3383, 3588]
  line "P1: STC (8.0+0.08s)" [2669, 3028, 3386]
  line "P1: LTC (60.0+0.60s)" [3067, 3324, 3591]
  line "P1: VLTC (2m24s+1.12s)" [3212, 3411, 3605]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3588 | 28 | 298 | 48% | 3600 | 86% |
|  |  | P1 | 3605 | 38 | 164 | 55% | 3571 | 82% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3546 | 31 | 254 | 53% | 3522 | 80% |
|  |  | P1 | 3591 | 34 | 204 | 47% | 3611 | 82% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3306 | 24 | 476 | 54% | 3275 | 62% |
|  |  | P1 | 3386 | 37 | 188 | 53% | 3364 | 71% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3411 | 40 | 154 | 53% | 3394 | 71% |
|  |  | E1 | 3383 | 31 | 260 | 50% | 3382 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3324 | 26 | 370 | 56% | 3279 | 68% |
|  |  | E1 | 3255 | 26 | 380 | 54% | 3220 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3028 | 33 | 264 | 49% | 3016 | 54% |
|  |  | E1 | 2894 | 31 | 310 | 52% | 2878 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3063 | 30 | 302 | 44% | 3113 | 56% |
|  |  | T1 | 3220 | 31 | 274 | 50% | 3218 | 64% |
|  |  | P1 | 3212 | 37 | 204 | 49% | 3222 | 54% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2930 | 30 | 322 | 42% | 2993 | 56% |
|  |  | T1 | 3109 | 30 | 302 | 50% | 3109 | 57% |
|  |  | P1 | 3067 | 39 | 184 | 48% | 3081 | 52% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2485 | 35 | 298 | 39% | 2604 | 26% |
|  |  | T1 | 2757 | 35 | 256 | 49% | 2761 | 38% |
|  |  | P1 | 2669 | 37 | 216 | 48% | 2680 | 43% |