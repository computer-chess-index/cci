# Engine: Ankax

Author: Amrou Anka

Home: https://github.com/amrouanka/ankax-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2168<sub>(+59) | 2462<sub>(+13) | 2514<sub>(-25) |  |
| 1.0.6 | 2026-11-12 | 2109<sub>(-13) | 2449<sub>(+104) | 2539<sub>(+79) |  |
| 1.0.4 | 2026-11-10 | 2122 | 2345 | 2460 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2168<sub>(+71) | 2425<sub>(-23) | 2512<sub>(-31) |  |
| 1.0.6 | 2026-11-12 | 2097<sub>(+45) | 2448<sub>(+73) | 2543<sub>(+202) |  |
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

Generated: 2026-12-02 05:35:40

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.4", "1.0.6", "1.1.0"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2122, 2109, 2168]
  line "E1: LTC (60.0+0.60s)" [2345, 2449, 2462]
  line "E1: VLTC (2m24s+1.12s)" [2460, 2539, 2514]
  line "P1: STC (8.0+0.08s)" [2052, 2097, 2168]
  line "P1: LTC (60.0+0.60s)" [2375, 2448, 2425]
  line "P1: VLTC (2m24s+1.12s)" [2341, 2543, 2512]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2512 | 47 | 144 | 51% | 2502 | 35% |
|  |  | E1 | 2514 | 38 | 232 | 47% | 2545 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2425 | 49 | 140 | 49% | 2441 | 29% |
|  |  | E1 | 2462 | 36 | 256 | 51% | 2453 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2168 | 43 | 184 | 48% | 2191 | 24% |
|  |  | E1 | 2168 | 39 | 252 | 51% | 2199 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2543 | 50 | 132 | 45% | 2593 | 31% |
|  |  | E1 | 2539 | 48 | 140 | 53% | 2518 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2448 | 46 | 160 | 48% | 2462 | 28% |
|  |  | E1 | 2449 | 43 | 188 | 50% | 2446 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2097 | 44 | 178 | 46% | 2136 | 22% |
|  |  | E1 | 2109 | 40 | 220 | 47% | 2145 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2341 | 43 | 186 | 49% | 2348 | 24% |
|  |  | E1 | 2460 | 41 | 204 | 52% | 2445 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2375 | 49 | 150 | 58% | 2306 | 28% |
|  |  | E1 | 2345 | 41 | 204 | 50% | 2331 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2122 | 42 | 208 | 56% | 2044 | 22% |
|  |  | P1 | 2052 | 47 | 172 | 51% | 2005 | 18% |