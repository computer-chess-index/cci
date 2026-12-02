# Engine: Aurora

Author: Winston Cai

Home: https://github.com/kjljixx/Aurora-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.28.1 | 2026-10-25 | 2414<sub>(-30) | 2797<sub>(+32) | 2888<sub>(+11) |  |
| 1.28.0 | 2026-09-21 | 2444<sub>(+104) | 2765<sub>(+118) | 2877<sub>(+211) |  |
| 1.27.0timehotfix | 2026-05-28 | 2340 | 2647 | 2666 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.28.1 | 2026-10-25 | 2417<sub>(+34) | 2784<sub>(+31) | 2846<sub>(-9) |  |
| 1.28.0 | 2026-09-21 | 2383<sub>(+70) | 2753<sub>(+269) | 2855<sub>(+243) |  |
| 1.27.0timehotfix | 2026-05-28 | 2313 | 2484 | 2612 |  |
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

Generated: 2026-12-02 05:36:17

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.27.0timehotfix", "1.28.0", "1.28.1"]
  y-axis "Elo Rating" 2300 --> 2900
  line "E1: STC (8.0+0.08s)" [2340, 2444, 2414]
  line "E1: LTC (60.0+0.60s)" [2647, 2765, 2797]
  line "E1: VLTC (2m24s+1.12s)" [2666, 2877, 2888]
  line "P1: STC (8.0+0.08s)" [2313, 2383, 2417]
  line "P1: LTC (60.0+0.60s)" [2484, 2753, 2784]
  line "P1: VLTC (2m24s+1.12s)" [2612, 2855, 2846]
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
| 1.28.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2846 | 36 | 238 | 49% | 2853 | 42% |
|  |  | E1 | 2888 | 31 | 324 | 50% | 2892 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2784 | 35 | 276 | 47% | 2816 | 30% |
|  |  | E1 | 2797 | 30 | 366 | 48% | 2817 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2417 | 41 | 204 | 48% | 2441 | 25% |
|  |  | E1 | 2414 | 33 | 312 | 51% | 2410 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.28.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2865 | 41 | 188 | 54% | 2824 | 37% |
|  |  | P1 | 2855 | 41 | 172 | 48% | 2874 | 43% |
|  |  | E1 | 2877 | 30 | 366 | 53% | 2853 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2789 | 34 | 280 | 56% | 2738 | 38% |
|  |  | P1 | 2753 | 36 | 250 | 54% | 2692 | 36% |
|  |  | E1 | 2765 | 34 | 268 | 49% | 2774 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2438 | 39 | 234 | 49% | 2452 | 23% |
|  |  | P1 | 2383 | 41 | 220 | 46% | 2433 | 22% |
|  |  | E1 | 2444 | 40 | 232 | 50% | 2449 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.27.0timehotfix | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2627 | 28 | 408 | 48% | 2642 | 32% |
|  |  | P1 | 2612 | 33 | 296 | 44% | 2677 | 36% |
|  |  | E1 | 2666 | 36 | 248 | 47% | 2699 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2601 | 28 | 434 | 51% | 2593 | 29% |
|  |  | P1 | 2484 | 42 | 206 | 53% | 2461 | 24% |
|  |  | E1 | 2647 | 37 | 252 | 53% | 2581 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2313 | 44 | 192 | 45% | 2376 | 24% |
|  |  | E1 | 2340 | 39 | 236 | 49% | 2348 | 20% |
|  |  | T1 | 2368 | 28 | 448 | 49% | 2381 | 22% |