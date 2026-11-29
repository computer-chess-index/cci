# Engine: Scarlet

Author: Evan Guerra

Home: https://github.com/EIG520/scarlet

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-10-13 | 2801<sub>(+735) | 3112<sub>(+681) | 3200<sub>(+644) |  |
| 1.0 | 2026-07-26 | 2066 | 2431 | 2556 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-10-13 | 2885<sub>(+765) | 3101<sub>(+690) | 3177<sub>(+706) |  |
| 1.0 | 2026-07-26 | 2120 | 2411 | 2471 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-07-26 | 2194 | 2468 | 2520 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Scarlet+<version>&body=###%20Engine%20name%0AScarlet%0A%0A###%20Version%0A1.0" target="_blank">Submit new version</a>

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

Generated: 2026-11-29 05:42:53

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "2.0"]
  y-axis "Elo Rating" 2000 --> 3200
  line "E1: STC (8.0+0.08s)" [2066, 2801]
  line "E1: LTC (60.0+0.60s)" [2431, 3112]
  line "E1: VLTC (2m24s+1.12s)" [2556, 3200]
  line "P1: STC (8.0+0.08s)" [2120, 2885]
  line "P1: LTC (60.0+0.60s)" [2411, 3101]
  line "P1: VLTC (2m24s+1.12s)" [2471, 3177]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3177 | 32 | 292 | 53% | 3144 | 49% |
|  |  | E1 | 3200 | 26 | 420 | 51% | 3181 | 51% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3101 | 34 | 266 | 52% | 3078 | 39% |
|  |  | E1 | 3112 | 26 | 440 | 50% | 3106 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2885 | 29 | 390 | 48% | 2889 | 35% |
|  |  | E1 | 2801 | 27 | 468 | 54% | 2754 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2520 | 37 | 252 | 50% | 2525 | 24% |
|  |  | P1 | 2471 | 41 | 226 | 47% | 2485 | 21% |
|  |  | E1 | 2556 | 34 | 300 | 50% | 2552 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2411 | 42 | 208 | 47% | 2456 | 21% |
|  |  | E1 | 2431 | 35 | 286 | 52% | 2398 | 26% |
|  |  | T1 | 2468 | 37 | 250 | 51% | 2437 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2120 | 38 | 252 | 48% | 2126 | 21% |
|  |  | E1 | 2066 | 32 | 348 | 46% | 2109 | 22% |
|  |  | T1 | 2194 | 39 | 244 | 50% | 2187 | 18% |