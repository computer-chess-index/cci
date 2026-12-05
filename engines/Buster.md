# Engine: Buster

Author: Anders Carlsson

Home: https://github.com/andersrcarlsson-stack/Buster-Chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2153<sub>(+15) | 2452<sub>(-44) | 2576<sub>(+6) |  |
| 7.0.3 | 2026-10-29 | 2138<sub>(-42) | 2496<sub>(-45) | 2570<sub>(+18) |  |
| 7.0.2 | 2026-09-26 | 2180 | 2541 | 2552 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2228<sub>(+26) | 2522<sub>(+20) | 2576<sub>(+42) |  |
| 7.0.3 | 2026-10-29 | 2202<sub>(-19) | 2502<sub>(-71) | 2534<sub>(-92) |  |
| 7.0.2 | 2026-09-26 | 2221 | 2573 | 2626 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.2 | 2026-09-26 | 2221 | 2573 | 2626 |  |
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

Generated: 2026-12-05 05:36:44

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["7.0.2", "7.0.3", "7.0.4"]
  y-axis "Elo Rating" 2100 --> 2700
  line "E1: STC (8.0+0.08s)" [2180, 2138, 2153]
  line "E1: LTC (60.0+0.60s)" [2541, 2496, 2452]
  line "E1: VLTC (2m24s+1.12s)" [2552, 2570, 2576]
  line "P1: STC (8.0+0.08s)" [2221, 2202, 2228]
  line "P1: LTC (60.0+0.60s)" [2573, 2502, 2522]
  line "P1: VLTC (2m24s+1.12s)" [2626, 2534, 2576]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2576 | 43 | 184 | 49% | 2588 | 29% |
|  |  | E1 | 2576 | 31 | 356 | 48% | 2587 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2522 | 37 | 244 | 49% | 2525 | 32% |
|  |  | E1 | 2452 | 34 | 300 | 52% | 2431 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2228 | 40 | 208 | 49% | 2245 | 28% |
|  |  | E1 | 2153 | 34 | 292 | 51% | 2134 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2534 | 45 | 168 | 56% | 2462 | 32% |
|  |  | E1 | 2570 | 37 | 260 | 53% | 2533 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2502 | 44 | 188 | 57% | 2377 | 28% |
|  |  | E1 | 2496 | 30 | 396 | 57% | 2398 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2202 | 43 | 206 | 57% | 2107 | 26% |
|  |  | E1 | 2138 | 39 | 244 | 55% | 2066 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2552 | 36 | 256 | 54% | 2515 | 29% |
|  |  | P1 | 2626 | 43 | 178 | 49% | 2628 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2541 | 37 | 248 | 52% | 2526 | 27% |
|  |  | P1 | 2573 | 42 | 184 | 51% | 2568 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2180 | 35 | 280 | 49% | 2191 | 28% |
|  |  | P1 | 2221 | 52 | 128 | 54% | 2190 | 24% |