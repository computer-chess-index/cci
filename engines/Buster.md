# Engine: Buster

Author: Anders Carlsson

Home: https://github.com/andersrcarlsson-stack/Buster-Chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2199<sub>(+15) | 2496<sub>(-45) | 2622<sub>(+6) |  |
| 7.0.3 | 2026-10-29 | 2184<sub>(-27) | 2541<sub>(-48) | 2616<sub>(+15) |  |
| 7.0.2 | 2026-09-26 | 2211 | 2589 | 2601 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2225<sub>(+26) | 2519<sub>(+20) | 2576<sub>(+45) |  |
| 7.0.3 | 2026-10-29 | 2199<sub>(-19) | 2499<sub>(-71) | 2531<sub>(-87) |  |
| 7.0.2 | 2026-09-26 | 2218 | 2570 | 2618 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.2 | 2026-09-26 | 2218 | 2570 | 2618 |  |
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

Generated: 2026-12-04 05:36:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["7.0.2", "7.0.3", "7.0.4"]
  y-axis "Elo Rating" 2100 --> 2700
  line "E1: STC (8.0+0.08s)" [2211, 2184, 2199]
  line "E1: LTC (60.0+0.60s)" [2589, 2541, 2496]
  line "E1: VLTC (2m24s+1.12s)" [2601, 2616, 2622]
  line "P1: STC (8.0+0.08s)" [2218, 2199, 2225]
  line "P1: LTC (60.0+0.60s)" [2570, 2499, 2519]
  line "P1: VLTC (2m24s+1.12s)" [2618, 2531, 2576]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2576 | 43 | 180 | 49% | 2585 | 29% |
|  |  | E1 | 2622 | 31 | 356 | 48% | 2633 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2519 | 37 | 244 | 49% | 2522 | 32% |
|  |  | E1 | 2496 | 34 | 300 | 52% | 2476 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2225 | 40 | 208 | 49% | 2242 | 28% |
|  |  | E1 | 2199 | 34 | 292 | 51% | 2182 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2531 | 45 | 168 | 56% | 2458 | 32% |
|  |  | E1 | 2616 | 37 | 260 | 53% | 2579 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2499 | 44 | 188 | 57% | 2375 | 28% |
|  |  | E1 | 2541 | 30 | 396 | 57% | 2442 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2199 | 43 | 206 | 57% | 2105 | 26% |
|  |  | E1 | 2184 | 39 | 244 | 55% | 2111 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2618 | 43 | 172 | 49% | 2627 | 33% |
|  |  | E1 | 2601 | 37 | 244 | 54% | 2558 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2570 | 43 | 180 | 51% | 2565 | 29% |
|  |  | E1 | 2589 | 37 | 240 | 52% | 2570 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2218 | 52 | 128 | 54% | 2187 | 24% |
|  |  | E1 | 2211 | 36 | 260 | 47% | 2240 | 28% |