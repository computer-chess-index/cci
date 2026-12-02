# Engine: Endspiel

Author: Thilo Horstmann

Home: https://github.com/thilo11/endspiel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3021<sub>(+21) | 3348<sub>(-4) | 3406<sub>(+24) |  |
| 2.3.0 | 2026-11-12 | 3000<sub>(-27) | 3352<sub>(+13) | 3382<sub>(-24) |  |
| 2.2.0 | 2026-10-30 | 3027 | 3339 | 3406 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3075<sub>(+13) | 3262<sub>(-70) | 3416<sub>(+45) |  |
| 2.3.0 | 2026-11-12 | 3062<sub>(-38) | 3332<sub>(-20) | 3371<sub>(-4) |  |
| 2.2.0 | 2026-10-30 | 3100 | 3352 | 3375 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.2.0 | 2026-10-30 | 3100 | 3352 | 3375 |  |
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

Generated: 2026-12-02 05:38:23

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2.0", "2.3.0", "2.4.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3027, 3000, 3021]
  line "E1: LTC (60.0+0.60s)" [3339, 3352, 3348]
  line "E1: VLTC (2m24s+1.12s)" [3406, 3382, 3406]
  line "P1: STC (8.0+0.08s)" [3100, 3062, 3075]
  line "P1: LTC (60.0+0.60s)" [3352, 3332, 3262]
  line "P1: VLTC (2m24s+1.12s)" [3375, 3371, 3416]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3416 | 71 | 48 | 49% | 3422 | 73% |
|  |  | E1 | 3406 | 29 | 294 | 49% | 3416 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3262 | 49 | 104 | 51% | 3255 | 73% |
|  |  | E1 | 3348 | 31 | 264 | 49% | 3353 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3075 | 58 | 76 | 53% | 3051 | 64% |
|  |  | E1 | 3021 | 36 | 216 | 52% | 3012 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3382 | 37 | 200 | 54% | 3308 | 65% |
|  |  | P1 | 3371 | 46 | 136 | 58% | 3183 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3352 | 34 | 225 | 55% | 3291 | 66% |
|  |  | P1 | 3332 | 50 | 112 | 57% | 3173 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3062 | 39 | 206 | 57% | 2989 | 46% |
|  |  | E1 | 3000 | 36 | 236 | 50% | 2997 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3375 | 116 | 16 | 50% | 3374 | 88% |
|  |  | E1 | 3406 | 41 | 148 | 50% | 3405 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3352 | 75 | 44 | 52% | 3337 | 68% |
|  |  | E1 | 3339 | 34 | 224 | 52% | 3324 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3100 | 49 | 108 | 50% | 3096 | 61% |
|  |  | E1 | 3027 | 36 | 208 | 48% | 3040 | 54% |