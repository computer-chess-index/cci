# Engine: Fatalii

Author: Patrick Heck

Home: https://github.com/FitzOReilly/fatalii

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.10.1 | 2026-05-11 | 2187<sub>(+9) | 2503<sub>(-53) | 2623<sub>(-30) |  |
| 0.10.0 | 2026-03-09 | 2178 | 2556 | 2653 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.10.1 | 2026-05-11 | 2213<sub>(+18) | 2516<sub>(+41) | 2626<sub>(+22) |  |
| 0.10.0 | 2026-03-09 | 2195 | 2475 | 2604 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.10.1 | 2026-05-11 | 2284<sub>(+2) | 2520<sub>(-27) | 2610<sub>(-1) |  |
| 0.10.0 | 2026-03-09 | 2282 | 2547 | 2611 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Fatalii+<version>&body=###%20Engine%20name%0AFatalii%0A%0A###%20Version%0A0.10.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:38:37

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.10.0", "0.10.1"]
  y-axis "Elo Rating" 2100 --> 2700
  line "E1: STC (8.0+0.08s)" [2178, 2187]
  line "E1: LTC (60.0+0.60s)" [2556, 2503]
  line "E1: VLTC (2m24s+1.12s)" [2653, 2623]
  line "P1: STC (8.0+0.08s)" [2195, 2213]
  line "P1: LTC (60.0+0.60s)" [2475, 2516]
  line "P1: VLTC (2m24s+1.12s)" [2604, 2626]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.10.0", "0.10.1"]
  y-axis "Elo Rating" 2200 --> 2700
  line "T1: STC (8.0+0.08s)" [2282, 2284]
  line "T1: LTC (60.0+0.60s)" [2547, 2520]
  line "T1: VLTC (2m24s+1.12s)" [2611, 2610]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.10.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2623 | 29 | 426 | 53% | 2564 | 24% |
|  |  | T1 | 2610 | 26 | 490 | 50% | 2610 | 27% |
|  |  | P1 | 2626 | 34 | 294 | 52% | 2597 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2503 | 28 | 442 | 57% | 2426 | 27% |
|  |  | T1 | 2520 | 27 | 448 | 50% | 2523 | 31% |
|  |  | P1 | 2516 | 35 | 294 | 46% | 2572 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2187 | 28 | 434 | 50% | 2190 | 24% |
|  |  | T1 | 2284 | 28 | 438 | 49% | 2294 | 27% |
|  |  | P1 | 2213 | 34 | 304 | 47% | 2253 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.10.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2611 | 29 | 424 | 48% | 2635 | 25% |
|  |  | P1 | 2604 | 59 | 104 | 50% | 2608 | 26% |
|  |  | E1 | 2653 | 52 | 130 | 47% | 2703 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2547 | 28 | 454 | 51% | 2543 | 25% |
|  |  | P1 | 2475 | 57 | 116 | 45% | 2546 | 22% |
|  |  | E1 | 2556 | 47 | 164 | 54% | 2526 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2282 | 27 | 464 | 52% | 2257 | 25% |
|  |  | P1 | 2195 | 53 | 136 | 52% | 2168 | 20% |
|  |  | E1 | 2178 | 44 | 182 | 52% | 2148 | 24% |