# Engine: Sapling

Author: Timothy Jones

Home: https://github.com/Timmoth/Sapling

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3060<sub>(+20) | 3309<sub>(-7) | 3403<sub>(+13) |  |
| 2.0.0 | 2026-10-21 | 3040 | 3316 | 3390 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3081<sub>(+58) | 3287<sub>(-25) | 3370<sub>(+18) |  |
| 2.0.0 | 2026-10-21 | 3023 | 3312 | 3352 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-10-21 | 3023 | 3312 | 3352 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Sapling+<version>&body=###%20Engine%20name%0ASapling%0A%0A###%20Version%0A2.1.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:43:19

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0.0", "2.1.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3040, 3060]
  line "E1: LTC (60.0+0.60s)" [3316, 3309]
  line "E1: VLTC (2m24s+1.12s)" [3390, 3403]
  line "P1: STC (8.0+0.08s)" [3023, 3081]
  line "P1: LTC (60.0+0.60s)" [3312, 3287]
  line "P1: VLTC (2m24s+1.12s)" [3352, 3370]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3403 | 27 | 340 | 50% | 3403 | 74% |
|  |  | P1 | 3370 | 38 | 168 | 49% | 3376 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3309 | 26 | 394 | 48% | 3321 | 66% |
|  |  | P1 | 3287 | 29 | 308 | 52% | 3275 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3081 | 35 | 222 | 51% | 3071 | 59% |
|  |  | E1 | 3060 | 29 | 336 | 51% | 3054 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3352 | 38 | 258 | 67% | 2727 | 48% |
|  |  | E1 | 3390 | 29 | 368 | 61% | 3025 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3312 | 39 | 242 | 68% | 2680 | 48% |
|  |  | E1 | 3316 | 26 | 460 | 60% | 3035 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3023 | 40 | 240 | 66% | 2485 | 40% |
|  |  | E1 | 3040 | 31 | 348 | 56% | 2796 | 43% |