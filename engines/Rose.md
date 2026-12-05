# Engine: Rose

Author: 

Home: https://github.com/87flowers/Rose

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3135<sub>(+118) | 3382<sub>(+96) | 3430<sub>(+60) |  |
| 1.0.0 | 2026-06-27 | 3017 | 3286 | 3370 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3213<sub>(+115) | 3407<sub>(+79) | 3499<sub>(+96) |  |
| 1.0.0 | 2026-06-27 | 3098 | 3328 | 3403 |  |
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

Generated: 2026-12-05 05:42:56

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3017, 3135]
  line "E1: LTC (60.0+0.60s)" [3286, 3382]
  line "E1: VLTC (2m24s+1.12s)" [3370, 3430]
  line "P1: STC (8.0+0.08s)" [3098, 3213]
  line "P1: LTC (60.0+0.60s)" [3328, 3407]
  line "P1: VLTC (2m24s+1.12s)" [3403, 3499]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3499 | 52 | 92 | 55% | 3464 | 68% |
|  |  | E1 | 3430 | 33 | 228 | 51% | 3421 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3407 | 39 | 160 | 52% | 3394 | 73% |
|  |  | E1 | 3382 | 33 | 232 | 51% | 3375 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3213 | 47 | 116 | 52% | 3197 | 63% |
|  |  | E1 | 3135 | 30 | 294 | 49% | 3144 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3370 | 24 | 442 | 50% | 3371 | 70% |
|  |  | T1 | 3406 | 25 | 390 | 49% | 3411 | 71% |
|  |  | P1 | 3403 | 34 | 224 | 50% | 3402 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3286 | 23 | 494 | 48% | 3299 | 65% |
|  |  | T1 | 3352 | 27 | 346 | 50% | 3347 | 65% |
|  |  | P1 | 3328 | 26 | 386 | 48% | 3340 | 66% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3017 | 23 | 516 | 48% | 3035 | 52% |
|  |  | T1 | 3121 | 28 | 364 | 50% | 3112 | 57% |
|  |  | P1 | 3098 | 32 | 284 | 47% | 3123 | 49% |