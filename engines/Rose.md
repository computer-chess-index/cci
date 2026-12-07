# Engine: Rose

Author: 

Home: https://github.com/87flowers/Rose

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3131<sub>(+115) | 3383<sub>(+97) | 3430<sub>(+59) |  |
| 1.0.0 | 2026-06-27 | 3016 | 3286 | 3371 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3217<sub>(+117) | 3410<sub>(+80) | 3502<sub>(+97) |  |
| 1.0.0 | 2026-06-27 | 3100 | 3330 | 3405 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-06-27 | 3121 | 3352 | 3406 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Rose+<version>&body=###%20Engine%20name%0ARose%0A%0A###%20Version%0A1.0.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 07:14:11

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0"]
  y-axis "Elo Rating" 3000 --> 3600
  line "E1: STC (8.0+0.08s)" [3016, 3131]
  line "E1: LTC (60.0+0.60s)" [3286, 3383]
  line "E1: VLTC (2m24s+1.12s)" [3371, 3430]
  line "P1: STC (8.0+0.08s)" [3100, 3217]
  line "P1: LTC (60.0+0.60s)" [3330, 3410]
  line "P1: VLTC (2m24s+1.12s)" [3405, 3502]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3502 | 52 | 92 | 55% | 3468 | 68% |
|  |  | E1 | 3430 | 32 | 236 | 51% | 3422 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3410 | 39 | 164 | 52% | 3397 | 73% |
|  |  | E1 | 3383 | 33 | 232 | 51% | 3376 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3217 | 46 | 124 | 52% | 3201 | 64% |
|  |  | E1 | 3131 | 27 | 370 | 49% | 3140 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3406 | 25 | 390 | 49% | 3411 | 71% |
|  |  | P1 | 3405 | 34 | 224 | 50% | 3405 | 66% |
|  |  | E1 | 3371 | 24 | 442 | 50% | 3372 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3352 | 27 | 346 | 50% | 3347 | 65% |
|  |  | P1 | 3330 | 26 | 394 | 48% | 3343 | 66% |
|  |  | E1 | 3286 | 23 | 498 | 48% | 3301 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3121 | 28 | 364 | 50% | 3112 | 57% |
|  |  | P1 | 3100 | 31 | 292 | 47% | 3127 | 49% |
|  |  | E1 | 3016 | 23 | 524 | 48% | 3035 | 52% |