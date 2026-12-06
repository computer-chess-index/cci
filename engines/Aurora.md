# Engine: Aurora

Author: Winston Cai

Home: https://github.com/kjljixx/Aurora-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.28.1 | 2026-10-25 | 2369<sub>(-26) | 2750<sub>(+35) | 2839<sub>(+9) |  |
| 1.28.0 | 2026-09-21 | 2395<sub>(+103) | 2715<sub>(+118) | 2830<sub>(+214) |  |
| 1.27.0timehotfix | 2026-05-28 | 2292 | 2597 | 2616 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.28.1 | 2026-10-25 | 2419<sub>(+38) | 2784<sub>(+30) | 2847<sub>(-7) |  |
| 1.28.0 | 2026-09-21 | 2381<sub>(+68) | 2754<sub>(+269) | 2854<sub>(+242) |  |
| 1.27.0timehotfix | 2026-05-28 | 2313 | 2485 | 2612 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.28.0 | 2026-09-21 | 2438<sub>(+70) | 2789<sub>(+188) | 2865<sub>(+238) |  |
| 1.27.0timehotfix | 2026-05-28 | 2368 | 2601 | 2627 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Aurora+<version>&body=###%20Engine%20name%0AAurora%0A%0A###%20Version%0A1.28.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 05:36:37

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.27.0timehotfix", "1.28.0", "1.28.1"]
  y-axis "Elo Rating" 2200 --> 2900
  line "E1: STC (8.0+0.08s)" [2292, 2395, 2369]
  line "E1: LTC (60.0+0.60s)" [2597, 2715, 2750]
  line "E1: VLTC (2m24s+1.12s)" [2616, 2830, 2839]
  line "P1: STC (8.0+0.08s)" [2313, 2381, 2419]
  line "P1: LTC (60.0+0.60s)" [2485, 2754, 2784]
  line "P1: VLTC (2m24s+1.12s)" [2612, 2854, 2847]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.27.0timehotfix", "1.28.0"]
  y-axis "Elo Rating" 2300 --> 2900
  line "T1: STC (8.0+0.08s)" [2368, 2438]
  line "T1: LTC (60.0+0.60s)" [2601, 2789]
  line "T1: VLTC (2m24s+1.12s)" [2627, 2865]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.28.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2839 | 30 | 344 | 50% | 2844 | 43% |
|  |  | P1 | 2847 | 36 | 238 | 49% | 2854 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2784 | 35 | 276 | 47% | 2816 | 30% |
|  |  | E1 | 2750 | 30 | 370 | 48% | 2768 | 32% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2419 | 40 | 216 | 48% | 2439 | 25% |
|  |  | E1 | 2369 | 33 | 328 | 51% | 2363 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.28.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2865 | 41 | 188 | 54% | 2824 | 37% |
|  |  | P1 | 2854 | 41 | 180 | 48% | 2873 | 43% |
|  |  | E1 | 2830 | 30 | 370 | 53% | 2803 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2789 | 34 | 280 | 56% | 2738 | 38% |
|  |  | P1 | 2754 | 36 | 254 | 54% | 2693 | 35% |
|  |  | E1 | 2715 | 34 | 268 | 49% | 2726 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2438 | 39 | 234 | 49% | 2452 | 23% |
|  |  | P1 | 2381 | 39 | 244 | 46% | 2429 | 23% |
|  |  | E1 | 2395 | 40 | 232 | 50% | 2402 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.27.0timehotfix | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2616 | 36 | 248 | 47% | 2649 | 33% |
|  |  | T1 | 2627 | 28 | 408 | 48% | 2642 | 32% |
|  |  | P1 | 2612 | 33 | 296 | 44% | 2678 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2597 | 37 | 252 | 53% | 2531 | 31% |
|  |  | T1 | 2601 | 28 | 434 | 51% | 2593 | 29% |
|  |  | P1 | 2485 | 42 | 206 | 53% | 2462 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2292 | 39 | 236 | 49% | 2299 | 20% |
|  |  | T1 | 2368 | 28 | 448 | 49% | 2381 | 22% |
|  |  | P1 | 2313 | 44 | 192 | 45% | 2377 | 24% |