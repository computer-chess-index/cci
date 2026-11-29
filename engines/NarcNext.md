# Engine: NarcNext

Author: Madushan B. Dissanayake

Home: https://github.com/Madushan996/NARC-NEXT

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3177<sub>(-6) | 3399<sub>(-4) | 3444<sub>(-26) |  |
| 5.0 | 2026-11-02 | 3183<sub>(+393) | 3403<sub>(+251) | 3470<sub>(+216) |  |
| 4.1 | 2026-08-06 | 2790 | 3152 | 3254 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3205<sub>(+26) | 3416<sub>(+41) | 3426<sub>(+20) |  |
| 5.0 | 2026-11-02 | 3179<sub>(+386) | 3375<sub>(+220) | 3406<sub>(+151) |  |
| 4.1 | 2026-08-06 | 2793 | 3155 | 3255 |  |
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

Generated: 2026-11-29 05:40:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1", "5.0", "5.1"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2790, 3183, 3177]
  line "E1: LTC (60.0+0.60s)" [3152, 3403, 3399]
  line "E1: VLTC (2m24s+1.12s)" [3254, 3470, 3444]
  line "P1: STC (8.0+0.08s)" [2793, 3179, 3205]
  line "P1: LTC (60.0+0.60s)" [3155, 3375, 3416]
  line "P1: VLTC (2m24s+1.12s)" [3255, 3406, 3426]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3444 | 31 | 254 | 51% | 3434 | 74% |
|  |  | P1 | 3426 | 45 | 114 | 50% | 3424 | 83% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3399 | 29 | 286 | 50% | 3398 | 72% |
|  |  | P1 | 3416 | 36 | 192 | 47% | 3434 | 72% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3177 | 27 | 370 | 50% | 3182 | 61% |
|  |  | P1 | 3205 | 37 | 192 | 48% | 3221 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3406 | 43 | 134 | 53% | 3389 | 72% |
|  |  | E1 | 3470 | 32 | 252 | 54% | 3438 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3375 | 33 | 230 | 56% | 3333 | 75% |
|  |  | E1 | 3403 | 29 | 308 | 54% | 3374 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3179 | 43 | 150 | 51% | 3167 | 59% |
|  |  | E1 | 3183 | 28 | 360 | 51% | 3152 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3255 | 31 | 276 | 48% | 3268 | 57% |
|  |  | E1 | 3254 | 27 | 378 | 47% | 3274 | 58% |
|  |  | T1 | 3281 | 30 | 308 | 51% | 3270 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3155 | 35 | 226 | 49% | 3163 | 56% |
|  |  | E1 | 3152 | 28 | 372 | 48% | 3164 | 47% |
|  |  | T1 | 3163 | 30 | 318 | 52% | 3150 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2793 | 37 | 236 | 46% | 2836 | 38% |
|  |  | E1 | 2790 | 29 | 386 | 45% | 2838 | 37% |
|  |  | T1 | 2871 | 28 | 392 | 50% | 2870 | 42% |