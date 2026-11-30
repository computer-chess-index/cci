# Engine: Buster

Author: Anders Carlsson

Home: https://github.com/andersrcarlsson-stack/Buster-Chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2201<sub>(+17) | 2493<sub>(-52) | 2623<sub>(+4) |  |
| 7.0.3 | 2026-10-29 | 2184<sub>(-44) | 2545<sub>(-44) | 2619<sub>(+9) |  |
| 7.0.2 | 2026-09-26 | 2228 | 2589 | 2610 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2221<sub>(+19) | 2519<sub>(+23) | 2583<sub>(+54) |  |
| 7.0.3 | 2026-10-29 | 2202<sub>(-13) | 2496<sub>(-73) | 2529<sub>(-101) |  |
| 7.0.2 | 2026-09-26 | 2215 | 2569 | 2630 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.2 | 2026-09-26 | 2215 | 2569 | 2630 |  |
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

Generated: 2026-11-30 05:36:40

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["7.0.2", "7.0.3", "7.0.4"]
  y-axis "Elo Rating" 2100 --> 2700
  line "E1: STC (8.0+0.08s)" [2228, 2184, 2201]
  line "E1: LTC (60.0+0.60s)" [2589, 2545, 2493]
  line "E1: VLTC (2m24s+1.12s)" [2610, 2619, 2623]
  line "P1: STC (8.0+0.08s)" [2215, 2202, 2221]
  line "P1: LTC (60.0+0.60s)" [2569, 2496, 2519]
  line "P1: VLTC (2m24s+1.12s)" [2630, 2529, 2583]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2583 | 44 | 172 | 50% | 2587 | 29% |
|  |  | E1 | 2623 | 32 | 352 | 48% | 2635 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2519 | 37 | 240 | 49% | 2520 | 31% |
|  |  | E1 | 2493 | 34 | 292 | 52% | 2479 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2221 | 41 | 204 | 48% | 2245 | 28% |
|  |  | E1 | 2201 | 34 | 292 | 51% | 2182 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2529 | 45 | 168 | 56% | 2457 | 32% |
|  |  | E1 | 2619 | 37 | 260 | 53% | 2583 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2496 | 44 | 188 | 57% | 2373 | 28% |
|  |  | E1 | 2545 | 30 | 396 | 57% | 2445 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2184 | 39 | 244 | 55% | 2113 | 19% |
|  |  | P1 | 2202 | 43 | 206 | 57% | 2107 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2630 | 48 | 140 | 50% | 2631 | 31% |
|  |  | E1 | 2610 | 38 | 228 | 55% | 2556 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2569 | 47 | 148 | 51% | 2564 | 30% |
|  |  | E1 | 2589 | 38 | 228 | 52% | 2570 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2215 | 55 | 116 | 53% | 2187 | 23% |
|  |  | E1 | 2228 | 39 | 212 | 47% | 2250 | 30% |