# Engine: Ravager

Author: Abhinav Tiwari

Home: https://github.com/erensh27/Ravager

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3308<sub>(+411) | 3545<sub>(+286) | 3588<sub>(+204) |  |
| 3.3.0 | 2026-10-09 | 2897<sub>(+410) | 3259<sub>(+328) | 3384<sub>(+321) |  |
| 2.0 | 2026-08-23 | 2487 | 2931 | 3063 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3393<sub>(+361) | 3595<sub>(+271) | 3607<sub>(+193) |  |
| 3.3.0 | 2026-10-09 | 3032<sub>(+360) | 3324<sub>(+253) | 3414<sub>(+200) |  |
| 2.0 | 2026-08-23 | 2672 | 3071 | 3214 |  |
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

Generated: 2026-12-07 07:10:15

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0", "3.3.0", "3"]
  y-axis "Elo Rating" 2400 --> 3700
  line "E1: STC (8.0+0.08s)" [2487, 2897, 3308]
  line "E1: LTC (60.0+0.60s)" [2931, 3259, 3545]
  line "E1: VLTC (2m24s+1.12s)" [3063, 3384, 3588]
  line "P1: STC (8.0+0.08s)" [2672, 3032, 3393]
  line "P1: LTC (60.0+0.60s)" [3071, 3324, 3595]
  line "P1: VLTC (2m24s+1.12s)" [3214, 3414, 3607]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3607 | 38 | 164 | 55% | 3575 | 82% |
|  |  | E1 | 3588 | 27 | 306 | 48% | 3600 | 87% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3595 | 34 | 204 | 47% | 3614 | 82% |
|  |  | E1 | 3545 | 30 | 258 | 53% | 3524 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3393 | 36 | 192 | 53% | 3368 | 71% |
|  |  | E1 | 3308 | 24 | 480 | 54% | 3276 | 63% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3414 | 40 | 154 | 53% | 3397 | 71% |
|  |  | E1 | 3384 | 30 | 264 | 50% | 3382 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3324 | 26 | 382 | 55% | 3283 | 68% |
|  |  | E1 | 3259 | 26 | 388 | 55% | 3221 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3032 | 33 | 268 | 49% | 3020 | 54% |
|  |  | E1 | 2897 | 30 | 322 | 52% | 2881 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3220 | 31 | 274 | 50% | 3218 | 64% |
|  |  | P1 | 3214 | 37 | 204 | 49% | 3227 | 54% |
|  |  | E1 | 3063 | 30 | 302 | 44% | 3113 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3109 | 30 | 302 | 50% | 3109 | 57% |
|  |  | P1 | 3071 | 39 | 184 | 48% | 3085 | 52% |
|  |  | E1 | 2931 | 30 | 322 | 42% | 2994 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2757 | 35 | 256 | 49% | 2761 | 38% |
|  |  | P1 | 2672 | 37 | 216 | 48% | 2682 | 43% |
|  |  | E1 | 2487 | 35 | 298 | 39% | 2606 | 26% |