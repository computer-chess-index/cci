# Engine: Ankax

Author: Amrou Anka

Home: https://github.com/amrouanka/ankax-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2169<sub>(+52) | 2462<sub>(+12) | 2515<sub>(-22) |  |
| 1.0.6 | 2026-11-12 | 2117<sub>(-4) | 2450<sub>(+105) | 2537<sub>(+79) |  |
| 1.0.4 | 2026-11-10 | 2121 | 2345 | 2458 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2174<sub>(+75) | 2429<sub>(-23) | 2512<sub>(-23) |  |
| 1.0.6 | 2026-11-12 | 2099<sub>(+44) | 2452<sub>(+73) | 2535<sub>(+190) |  |
| 1.0.4 | 2026-11-10 | 2055 | 2379 | 2345 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.4 | 2026-11-10 | 2055 | 2379 | 2345 |  |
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

Generated: 2026-12-04 05:35:39

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.4", "1.0.6", "1.1.0"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2121, 2117, 2169]
  line "E1: LTC (60.0+0.60s)" [2345, 2450, 2462]
  line "E1: VLTC (2m24s+1.12s)" [2458, 2537, 2515]
  line "P1: STC (8.0+0.08s)" [2055, 2099, 2174]
  line "P1: LTC (60.0+0.60s)" [2379, 2452, 2429]
  line "P1: VLTC (2m24s+1.12s)" [2345, 2535, 2512]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2512 | 44 | 160 | 51% | 2507 | 36% |
|  |  | E1 | 2515 | 37 | 248 | 47% | 2541 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2429 | 49 | 140 | 49% | 2445 | 29% |
|  |  | E1 | 2462 | 36 | 256 | 51% | 2452 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2174 | 42 | 192 | 48% | 2194 | 25% |
|  |  | E1 | 2169 | 39 | 252 | 51% | 2201 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.6 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2537 | 48 | 140 | 53% | 2515 | 31% |
|  |  | P1 | 2535 | 49 | 136 | 44% | 2597 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2452 | 46 | 160 | 48% | 2466 | 28% |
|  |  | E1 | 2450 | 42 | 192 | 51% | 2445 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2099 | 44 | 178 | 46% | 2138 | 22% |
|  |  | E1 | 2117 | 39 | 236 | 48% | 2142 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2345 | 43 | 186 | 49% | 2350 | 24% |
|  |  | E1 | 2458 | 41 | 204 | 52% | 2444 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2379 | 49 | 150 | 58% | 2310 | 28% |
|  |  | E1 | 2345 | 41 | 204 | 50% | 2331 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2055 | 47 | 172 | 51% | 2007 | 18% |
|  |  | E1 | 2121 | 42 | 208 | 56% | 2043 | 22% |