# Engine: Ankax

Author: Amrou Anka

Home: https://github.com/amrouanka/ankax-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2121<sub>(+50) | 2414<sub>(+8) | 2471<sub>(-25) |  |
| 1.0.6 | 2026-11-12 | 2071<sub>(-4) | 2406<sub>(+107) | 2496<sub>(+82) |  |
| 1.0.4 | 2026-11-10 | 2075 | 2299 | 2414 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2174<sub>(+76) | 2433<sub>(-23) | 2518<sub>(-23) |  |
| 1.0.6 | 2026-11-12 | 2098<sub>(+41) | 2456<sub>(+73) | 2541<sub>(+193) |  |
| 1.0.4 | 2026-11-10 | 2057 | 2383 | 2348 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.4 | 2026-11-10 | 2057 | 2383 | 2348 |  |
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

Generated: 2026-12-07 05:41:04

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.4", "1.0.6", "1.1.0"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2075, 2071, 2121]
  line "E1: LTC (60.0+0.60s)" [2299, 2406, 2414]
  line "E1: VLTC (2m24s+1.12s)" [2414, 2496, 2471]
  line "P1: STC (8.0+0.08s)" [2057, 2098, 2174]
  line "P1: LTC (60.0+0.60s)" [2383, 2456, 2433]
  line "P1: VLTC (2m24s+1.12s)" [2348, 2541, 2518]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2471 | 37 | 248 | 47% | 2496 | 28% |
|  |  | P1 | 2518 | 44 | 160 | 51% | 2511 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2433 | 49 | 140 | 49% | 2449 | 29% |
|  |  | E1 | 2414 | 36 | 260 | 51% | 2408 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2174 | 41 | 204 | 48% | 2195 | 26% |
|  |  | E1 | 2121 | 38 | 268 | 51% | 2152 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2541 | 50 | 136 | 44% | 2603 | 30% |
|  |  | E1 | 2496 | 47 | 148 | 53% | 2472 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2456 | 46 | 160 | 48% | 2471 | 28% |
|  |  | E1 | 2406 | 42 | 192 | 51% | 2400 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2098 | 44 | 186 | 46% | 2141 | 21% |
|  |  | E1 | 2071 | 39 | 236 | 48% | 2095 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2348 | 43 | 186 | 49% | 2353 | 24% |
|  |  | E1 | 2414 | 41 | 204 | 52% | 2399 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2383 | 49 | 150 | 58% | 2314 | 28% |
|  |  | E1 | 2299 | 41 | 204 | 50% | 2287 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2057 | 47 | 172 | 51% | 2010 | 18% |
|  |  | E1 | 2075 | 42 | 208 | 56% | 1997 | 22% |