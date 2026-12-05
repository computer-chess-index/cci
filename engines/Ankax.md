# Engine: Ankax

Author: Amrou Anka

Home: https://github.com/amrouanka/ankax-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2121<sub>(+50) | 2417<sub>(+11) | 2471<sub>(-24) |  |
| 1.0.6 | 2026-11-12 | 2071<sub>(-4) | 2406<sub>(+107) | 2495<sub>(+83) |  |
| 1.0.4 | 2026-11-10 | 2075 | 2299 | 2412 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2178<sub>(+71) | 2431<sub>(-22) | 2515<sub>(-23) |  |
| 1.0.6 | 2026-11-12 | 2107<sub>(+50) | 2453<sub>(+72) | 2538<sub>(+190) |  |
| 1.0.4 | 2026-11-10 | 2057 | 2381 | 2348 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.4 | 2026-11-10 | 2057 | 2381 | 2348 |  |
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

Generated: 2026-12-05 08:11:01

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.4", "1.0.6", "1.1.0"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2075, 2071, 2121]
  line "E1: LTC (60.0+0.60s)" [2299, 2406, 2417]
  line "E1: VLTC (2m24s+1.12s)" [2412, 2495, 2471]
  line "P1: STC (8.0+0.08s)" [2057, 2107, 2178]
  line "P1: LTC (60.0+0.60s)" [2381, 2453, 2431]
  line "P1: VLTC (2m24s+1.12s)" [2348, 2538, 2515]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2515 | 44 | 160 | 51% | 2510 | 36% |
|  |  | E1 | 2471 | 37 | 248 | 47% | 2496 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2431 | 49 | 140 | 49% | 2448 | 29% |
|  |  | E1 | 2417 | 36 | 256 | 51% | 2407 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2178 | 41 | 196 | 49% | 2195 | 26% |
|  |  | E1 | 2121 | 38 | 268 | 51% | 2152 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.6 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2495 | 48 | 144 | 53% | 2471 | 31% |
|  |  | P1 | 2538 | 50 | 136 | 44% | 2601 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2453 | 46 | 160 | 48% | 2468 | 28% |
|  |  | E1 | 2406 | 42 | 192 | 51% | 2400 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2107 | 44 | 182 | 47% | 2141 | 21% |
|  |  | E1 | 2071 | 39 | 236 | 48% | 2097 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2348 | 43 | 186 | 49% | 2353 | 24% |
|  |  | E1 | 2412 | 41 | 204 | 52% | 2399 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2381 | 49 | 150 | 58% | 2311 | 28% |
|  |  | E1 | 2299 | 41 | 204 | 50% | 2286 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2057 | 47 | 172 | 51% | 2010 | 18% |
|  |  | E1 | 2075 | 42 | 208 | 56% | 1997 | 22% |