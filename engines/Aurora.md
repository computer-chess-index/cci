# Engine: Aurora

Author: Winston Cai

Home: https://github.com/kjljixx/Aurora-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.28.1 | 2026-10-25 | 2381<sub>(-17) | 2751<sub>(+33) | 2842<sub>(+11) |  |
| 1.28.0 | 2026-09-21 | 2398<sub>(+104) | 2718<sub>(+118) | 2831<sub>(+212) |  |
| 1.27.0timehotfix | 2026-05-28 | 2294 | 2600 | 2619 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.28.1 | 2026-10-25 | 2427<sub>(+37) | 2792<sub>(+30) | 2855<sub>(-7) |  |
| 1.28.0 | 2026-09-21 | 2390<sub>(+71) | 2762<sub>(+269) | 2862<sub>(+242) |  |
| 1.27.0timehotfix | 2026-05-28 | 2319 | 2493 | 2620 |  |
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

Generated: 2026-12-07 05:44:29

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.27.0timehotfix", "1.28.0", "1.28.1"]
  y-axis "Elo Rating" 2200 --> 2900
  line "E1: STC (8.0+0.08s)" [2294, 2398, 2381]
  line "E1: LTC (60.0+0.60s)" [2600, 2718, 2751]
  line "E1: VLTC (2m24s+1.12s)" [2619, 2831, 2842]
  line "P1: STC (8.0+0.08s)" [2319, 2390, 2427]
  line "P1: LTC (60.0+0.60s)" [2493, 2762, 2792]
  line "P1: VLTC (2m24s+1.12s)" [2620, 2862, 2855]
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
| 1.28.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2855 | 36 | 238 | 49% | 2862 | 42% |
|  |  | E1 | 2842 | 30 | 344 | 50% | 2846 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2792 | 35 | 276 | 47% | 2826 | 30% |
|  |  | E1 | 2751 | 30 | 370 | 48% | 2770 | 32% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2427 | 40 | 216 | 48% | 2449 | 25% |
|  |  | E1 | 2381 | 31 | 368 | 52% | 2369 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.28.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2865 | 41 | 188 | 54% | 2824 | 37% |
|  |  | P1 | 2862 | 41 | 180 | 48% | 2882 | 43% |
|  |  | E1 | 2831 | 30 | 370 | 53% | 2805 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2789 | 34 | 280 | 56% | 2738 | 38% |
|  |  | P1 | 2762 | 36 | 254 | 54% | 2701 | 35% |
|  |  | E1 | 2718 | 34 | 268 | 49% | 2728 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2438 | 39 | 234 | 49% | 2452 | 23% |
|  |  | P1 | 2390 | 39 | 244 | 46% | 2437 | 23% |
|  |  | E1 | 2398 | 40 | 232 | 50% | 2403 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.27.0timehotfix | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2619 | 36 | 248 | 47% | 2650 | 33% |
|  |  | T1 | 2627 | 28 | 408 | 48% | 2642 | 32% |
|  |  | P1 | 2620 | 33 | 296 | 44% | 2687 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2600 | 37 | 252 | 53% | 2534 | 31% |
|  |  | T1 | 2601 | 28 | 434 | 51% | 2593 | 29% |
|  |  | P1 | 2493 | 42 | 206 | 53% | 2471 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2368 | 28 | 448 | 49% | 2381 | 22% |
|  |  | P1 | 2319 | 44 | 192 | 45% | 2384 | 24% |
|  |  | E1 | 2294 | 39 | 236 | 49% | 2300 | 20% |