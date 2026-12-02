# Engine: NarcNext

Author: Madushan B. Dissanayake

Home: https://github.com/Madushan996/NARC-NEXT

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3177<sub>(-6) | 3398<sub>(-7) | 3449<sub>(-22) |  |
| 5.0 | 2026-11-02 | 3183<sub>(+393) | 3405<sub>(+253) | 3471<sub>(+217) |  |
| 4.1 | 2026-08-06 | 2790 | 3152 | 3254 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3208<sub>(+27) | 3413<sub>(+39) | 3425<sub>(+20) |  |
| 5.0 | 2026-11-02 | 3181<sub>(+389) | 3374<sub>(+220) | 3405<sub>(+151) |  |
| 4.1 | 2026-08-06 | 2792 | 3154 | 3254 |  |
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

Generated: 2026-12-02 05:41:04

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1", "5.0", "5.1"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2790, 3183, 3177]
  line "E1: LTC (60.0+0.60s)" [3152, 3405, 3398]
  line "E1: VLTC (2m24s+1.12s)" [3254, 3471, 3449]
  line "P1: STC (8.0+0.08s)" [2792, 3181, 3208]
  line "P1: LTC (60.0+0.60s)" [3154, 3374, 3413]
  line "P1: VLTC (2m24s+1.12s)" [3254, 3405, 3425]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3425 | 45 | 114 | 50% | 3421 | 83% |
|  |  | E1 | 3449 | 30 | 274 | 52% | 3437 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3413 | 34 | 216 | 48% | 3429 | 73% |
|  |  | E1 | 3398 | 29 | 298 | 50% | 3398 | 71% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3177 | 26 | 382 | 50% | 3182 | 61% |
|  |  | P1 | 3208 | 35 | 212 | 49% | 3218 | 63% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3405 | 43 | 134 | 53% | 3387 | 72% |
|  |  | E1 | 3471 | 32 | 252 | 54% | 3440 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3374 | 33 | 230 | 56% | 3332 | 75% |
|  |  | E1 | 3405 | 28 | 336 | 54% | 3376 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3181 | 42 | 154 | 51% | 3166 | 60% |
|  |  | E1 | 3183 | 27 | 376 | 51% | 3154 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3281 | 30 | 308 | 51% | 3270 | 55% |
|  |  | P1 | 3254 | 31 | 276 | 48% | 3267 | 57% |
|  |  | E1 | 3254 | 27 | 378 | 47% | 3275 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3163 | 30 | 318 | 52% | 3150 | 54% |
|  |  | P1 | 3154 | 35 | 226 | 49% | 3160 | 56% |
|  |  | E1 | 3152 | 28 | 372 | 48% | 3164 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2792 | 37 | 236 | 46% | 2835 | 38% |
|  |  | E1 | 2790 | 29 | 386 | 45% | 2838 | 37% |
|  |  | T1 | 2871 | 28 | 392 | 50% | 2870 | 42% |