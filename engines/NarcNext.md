# Engine: NarcNext

Author: Madushan B. Dissanayake

Home: https://github.com/Madushan996/NARC-NEXT

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3124<sub>(-11) | 3349<sub>(-3) | 3397<sub>(-27) |  |
| 5.0 | 2026-11-02 | 3135<sub>(+393) | 3352<sub>(+252) | 3424<sub>(+223) |  |
| 4.1 | 2026-08-06 | 2742 | 3100 | 3201 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3206<sub>(+27) | 3407<sub>(+32) | 3424<sub>(+14) |  |
| 5.0 | 2026-11-02 | 3179<sub>(+387) | 3375<sub>(+221) | 3410<sub>(+158) |  |
| 4.1 | 2026-08-06 | 2792 | 3154 | 3252 |  |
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

Generated: 2026-12-06 09:27:53

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1", "5.0", "5.1"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2742, 3135, 3124]
  line "E1: LTC (60.0+0.60s)" [3100, 3352, 3349]
  line "E1: VLTC (2m24s+1.12s)" [3201, 3424, 3397]
  line "P1: STC (8.0+0.08s)" [2792, 3179, 3206]
  line "P1: LTC (60.0+0.60s)" [3154, 3375, 3407]
  line "P1: VLTC (2m24s+1.12s)" [3252, 3410, 3424]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3397 | 29 | 282 | 52% | 3386 | 75% |
|  |  | P1 | 3424 | 45 | 114 | 50% | 3420 | 83% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3349 | 28 | 326 | 51% | 3345 | 71% |
|  |  | P1 | 3407 | 32 | 244 | 47% | 3426 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3206 | 33 | 238 | 49% | 3217 | 63% |
|  |  | E1 | 3124 | 26 | 398 | 50% | 3131 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3410 | 42 | 142 | 54% | 3387 | 70% |
|  |  | E1 | 3424 | 30 | 276 | 54% | 3391 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3375 | 32 | 250 | 56% | 3333 | 74% |
|  |  | E1 | 3352 | 27 | 344 | 53% | 3326 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3179 | 40 | 170 | 51% | 3168 | 59% |
|  |  | E1 | 3135 | 27 | 388 | 51% | 3104 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3252 | 31 | 276 | 48% | 3266 | 57% |
|  |  | E1 | 3201 | 27 | 378 | 47% | 3222 | 58% |
|  |  | T1 | 3281 | 30 | 308 | 51% | 3270 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3154 | 35 | 226 | 49% | 3160 | 56% |
|  |  | E1 | 3100 | 28 | 372 | 48% | 3113 | 47% |
|  |  | T1 | 3163 | 30 | 318 | 52% | 3150 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2742 | 29 | 386 | 45% | 2789 | 37% |
|  |  | T1 | 2871 | 28 | 392 | 50% | 2870 | 42% |
|  |  | P1 | 2792 | 37 | 236 | 46% | 2835 | 38% |