# Engine: Endspiel

Author: Thilo Horstmann

Home: https://github.com/thilo11/endspiel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3002<sub>(+1) | 3343<sub>(-6) | 3406<sub>(+24) |  |
| 2.3.0 | 2026-11-12 | 3001<sub>(-27) | 3349<sub>(+10) | 3382<sub>(-24) |  |
| 2.2.0 | 2026-10-30 | 3028 | 3339 | 3406 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3062<sub>(-5) | 3263<sub>(-76) | 3434<sub>(+58) |  |
| 2.3.0 | 2026-11-12 | 3067<sub>(-38) | 3339<sub>(-17) | 3376<sub>(-2) |  |
| 2.2.0 | 2026-10-30 | 3105 | 3356 | 3378 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.2.0 | 2026-10-30 | 3105 | 3356 | 3378 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Endspiel+<version>&body=###%20Engine%20name%0AEndspiel%0A%0A###%20Version%0A2.4.0" target="_blank">Submit new version</a>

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

Generated: 2026-11-30 05:38:16

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2.0", "2.3.0", "2.4.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3028, 3001, 3002]
  line "E1: LTC (60.0+0.60s)" [3339, 3349, 3343]
  line "E1: VLTC (2m24s+1.12s)" [3406, 3382, 3406]
  line "P1: STC (8.0+0.08s)" [3105, 3067, 3062]
  line "P1: LTC (60.0+0.60s)" [3356, 3339, 3263]
  line "P1: VLTC (2m24s+1.12s)" [3378, 3376, 3434]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3434 | 74 | 44 | 51% | 3425 | 75% |
|  |  | E1 | 3406 | 32 | 240 | 48% | 3418 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3263 | 52 | 92 | 51% | 3259 | 73% |
|  |  | E1 | 3343 | 33 | 232 | 48% | 3356 | 66% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3062 | 71 | 48 | 51% | 3054 | 73% |
|  |  | E1 | 3002 | 43 | 148 | 49% | 3009 | 53% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3376 | 46 | 136 | 58% | 3189 | 61% |
|  |  | E1 | 3382 | 37 | 200 | 54% | 3308 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3349 | 35 | 221 | 55% | 3290 | 66% |
|  |  | P1 | 3339 | 53 | 104 | 58% | 3164 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3001 | 36 | 236 | 50% | 2998 | 45% |
|  |  | P1 | 3067 | 39 | 206 | 57% | 2994 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3378 | 116 | 16 | 50% | 3375 | 88% |
|  |  | E1 | 3406 | 41 | 148 | 50% | 3405 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3356 | 75 | 44 | 52% | 3341 | 68% |
|  |  | E1 | 3339 | 34 | 224 | 52% | 3324 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3105 | 49 | 108 | 50% | 3101 | 61% |
|  |  | E1 | 3028 | 36 | 208 | 48% | 3042 | 54% |