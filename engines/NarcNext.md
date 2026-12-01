# Engine: NarcNext

Author: Madushan B. Dissanayake

Home: https://github.com/Madushan996/NARC-NEXT

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3178<sub>(-5) | 3401<sub>(-5) | 3451<sub>(-21) |  |
| 5.0 | 2026-11-02 | 3183<sub>(+391) | 3406<sub>(+254) | 3472<sub>(+218) |  |
| 4.1 | 2026-08-06 | 2792 | 3152 | 3254 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3210<sub>(+27) | 3417<sub>(+41) | 3428<sub>(+21) |  |
| 5.0 | 2026-11-02 | 3183<sub>(+388) | 3376<sub>(+220) | 3407<sub>(+151) |  |
| 4.1 | 2026-08-06 | 2795 | 3156 | 3256 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.1 | 2026-08-06 | 2871 | 3163 | 3281 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+NarcNext+<version>&body=###%20Engine%20name%0ANarcNext%0A%0A###%20Version%0A4.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:40:57

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1", "5.0", "5.1"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2792, 3183, 3178]
  line "E1: LTC (60.0+0.60s)" [3152, 3406, 3401]
  line "E1: VLTC (2m24s+1.12s)" [3254, 3472, 3451]
  line "P1: STC (8.0+0.08s)" [2795, 3183, 3210]
  line "P1: LTC (60.0+0.60s)" [3156, 3376, 3417]
  line "P1: VLTC (2m24s+1.12s)" [3256, 3407, 3428]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3428 | 45 | 114 | 50% | 3424 | 83% |
|  |  | E1 | 3451 | 30 | 274 | 52% | 3438 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3417 | 34 | 208 | 48% | 3433 | 73% |
|  |  | E1 | 3401 | 29 | 294 | 50% | 3399 | 71% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3210 | 36 | 204 | 49% | 3221 | 62% |
|  |  | E1 | 3178 | 26 | 382 | 50% | 3183 | 61% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3407 | 43 | 134 | 53% | 3390 | 72% |
|  |  | E1 | 3472 | 32 | 252 | 54% | 3441 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3376 | 33 | 230 | 56% | 3335 | 75% |
|  |  | E1 | 3406 | 28 | 332 | 54% | 3378 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3183 | 42 | 154 | 51% | 3170 | 60% |
|  |  | E1 | 3183 | 27 | 372 | 51% | 3155 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3281 | 30 | 308 | 51% | 3270 | 55% |
|  |  | P1 | 3256 | 31 | 276 | 48% | 3270 | 57% |
|  |  | E1 | 3254 | 27 | 378 | 47% | 3275 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3163 | 30 | 318 | 52% | 3150 | 54% |
|  |  | P1 | 3156 | 35 | 226 | 49% | 3163 | 56% |
|  |  | E1 | 3152 | 28 | 372 | 48% | 3166 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2871 | 28 | 392 | 50% | 2870 | 42% |
|  |  | P1 | 2795 | 37 | 236 | 46% | 2838 | 38% |
|  |  | E1 | 2792 | 29 | 386 | 45% | 2839 | 37% |