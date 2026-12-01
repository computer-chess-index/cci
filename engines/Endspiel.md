# Engine: Endspiel

Author: Thilo Horstmann

Home: https://github.com/thilo11/endspiel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3023<sub>(+22) | 3347<sub>(-4) | 3407<sub>(+24) |  |
| 2.3.0 | 2026-11-12 | 3001<sub>(-27) | 3351<sub>(+12) | 3383<sub>(-24) |  |
| 2.2.0 | 2026-10-30 | 3028 | 3339 | 3407 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3060<sub>(-6) | 3262<sub>(-75) | 3433<sub>(+59) |  |
| 2.3.0 | 2026-11-12 | 3066<sub>(-36) | 3337<sub>(-18) | 3374<sub>(-4) |  |
| 2.2.0 | 2026-10-30 | 3102 | 3355 | 3378 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.2.0 | 2026-10-30 | 3102 | 3355 | 3378 |  |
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

Generated: 2026-12-01 05:38:21

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2.0", "2.3.0", "2.4.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3028, 3001, 3023]
  line "E1: LTC (60.0+0.60s)" [3339, 3351, 3347]
  line "E1: VLTC (2m24s+1.12s)" [3407, 3383, 3407]
  line "P1: STC (8.0+0.08s)" [3102, 3066, 3060]
  line "P1: LTC (60.0+0.60s)" [3355, 3337, 3262]
  line "P1: VLTC (2m24s+1.12s)" [3378, 3374, 3433]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3433 | 74 | 44 | 51% | 3424 | 75% |
|  |  | E1 | 3407 | 29 | 278 | 49% | 3417 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3262 | 50 | 96 | 51% | 3256 | 74% |
|  |  | E1 | 3347 | 32 | 248 | 49% | 3356 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3060 | 66 | 56 | 51% | 3052 | 73% |
|  |  | E1 | 3023 | 38 | 200 | 52% | 3011 | 52% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3383 | 37 | 200 | 54% | 3309 | 65% |
|  |  | P1 | 3374 | 46 | 136 | 58% | 3186 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3351 | 35 | 221 | 55% | 3290 | 66% |
|  |  | P1 | 3337 | 53 | 104 | 58% | 3162 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3001 | 36 | 236 | 50% | 2998 | 45% |
|  |  | P1 | 3066 | 39 | 206 | 57% | 2992 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3378 | 116 | 16 | 50% | 3375 | 88% |
|  |  | E1 | 3407 | 41 | 148 | 50% | 3406 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3355 | 75 | 44 | 52% | 3340 | 68% |
|  |  | E1 | 3339 | 34 | 224 | 52% | 3324 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3102 | 49 | 108 | 50% | 3098 | 61% |
|  |  | E1 | 3028 | 36 | 208 | 48% | 3042 | 54% |