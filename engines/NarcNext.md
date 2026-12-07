# Engine: NarcNext

Author: Madushan B. Dissanayake

Home: https://github.com/Madushan996/NARC-NEXT

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3125<sub>(-12) | 3352<sub>(-3) | 3397<sub>(-29) |  |
| 5.0 | 2026-11-02 | 3137<sub>(+392) | 3355<sub>(+253) | 3426<sub>(+222) |  |
| 4.1 | 2026-08-06 | 2745 | 3102 | 3204 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3216<sub>(+23) | 3416<sub>(+29) | 3432<sub>(+10) |  |
| 5.0 | 2026-11-02 | 3193<sub>(+393) | 3387<sub>(+225) | 3422<sub>(+162) |  |
| 4.1 | 2026-08-06 | 2800 | 3162 | 3260 |  |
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

Generated: 2026-12-07 06:53:30

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1", "5.0", "5.1"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2745, 3137, 3125]
  line "E1: LTC (60.0+0.60s)" [3102, 3355, 3352]
  line "E1: VLTC (2m24s+1.12s)" [3204, 3426, 3397]
  line "P1: STC (8.0+0.08s)" [2800, 3193, 3216]
  line "P1: LTC (60.0+0.60s)" [3162, 3387, 3416]
  line "P1: VLTC (2m24s+1.12s)" [3260, 3422, 3432]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3432 | 45 | 114 | 50% | 3429 | 83% |
|  |  | E1 | 3397 | 28 | 314 | 51% | 3390 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3416 | 32 | 248 | 47% | 3434 | 73% |
|  |  | E1 | 3352 | 28 | 326 | 51% | 3348 | 71% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3216 | 33 | 238 | 49% | 3225 | 63% |
|  |  | E1 | 3125 | 26 | 402 | 50% | 3133 | 61% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3422 | 41 | 146 | 54% | 3397 | 71% |
|  |  | E1 | 3426 | 30 | 276 | 54% | 3394 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3387 | 31 | 258 | 56% | 3344 | 74% |
|  |  | E1 | 3355 | 27 | 344 | 53% | 3329 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3193 | 39 | 178 | 51% | 3178 | 60% |
|  |  | E1 | 3137 | 27 | 388 | 51% | 3106 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3204 | 27 | 378 | 47% | 3225 | 58% |
|  |  | T1 | 3281 | 30 | 308 | 51% | 3270 | 55% |
|  |  | P1 | 3260 | 31 | 276 | 48% | 3274 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3102 | 28 | 372 | 48% | 3114 | 47% |
|  |  | T1 | 3163 | 30 | 318 | 52% | 3150 | 54% |
|  |  | P1 | 3162 | 35 | 226 | 49% | 3170 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2871 | 28 | 392 | 50% | 2870 | 42% |
|  |  | P1 | 2800 | 37 | 236 | 46% | 2844 | 38% |
|  |  | E1 | 2745 | 29 | 386 | 45% | 2792 | 37% |