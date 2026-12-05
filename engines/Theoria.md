# Engine: Theoria

Author: 

Home: https://www.theoriachess.org/

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-02-21 | 3254<sub>(-117) | 3297<sub>(-279) | 3302<sub>(-284) |  |
| 0.1 | 2026-01-27 | 3371 | 3576 | 3586 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-02-21 | 3264<sub>(-192) | 3274<sub>(-312) | 3312<sub>(-279) |  |
| 0.1 | 2026-01-27 | 3456 | 3586 | 3591 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-02-21 | 3262<sub>(-181) | 3297<sub>(-276) | 3276<sub>(-311) |  |
| 0.1 | 2026-01-27 | 3443 | 3573 | 3587 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Theoria+<version>&body=###%20Engine%20name%0ATheoria%0A%0A###%20Version%0A0.2" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 08:25:07

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.1", "0.2"]
  y-axis "Elo Rating" 3200 --> 3600
  line "E1: STC (8.0+0.08s)" [3371, 3254]
  line "E1: LTC (60.0+0.60s)" [3576, 3297]
  line "E1: VLTC (2m24s+1.12s)" [3586, 3302]
  line "P1: STC (8.0+0.08s)" [3456, 3264]
  line "P1: LTC (60.0+0.60s)" [3586, 3274]
  line "P1: VLTC (2m24s+1.12s)" [3591, 3312]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.1", "0.2"]
  y-axis "Elo Rating" 3200 --> 3600
  line "T1: STC (8.0+0.08s)" [3443, 3262]
  line "T1: LTC (60.0+0.60s)" [3573, 3297]
  line "T1: VLTC (2m24s+1.12s)" [3587, 3276]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3276 | 23 | 480 | 50% | 3279 | 69% |
|  |  | P1 | 3312 | 28 | 340 | 53% | 3276 | 69% |
|  |  | E1 | 3302 | 24 | 456 | 50% | 3282 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3297 | 22 | 514 | 50% | 3299 | 71% |
|  |  | P1 | 3274 | 26 | 404 | 54% | 3224 | 67% |
|  |  | E1 | 3297 | 24 | 500 | 54% | 3239 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3264 | 27 | 350 | 50% | 3259 | 64% |
|  |  | E1 | 3254 | 23 | 498 | 51% | 3248 | 61% |
|  |  | T1 | 3262 | 22 | 542 | 49% | 3270 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3586 | 50 | 106 | 63% | 3456 | 75% |
|  |  | T1 | 3587 | 32 | 218 | 53% | 3564 | 89% |
|  |  | P1 | 3591 | 94 | 36 | 72% | 3310 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3576 | 52 | 102 | 60% | 3378 | 69% |
|  |  | T1 | 3573 | 29 | 278 | 52% | 3549 | 86% |
|  |  | P1 | 3586 | 107 | 32 | 77% | 3227 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3443 | 27 | 356 | 55% | 3391 | 72% |
|  |  | P1 | 3456 | 80 | 44 | 61% | 3295 | 64% |
|  |  | E1 | 3371 | 32 | 264 | 57% | 3317 | 64% |