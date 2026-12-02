# Engine: Rose

Author: 

Home: https://github.com/87flowers/Rose

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3200<sub>(+134) | 3433<sub>(+97) | 3480<sub>(+60) |  |
| 1.0.0 | 2026-06-27 | 3066 | 3336 | 3420 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-28 | 3191<sub>(+98) | 3406<sub>(+82) | 3492<sub>(+94) |  |
| 1.0.0 | 2026-06-27 | 3093 | 3324 | 3398 |  |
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

Generated: 2026-12-02 05:42:57

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3066, 3200]
  line "E1: LTC (60.0+0.60s)" [3336, 3433]
  line "E1: VLTC (2m24s+1.12s)" [3420, 3480]
  line "P1: STC (8.0+0.08s)" [3093, 3191]
  line "P1: LTC (60.0+0.60s)" [3324, 3406]
  line "P1: VLTC (2m24s+1.12s)" [3398, 3492]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3492 | 54 | 84 | 55% | 3457 | 71% |
|  |  | E1 | 3480 | 33 | 220 | 51% | 3471 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3406 | 42 | 140 | 53% | 3387 | 74% |
|  |  | E1 | 3433 | 35 | 196 | 52% | 3424 | 74% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3191 | 73 | 48 | 53% | 3168 | 65% |
|  |  | E1 | 3200 | 36 | 214 | 50% | 3195 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3406 | 25 | 390 | 49% | 3411 | 71% |
|  |  | P1 | 3398 | 34 | 224 | 50% | 3397 | 66% |
|  |  | E1 | 3420 | 24 | 442 | 50% | 3421 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3352 | 27 | 346 | 50% | 3347 | 65% |
|  |  | P1 | 3324 | 26 | 378 | 48% | 3336 | 66% |
|  |  | E1 | 3336 | 23 | 486 | 48% | 3349 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3121 | 28 | 364 | 50% | 3112 | 57% |
|  |  | P1 | 3093 | 32 | 276 | 47% | 3119 | 48% |
|  |  | E1 | 3066 | 23 | 516 | 48% | 3083 | 52% |