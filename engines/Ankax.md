# Engine: Ankax

Author: Amrou Anka

Home: https://github.com/amrouanka/ankax-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2120<sub>(+50) | 2415<sub>(+11) | 2469<sub>(-24) |  |
| 1.0.6 | 2026-11-12 | 2070<sub>(-4) | 2404<sub>(+106) | 2493<sub>(+82) |  |
| 1.0.4 | 2026-11-10 | 2074 | 2298 | 2411 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2167<sub>(+76) | 2425<sub>(-23) | 2510<sub>(-23) |  |
| 1.0.6 | 2026-11-12 | 2091<sub>(+39) | 2448<sub>(+73) | 2533<sub>(+192) |  |
| 1.0.4 | 2026-11-10 | 2052 | 2375 | 2341 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.4 | 2026-11-10 | 2052 | 2375 | 2341 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Ankax+<version>&body=###%20Engine%20name%0AAnkax%0A%0A###%20Version%0A1.1.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 05:35:51

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.4", "1.0.6", "1.1.0"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2074, 2070, 2120]
  line "E1: LTC (60.0+0.60s)" [2298, 2404, 2415]
  line "E1: VLTC (2m24s+1.12s)" [2411, 2493, 2469]
  line "P1: STC (8.0+0.08s)" [2052, 2091, 2167]
  line "P1: LTC (60.0+0.60s)" [2375, 2448, 2425]
  line "P1: VLTC (2m24s+1.12s)" [2341, 2533, 2510]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2469 | 37 | 248 | 47% | 2493 | 28% |
|  |  | P1 | 2510 | 44 | 160 | 51% | 2504 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2415 | 36 | 256 | 51% | 2406 | 29% |
|  |  | P1 | 2425 | 49 | 140 | 49% | 2441 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2167 | 41 | 204 | 48% | 2188 | 26% |
|  |  | E1 | 2120 | 38 | 268 | 51% | 2151 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2533 | 50 | 136 | 44% | 2595 | 30% |
|  |  | E1 | 2493 | 48 | 144 | 53% | 2469 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2448 | 46 | 160 | 48% | 2462 | 28% |
|  |  | E1 | 2404 | 42 | 192 | 51% | 2399 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2091 | 44 | 186 | 46% | 2134 | 21% |
|  |  | E1 | 2070 | 39 | 236 | 48% | 2094 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2341 | 43 | 186 | 49% | 2348 | 24% |
|  |  | E1 | 2411 | 41 | 204 | 52% | 2398 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2375 | 49 | 150 | 58% | 2306 | 28% |
|  |  | E1 | 2298 | 41 | 204 | 50% | 2284 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2052 | 47 | 172 | 51% | 2003 | 18% |
|  |  | E1 | 2074 | 42 | 208 | 56% | 1995 | 22% |