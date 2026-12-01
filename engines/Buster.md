# Engine: Buster

Author: Anders Carlsson

Home: https://github.com/andersrcarlsson-stack/Buster-Chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2202<sub>(+16) | 2498<sub>(-47) | 2623<sub>(+4) |  |
| 7.0.3 | 2026-10-29 | 2186<sub>(-39) | 2545<sub>(-46) | 2619<sub>(+12) |  |
| 7.0.2 | 2026-09-26 | 2225 | 2591 | 2607 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2218<sub>(+19) | 2518<sub>(+22) | 2580<sub>(+53) |  |
| 7.0.3 | 2026-10-29 | 2199<sub>(-14) | 2496<sub>(-78) | 2527<sub>(-100) |  |
| 7.0.2 | 2026-09-26 | 2213 | 2574 | 2627 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.2 | 2026-09-26 | 2213 | 2574 | 2627 |  |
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

Generated: 2026-12-01 05:36:42

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["7.0.2", "7.0.3", "7.0.4"]
  y-axis "Elo Rating" 2100 --> 2700
  line "E1: STC (8.0+0.08s)" [2225, 2186, 2202]
  line "E1: LTC (60.0+0.60s)" [2591, 2545, 2498]
  line "E1: VLTC (2m24s+1.12s)" [2607, 2619, 2623]
  line "P1: STC (8.0+0.08s)" [2213, 2199, 2218]
  line "P1: LTC (60.0+0.60s)" [2574, 2496, 2518]
  line "P1: VLTC (2m24s+1.12s)" [2627, 2527, 2580]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2580 | 44 | 172 | 50% | 2584 | 29% |
|  |  | E1 | 2623 | 32 | 352 | 48% | 2635 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2518 | 37 | 240 | 49% | 2520 | 31% |
|  |  | E1 | 2498 | 34 | 296 | 52% | 2480 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2218 | 41 | 204 | 48% | 2242 | 28% |
|  |  | E1 | 2202 | 34 | 292 | 51% | 2183 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2527 | 45 | 168 | 56% | 2456 | 32% |
|  |  | E1 | 2619 | 37 | 260 | 53% | 2583 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2545 | 30 | 396 | 57% | 2446 | 27% |
|  |  | P1 | 2496 | 44 | 188 | 57% | 2373 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2186 | 39 | 244 | 55% | 2113 | 19% |
|  |  | P1 | 2199 | 43 | 206 | 57% | 2105 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2627 | 48 | 140 | 50% | 2630 | 31% |
|  |  | E1 | 2607 | 37 | 240 | 55% | 2560 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2574 | 44 | 172 | 51% | 2562 | 30% |
|  |  | E1 | 2591 | 38 | 232 | 52% | 2572 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2213 | 55 | 116 | 53% | 2186 | 23% |
|  |  | E1 | 2225 | 39 | 220 | 47% | 2250 | 29% |