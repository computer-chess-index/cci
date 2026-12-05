# Engine: Aurora

Author: Winston Cai

Home: https://github.com/kjljixx/Aurora-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.28.1 | 2026-10-25 | 2368<sub>(-30) | 2751<sub>(+33) | 2842<sub>(+11) |  |
| 1.28.0 | 2026-09-21 | 2398<sub>(+104) | 2718<sub>(+118) | 2831<sub>(+212) |  |
| 1.27.0timehotfix | 2026-05-28 | 2294 | 2600 | 2619 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.28.1 | 2026-10-25 | 2426<sub>(+41) | 2789<sub>(+30) | 2853<sub>(-6) |  |
| 1.28.0 | 2026-09-21 | 2385<sub>(+66) | 2759<sub>(+268) | 2859<sub>(+240) |  |
| 1.27.0timehotfix | 2026-05-28 | 2319 | 2491 | 2619 |  |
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

Generated: 2026-12-05 05:36:20

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.27.0timehotfix", "1.28.0", "1.28.1"]
  y-axis "Elo Rating" 2200 --> 2900
  line "E1: STC (8.0+0.08s)" [2294, 2398, 2368]
  line "E1: LTC (60.0+0.60s)" [2600, 2718, 2751]
  line "E1: VLTC (2m24s+1.12s)" [2619, 2831, 2842]
  line "P1: STC (8.0+0.08s)" [2319, 2385, 2426]
  line "P1: LTC (60.0+0.60s)" [2491, 2759, 2789]
  line "P1: VLTC (2m24s+1.12s)" [2619, 2859, 2853]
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
| 1.28.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2853 | 36 | 238 | 49% | 2859 | 42% |
|  |  | E1 | 2842 | 30 | 344 | 50% | 2846 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2789 | 35 | 276 | 47% | 2822 | 30% |
|  |  | E1 | 2751 | 30 | 370 | 48% | 2770 | 32% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2426 | 40 | 212 | 48% | 2446 | 26% |
|  |  | E1 | 2368 | 33 | 320 | 51% | 2365 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.28.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2865 | 41 | 188 | 54% | 2824 | 37% |
|  |  | P1 | 2859 | 41 | 176 | 47% | 2880 | 44% |
|  |  | E1 | 2831 | 30 | 370 | 53% | 2805 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2789 | 34 | 280 | 56% | 2738 | 38% |
|  |  | P1 | 2759 | 36 | 254 | 54% | 2699 | 35% |
|  |  | E1 | 2718 | 34 | 268 | 49% | 2727 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2438 | 39 | 234 | 49% | 2452 | 23% |
|  |  | P1 | 2385 | 39 | 240 | 46% | 2435 | 22% |
|  |  | E1 | 2398 | 40 | 232 | 50% | 2403 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.27.0timehotfix | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2619 | 36 | 248 | 47% | 2650 | 33% |
|  |  | T1 | 2627 | 28 | 408 | 48% | 2642 | 32% |
|  |  | P1 | 2619 | 33 | 296 | 44% | 2684 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2600 | 37 | 252 | 53% | 2534 | 31% |
|  |  | T1 | 2601 | 28 | 434 | 51% | 2593 | 29% |
|  |  | P1 | 2491 | 42 | 206 | 53% | 2468 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2368 | 28 | 448 | 49% | 2381 | 22% |
|  |  | P1 | 2319 | 44 | 192 | 45% | 2383 | 24% |
|  |  | E1 | 2294 | 39 | 236 | 49% | 2300 | 20% |