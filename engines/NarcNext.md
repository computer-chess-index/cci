# Engine: NarcNext

Author: Madushan B. Dissanayake

Home: https://github.com/Madushan996/NARC-NEXT

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3173<sub>(-6) | 3394<sub>(-8) | 3445<sub>(-26) |  |
| 5.0 | 2026-11-02 | 3179<sub>(+390) | 3402<sub>(+254) | 3471<sub>(+222) |  |
| 4.1 | 2026-08-06 | 2789 | 3148 | 3249 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3208<sub>(+19) | 3414<sub>(+36) | 3426<sub>(+20) |  |
| 5.0 | 2026-11-02 | 3189<sub>(+394) | 3378<sub>(+223) | 3406<sub>(+151) |  |
| 4.1 | 2026-08-06 | 2795 | 3155 | 3255 |  |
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

Generated: 2026-12-04 05:41:02

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1", "5.0", "5.1"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2789, 3179, 3173]
  line "E1: LTC (60.0+0.60s)" [3148, 3402, 3394]
  line "E1: VLTC (2m24s+1.12s)" [3249, 3471, 3445]
  line "P1: STC (8.0+0.08s)" [2795, 3189, 3208]
  line "P1: LTC (60.0+0.60s)" [3155, 3378, 3414]
  line "P1: VLTC (2m24s+1.12s)" [3255, 3406, 3426]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3426 | 45 | 114 | 50% | 3424 | 83% |
|  |  | E1 | 3445 | 29 | 282 | 52% | 3434 | 75% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3414 | 33 | 228 | 48% | 3430 | 74% |
|  |  | E1 | 3394 | 29 | 306 | 50% | 3394 | 72% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3208 | 34 | 228 | 49% | 3220 | 63% |
|  |  | E1 | 3173 | 26 | 386 | 50% | 3178 | 61% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3471 | 31 | 264 | 54% | 3438 | 72% |
|  |  | P1 | 3406 | 43 | 134 | 53% | 3390 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3402 | 28 | 340 | 54% | 3374 | 69% |
|  |  | P1 | 3378 | 32 | 242 | 56% | 3336 | 74% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3189 | 41 | 158 | 52% | 3170 | 59% |
|  |  | E1 | 3179 | 27 | 376 | 51% | 3151 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3281 | 30 | 308 | 51% | 3270 | 55% |
|  |  | P1 | 3255 | 31 | 276 | 48% | 3268 | 57% |
|  |  | E1 | 3249 | 27 | 378 | 47% | 3271 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3163 | 30 | 318 | 52% | 3150 | 54% |
|  |  | P1 | 3155 | 35 | 226 | 49% | 3163 | 56% |
|  |  | E1 | 3148 | 28 | 372 | 48% | 3160 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2871 | 28 | 392 | 50% | 2870 | 42% |
|  |  | P1 | 2795 | 37 | 236 | 46% | 2838 | 38% |
|  |  | E1 | 2789 | 29 | 386 | 45% | 2835 | 37% |