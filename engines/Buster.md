# Engine: Buster

Author: Anders Carlsson

Home: https://github.com/andersrcarlsson-stack/Buster-Chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2152<sub>(+15) | 2449<sub>(-46) | 2573<sub>(+5) |  |
| 7.0.3 | 2026-10-29 | 2137<sub>(-41) | 2495<sub>(-43) | 2568<sub>(+16) |  |
| 7.0.2 | 2026-09-26 | 2178 | 2538 | 2552 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2223<sub>(+27) | 2516<sub>(+20) | 2570<sub>(+43) |  |
| 7.0.3 | 2026-10-29 | 2196<sub>(-18) | 2496<sub>(-70) | 2527<sub>(-92) |  |
| 7.0.2 | 2026-09-26 | 2214 | 2566 | 2619 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.2 | 2026-09-26 | 2214 | 2566 | 2619 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Buster+<version>&body=###%20Engine%20name%0ABuster%0A%0A###%20Version%0A7.0.4" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 08:24:20

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["7.0.2", "7.0.3", "7.0.4"]
  y-axis "Elo Rating" 2100 --> 2700
  line "E1: STC (8.0+0.08s)" [2178, 2137, 2152]
  line "E1: LTC (60.0+0.60s)" [2538, 2495, 2449]
  line "E1: VLTC (2m24s+1.12s)" [2552, 2568, 2573]
  line "P1: STC (8.0+0.08s)" [2214, 2196, 2223]
  line "P1: LTC (60.0+0.60s)" [2566, 2496, 2516]
  line "P1: VLTC (2m24s+1.12s)" [2619, 2527, 2570]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2573 | 31 | 356 | 48% | 2585 | 27% |
|  |  | P1 | 2570 | 43 | 184 | 49% | 2581 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2449 | 34 | 300 | 52% | 2430 | 29% |
|  |  | P1 | 2516 | 37 | 244 | 49% | 2519 | 32% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2152 | 34 | 292 | 51% | 2133 | 26% |
|  |  | P1 | 2223 | 40 | 212 | 49% | 2238 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2527 | 45 | 168 | 56% | 2456 | 32% |
|  |  | E1 | 2568 | 37 | 260 | 53% | 2531 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2496 | 44 | 188 | 57% | 2372 | 28% |
|  |  | E1 | 2495 | 30 | 396 | 57% | 2395 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2196 | 43 | 206 | 57% | 2102 | 26% |
|  |  | E1 | 2137 | 39 | 244 | 55% | 2064 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2619 | 43 | 178 | 49% | 2623 | 33% |
|  |  | E1 | 2552 | 36 | 260 | 54% | 2514 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2566 | 42 | 184 | 51% | 2561 | 29% |
|  |  | E1 | 2538 | 37 | 248 | 52% | 2525 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2214 | 52 | 128 | 54% | 2182 | 24% |
|  |  | E1 | 2178 | 35 | 280 | 49% | 2188 | 28% |