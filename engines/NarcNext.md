# Engine: NarcNext

Author: Madushan B. Dissanayake

Home: https://github.com/Madushan996/NARC-NEXT

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3173<sub>(-6) | 3394<sub>(-8) | 3445<sub>(-23) |  |
| 5.0 | 2026-11-02 | 3179<sub>(+391) | 3402<sub>(+254) | 3468<sub>(+219) |  |
| 4.1 | 2026-08-06 | 2788 | 3148 | 3249 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3204<sub>(+21) | 3413<sub>(+37) | 3426<sub>(+20) |  |
| 5.0 | 2026-11-02 | 3183<sub>(+390) | 3376<sub>(+221) | 3406<sub>(+152) |  |
| 4.1 | 2026-08-06 | 2793 | 3155 | 3254 |  |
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

Generated: 2026-12-03 05:41:33

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1", "5.0", "5.1"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2788, 3179, 3173]
  line "E1: LTC (60.0+0.60s)" [3148, 3402, 3394]
  line "E1: VLTC (2m24s+1.12s)" [3249, 3468, 3445]
  line "P1: STC (8.0+0.08s)" [2793, 3183, 3204]
  line "P1: LTC (60.0+0.60s)" [3155, 3376, 3413]
  line "P1: VLTC (2m24s+1.12s)" [3254, 3406, 3426]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3426 | 45 | 114 | 50% | 3422 | 83% |
|  |  | E1 | 3445 | 30 | 274 | 52% | 3434 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3413 | 33 | 220 | 48% | 3430 | 73% |
|  |  | E1 | 3394 | 29 | 306 | 50% | 3394 | 72% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3204 | 34 | 220 | 48% | 3220 | 63% |
|  |  | E1 | 3173 | 26 | 386 | 50% | 3179 | 61% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3468 | 32 | 252 | 54% | 3437 | 72% |
|  |  | P1 | 3406 | 43 | 134 | 53% | 3389 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3376 | 33 | 234 | 56% | 3333 | 75% |
|  |  | E1 | 3402 | 28 | 340 | 54% | 3374 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3183 | 42 | 154 | 51% | 3168 | 60% |
|  |  | E1 | 3179 | 27 | 376 | 51% | 3151 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3281 | 30 | 308 | 51% | 3270 | 55% |
|  |  | P1 | 3254 | 31 | 276 | 48% | 3267 | 57% |
|  |  | E1 | 3249 | 27 | 378 | 47% | 3271 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3163 | 30 | 318 | 52% | 3150 | 54% |
|  |  | P1 | 3155 | 35 | 226 | 49% | 3162 | 56% |
|  |  | E1 | 3148 | 28 | 372 | 48% | 3160 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2871 | 28 | 392 | 50% | 2870 | 42% |
|  |  | P1 | 2793 | 37 | 236 | 46% | 2836 | 38% |
|  |  | E1 | 2788 | 29 | 386 | 45% | 2835 | 37% |