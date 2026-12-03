# Engine: Ankax

Author: Amrou Anka

Home: https://github.com/amrouanka/ankax-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2168<sub>(+59) | 2461<sub>(+13) | 2515<sub>(-22) |  |
| 1.0.6 | 2026-11-12 | 2109<sub>(-13) | 2448<sub>(+103) | 2537<sub>(+79) |  |
| 1.0.4 | 2026-11-10 | 2122 | 2345 | 2458 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2175<sub>(+76) | 2427<sub>(-23) | 2510<sub>(-23) |  |
| 1.0.6 | 2026-11-12 | 2099<sub>(+46) | 2450<sub>(+73) | 2533<sub>(+189) |  |
| 1.0.4 | 2026-11-10 | 2053 | 2377 | 2344 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.4 | 2026-11-10 | 2053 | 2377 | 2344 |  |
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

Generated: 2026-12-03 05:35:44

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.4", "1.0.6", "1.1.0"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2122, 2109, 2168]
  line "E1: LTC (60.0+0.60s)" [2345, 2448, 2461]
  line "E1: VLTC (2m24s+1.12s)" [2458, 2537, 2515]
  line "P1: STC (8.0+0.08s)" [2053, 2099, 2175]
  line "P1: LTC (60.0+0.60s)" [2377, 2450, 2427]
  line "P1: VLTC (2m24s+1.12s)" [2344, 2533, 2510]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2510 | 46 | 152 | 50% | 2506 | 35% |
|  |  | E1 | 2515 | 37 | 240 | 47% | 2541 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2427 | 49 | 140 | 49% | 2444 | 29% |
|  |  | E1 | 2461 | 36 | 256 | 51% | 2452 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2175 | 42 | 188 | 49% | 2192 | 25% |
|  |  | E1 | 2168 | 39 | 252 | 51% | 2199 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2533 | 49 | 136 | 44% | 2595 | 30% |
|  |  | E1 | 2537 | 48 | 140 | 53% | 2515 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2450 | 46 | 160 | 48% | 2465 | 28% |
|  |  | E1 | 2448 | 43 | 188 | 50% | 2445 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2099 | 44 | 178 | 46% | 2138 | 22% |
|  |  | E1 | 2109 | 40 | 224 | 47% | 2144 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2344 | 43 | 186 | 49% | 2350 | 24% |
|  |  | E1 | 2458 | 41 | 204 | 52% | 2444 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2377 | 49 | 150 | 58% | 2309 | 28% |
|  |  | E1 | 2345 | 41 | 204 | 50% | 2331 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2053 | 47 | 172 | 51% | 2006 | 18% |
|  |  | E1 | 2122 | 42 | 208 | 56% | 2044 | 22% |