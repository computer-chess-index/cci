# Engine: Arabica

Author: Genio Mo

Home: https://github.com/geniomdev/arabica-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 2967<sub>(+91) | 3227<sub>(+50) | 3320<sub>(+41) |  |
| 0.4.12 | 2026-11-26 | 2876<sub>(+119) | 3177<sub>(+83) | 3279<sub>(+70) |  |
| 0.4.7 | 2026-11-11 | 2757<sub>(-16) | 3094<sub>(-11) | 3209<sub>(-11) |  |
| 0.4.1 | 2026-11-01 | 2773<sub>(+62) | 3105<sub>(-15) | 3220<sub>(+80) |  |
| 0.3.2 | 2026-10-27 | 2711 | 3120 | 3140 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3024<sub>(+76) | 3295<sub>(+51) | 3367<sub>(+57) |  |
| 0.4.12 | 2026-11-26 | 2948<sub>(+63) | 3244<sub>(+11) | 3310<sub>(+13) |  |
| 0.4.7 | 2026-11-11 | 2885<sub>(+63) | 3233<sub>(+43) | 3297<sub>(+50) |  |
| 0.4.1 | 2026-11-01 | 2822<sub>(+61) | 3190<sub>(+62) | 3247<sub>(+8) |  |
| 0.3.2 | 2026-10-27 | 2761 | 3128 | 3239 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3.2 | 2026-10-27 | 2761 | 3128 | 3239 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Arabica+<version>&body=###%20Engine%20name%0AArabica%0A%0A###%20Version%0A0.4.14" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 08:11:15

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.2", "0.4.1", "0.4.7", "0.4.12", "0.4.14"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2711, 2773, 2757, 2876, 2967]
  line "E1: LTC (60.0+0.60s)" [3120, 3105, 3094, 3177, 3227]
  line "E1: VLTC (2m24s+1.12s)" [3140, 3220, 3209, 3279, 3320]
  line "P1: STC (8.0+0.08s)" [2761, 2822, 2885, 2948, 3024]
  line "P1: LTC (60.0+0.60s)" [3128, 3190, 3233, 3244, 3295]
  line "P1: VLTC (2m24s+1.12s)" [3239, 3247, 3297, 3310, 3367]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.14 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3320 | 44 | 144 | 52% | 3305 | 54% |
|  |  | P1 | 3367 | 41 | 148 | 53% | 3345 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3227 | 30 | 296 | 50% | 3224 | 61% |
|  |  | P1 | 3295 | 38 | 176 | 48% | 3309 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2967 | 33 | 270 | 50% | 2967 | 44% |
|  |  | P1 | 3024 | 38 | 200 | 50% | 3024 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.12 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3310 | 42 | 148 | 46% | 3339 | 63% |
|  |  | E1 | 3279 | 41 | 160 | 52% | 3264 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3244 | 100 | 24 | 52% | 3231 | 71% |
|  |  | E1 | 3177 | 37 | 196 | 47% | 3194 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2948 | 42 | 164 | 45% | 2986 | 48% |
|  |  | E1 | 2876 | 38 | 220 | 53% | 2850 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.7 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3209 | 32 | 268 | 49% | 3221 | 57% |
|  |  | P1 | 3297 | 38 | 190 | 51% | 3287 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3094 | 39 | 192 | 49% | 3101 | 47% |
|  |  | P1 | 3233 | 46 | 128 | 51% | 3225 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2757 | 32 | 298 | 47% | 2778 | 41% |
|  |  | P1 | 2885 | 39 | 188 | 53% | 2858 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3247 | 34 | 240 | 51% | 3225 | 57% |
|  |  | E1 | 3220 | 32 | 270 | 51% | 3202 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3190 | 34 | 252 | 52% | 3141 | 53% |
|  |  | E1 | 3105 | 29 | 358 | 56% | 3032 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2822 | 37 | 232 | 52% | 2774 | 39% |
|  |  | E1 | 2773 | 30 | 384 | 57% | 2672 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3239 | 41 | 164 | 54% | 3212 | 57% |
|  |  | E1 | 3140 | 32 | 272 | 48% | 3152 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3128 | 44 | 140 | 50% | 3131 | 55% |
|  |  | E1 | 3120 | 39 | 188 | 50% | 3116 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2711 | 33 | 290 | 46% | 2746 | 37% |
|  |  | P1 | 2761 | 43 | 164 | 50% | 2762 | 39% |