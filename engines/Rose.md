# Engine: Rose

Author: 

Home: https://github.com/87flowers/Rose

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3198<sub>(+131) | 3434<sub>(+98) | 3471<sub>(+51) |  |
| 1.0.0 | 2026-06-27 | 3067 | 3336 | 3420 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3197<sub>(+104) | 3329<sub>(0) | 3497<sub>(+94) |  |
| 1.0.0 | 2026-06-27 | 3093 | 3329 | 3403 |  |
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

Generated: 2026-11-30 05:42:45

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3067, 3198]
  line "E1: LTC (60.0+0.60s)" [3336, 3434]
  line "E1: VLTC (2m24s+1.12s)" [3420, 3471]
  line "P1: STC (8.0+0.08s)" [3093, 3197]
  line "P1: LTC (60.0+0.60s)" [3329, 3329]
  line "P1: VLTC (2m24s+1.12s)" [3403, 3497]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3497 | 59 | 72 | 56% | 3456 | 69% |
|  |  | E1 | 3471 | 42 | 136 | 51% | 3463 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3329 | 134 | 12 | 50% | 3329 | 83% |
|  |  | E1 | 3434 | 41 | 148 | 53% | 3417 | 76% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3197 | 84 | 36 | 54% | 3167 | 64% |
|  |  | E1 | 3198 | 46 | 126 | 52% | 3186 | 59% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3406 | 25 | 390 | 49% | 3411 | 71% |
|  |  | P1 | 3403 | 34 | 224 | 50% | 3402 | 66% |
|  |  | E1 | 3420 | 24 | 442 | 50% | 3421 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3352 | 27 | 346 | 50% | 3347 | 65% |
|  |  | P1 | 3329 | 26 | 374 | 49% | 3340 | 66% |
|  |  | E1 | 3336 | 23 | 482 | 48% | 3349 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3121 | 28 | 364 | 50% | 3112 | 57% |
|  |  | P1 | 3093 | 33 | 272 | 46% | 3124 | 49% |
|  |  | E1 | 3067 | 24 | 508 | 48% | 3083 | 52% |