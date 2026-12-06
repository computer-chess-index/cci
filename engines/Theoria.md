# Engine: Theoria

Author: 

Home: https://www.theoriachess.org/

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-02-21 | 3251<sub>(-119) | 3295<sub>(-284) | 3302<sub>(-282) |  |
| 0.1 | 2026-01-27 | 3370 | 3579 | 3584 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.2 | 2026-02-21 | 3259<sub>(-192) | 3270<sub>(-324) | 3303<sub>(-283) |  |
| 0.1 | 2026-01-27 | 3451 | 3594 | 3586 |  |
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

Generated: 2026-12-06 10:05:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.1", "0.2"]
  y-axis "Elo Rating" 3200 --> 3600
  line "E1: STC (8.0+0.08s)" [3370, 3251]
  line "E1: LTC (60.0+0.60s)" [3579, 3295]
  line "E1: VLTC (2m24s+1.12s)" [3584, 3302]
  line "P1: STC (8.0+0.08s)" [3451, 3259]
  line "P1: LTC (60.0+0.60s)" [3594, 3270]
  line "P1: VLTC (2m24s+1.12s)" [3586, 3303]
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
|  |  | P1 | 3303 | 27 | 348 | 53% | 3271 | 69% |
|  |  | E1 | 3302 | 24 | 460 | 50% | 3281 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3297 | 22 | 514 | 50% | 3299 | 71% |
|  |  | P1 | 3270 | 25 | 408 | 54% | 3220 | 68% |
|  |  | E1 | 3295 | 23 | 504 | 54% | 3237 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3262 | 22 | 542 | 49% | 3270 | 65% |
|  |  | P1 | 3259 | 27 | 350 | 50% | 3254 | 64% |
|  |  | E1 | 3251 | 23 | 504 | 51% | 3247 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3586 | 94 | 36 | 72% | 3303 | 56% |
|  |  | E1 | 3584 | 48 | 114 | 62% | 3464 | 76% |
|  |  | T1 | 3587 | 32 | 218 | 53% | 3564 | 89% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3594 | 98 | 36 | 75% | 3260 | 50% |
|  |  | E1 | 3579 | 48 | 114 | 59% | 3398 | 71% |
|  |  | T1 | 3573 | 29 | 278 | 52% | 3549 | 86% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3451 | 80 | 44 | 61% | 3289 | 64% |
|  |  | E1 | 3370 | 32 | 264 | 57% | 3316 | 64% |
|  |  | T1 | 3443 | 27 | 356 | 55% | 3391 | 72% |