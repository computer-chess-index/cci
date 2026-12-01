# Engine: Ankax

Author: Amrou Anka

Home: https://github.com/amrouanka/ankax-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2167<sub>(+57) | 2462<sub>(+9) | 2529<sub>(-12) |  |
| 1.0.6 | 2026-11-12 | 2110<sub>(-14) | 2453<sub>(+107) | 2541<sub>(+80) |  |
| 1.0.4 | 2026-11-10 | 2124 | 2346 | 2461 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2175<sub>(+76) | 2426<sub>(-26) | 2515<sub>(-20) |  |
| 1.0.6 | 2026-11-12 | 2099<sub>(+44) | 2452<sub>(+73) | 2535<sub>(+191) |  |
| 1.0.4 | 2026-11-10 | 2055 | 2379 | 2344 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.4 | 2026-11-10 | 2055 | 2379 | 2344 |  |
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

Generated: 2026-12-01 05:35:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.4", "1.0.6", "1.1.0"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2124, 2110, 2167]
  line "E1: LTC (60.0+0.60s)" [2346, 2453, 2462]
  line "E1: VLTC (2m24s+1.12s)" [2461, 2541, 2529]
  line "P1: STC (8.0+0.08s)" [2055, 2099, 2175]
  line "P1: LTC (60.0+0.60s)" [2379, 2452, 2426]
  line "P1: VLTC (2m24s+1.12s)" [2344, 2535, 2515]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2515 | 47 | 140 | 51% | 2504 | 35% |
|  |  | E1 | 2529 | 40 | 212 | 48% | 2547 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2426 | 49 | 136 | 48% | 2446 | 29% |
|  |  | E1 | 2462 | 38 | 228 | 52% | 2450 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2175 | 44 | 176 | 48% | 2195 | 24% |
|  |  | E1 | 2167 | 39 | 248 | 51% | 2201 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2535 | 51 | 128 | 44% | 2599 | 31% |
|  |  | E1 | 2541 | 48 | 140 | 53% | 2519 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2452 | 46 | 160 | 48% | 2465 | 28% |
|  |  | E1 | 2453 | 45 | 172 | 51% | 2446 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2099 | 44 | 178 | 46% | 2138 | 22% |
|  |  | E1 | 2110 | 40 | 220 | 47% | 2145 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2344 | 43 | 186 | 49% | 2350 | 24% |
|  |  | E1 | 2461 | 41 | 204 | 52% | 2446 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2379 | 49 | 150 | 58% | 2309 | 28% |
|  |  | E1 | 2346 | 41 | 204 | 50% | 2333 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2055 | 47 | 172 | 51% | 2007 | 18% |
|  |  | E1 | 2124 | 42 | 208 | 56% | 2044 | 22% |