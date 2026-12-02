# Engine: Buster

Author: Anders Carlsson

Home: https://github.com/andersrcarlsson-stack/Buster-Chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2201<sub>(+17) | 2496<sub>(-47) | 2622<sub>(+3) |  |
| 7.0.3 | 2026-10-29 | 2184<sub>(-29) | 2543<sub>(-48) | 2619<sub>(+12) |  |
| 7.0.2 | 2026-09-26 | 2213 | 2591 | 2607 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2222<sub>(+26) | 2515<sub>(+20) | 2577<sub>(+51) |  |
| 7.0.3 | 2026-10-29 | 2196<sub>(-13) | 2495<sub>(-71) | 2526<sub>(-82) |  |
| 7.0.2 | 2026-09-26 | 2209 | 2566 | 2608 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.2 | 2026-09-26 | 2209 | 2566 | 2608 |  |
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

Generated: 2026-12-02 05:36:42

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["7.0.2", "7.0.3", "7.0.4"]
  y-axis "Elo Rating" 2100 --> 2700
  line "E1: STC (8.0+0.08s)" [2213, 2184, 2201]
  line "E1: LTC (60.0+0.60s)" [2591, 2543, 2496]
  line "E1: VLTC (2m24s+1.12s)" [2607, 2619, 2622]
  line "P1: STC (8.0+0.08s)" [2209, 2196, 2222]
  line "P1: LTC (60.0+0.60s)" [2566, 2495, 2515]
  line "P1: VLTC (2m24s+1.12s)" [2608, 2526, 2577]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2577 | 44 | 176 | 50% | 2581 | 30% |
|  |  | E1 | 2622 | 32 | 352 | 48% | 2634 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2515 | 37 | 240 | 49% | 2518 | 31% |
|  |  | E1 | 2496 | 34 | 296 | 52% | 2479 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2222 | 40 | 208 | 49% | 2240 | 28% |
|  |  | E1 | 2201 | 34 | 292 | 51% | 2182 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.3 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2619 | 37 | 260 | 53% | 2581 | 24% |
|  |  | P1 | 2526 | 45 | 168 | 56% | 2454 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2543 | 30 | 396 | 57% | 2444 | 27% |
|  |  | P1 | 2495 | 44 | 188 | 57% | 2371 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2184 | 39 | 244 | 55% | 2111 | 19% |
|  |  | P1 | 2196 | 43 | 206 | 57% | 2102 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2608 | 44 | 168 | 48% | 2623 | 32% |
|  |  | E1 | 2607 | 37 | 240 | 55% | 2560 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2566 | 43 | 180 | 51% | 2561 | 29% |
|  |  | E1 | 2591 | 38 | 232 | 52% | 2572 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2209 | 54 | 118 | 53% | 2182 | 23% |
|  |  | E1 | 2213 | 36 | 252 | 47% | 2242 | 28% |