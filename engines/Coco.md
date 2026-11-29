# Engine: Coco

Author: 

Home: https://github.com/NotKaede-11/Coco-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-11-25 | 2979<sub>(+773) | 3339<sub>(+659) | 3417<sub>(+593) |  |
| 1.5.1 | 2026-09-27 | 2206<sub>(-12) | 2680<sub>(-21) | 2824<sub>(+11) |  |
| 1.5.0 | 2026-09-14 | 2218 | 2701 | 2813 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-11-25 | 2982<sub>(+702) | 3379<sub>(+709) | 3368<sub>(+575) |  |
| 1.5.1 | 2026-09-27 | 2280<sub>(+23) | 2670<sub>(-3) | 2793<sub>(-18) |  |
| 1.5.0 | 2026-09-14 | 2257 | 2673 | 2811 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.1 | 2026-09-27 | 2384<sub>(+19) | 2697<sub>(-31) | 2811<sub>(-21) |  |
| 1.5.0 | 2026-09-14 | 2365 | 2728 | 2832 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Coco+<version>&body=###%20Engine%20name%0ACoco%0A%0A###%20Version%0A1.5.1" target="_blank">Submit new version</a>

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

Generated: 2026-11-29 05:37:37

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.5.0", "1.5.1", "2.0.0"]
  y-axis "Elo Rating" 2200 --> 3500
  line "E1: STC (8.0+0.08s)" [2218, 2206, 2979]
  line "E1: LTC (60.0+0.60s)" [2701, 2680, 3339]
  line "E1: VLTC (2m24s+1.12s)" [2813, 2824, 3417]
  line "P1: STC (8.0+0.08s)" [2257, 2280, 2982]
  line "P1: LTC (60.0+0.60s)" [2673, 2670, 3379]
  line "P1: VLTC (2m24s+1.12s)" [2811, 2793, 3368]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.5.0", "1.5.1"]
  y-axis "Elo Rating" 2300 --> 2900
  line "T1: STC (8.0+0.08s)" [2365, 2384]
  line "T1: LTC (60.0+0.60s)" [2728, 2697]
  line "T1: VLTC (2m24s+1.12s)" [2832, 2811]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3368 | 30 | 272 | 56% | 3318 | 76% |
|  |  | E1 | 3417 | 35 | 212 | 51% | 3393 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3379 | 53 | 92 | 56% | 3313 | 73% |
|  |  | E1 | 3339 | 30 | 296 | 57% | 3271 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2982 | 48 | 140 | 60% | 2867 | 45% |
|  |  | E1 | 2979 | 31 | 326 | 57% | 2904 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2793 | 32 | 330 | 45% | 2815 | 32% |
|  |  | E1 | 2824 | 29 | 394 | 48% | 2850 | 34% |
|  |  | T1 | 2811 | 41 | 190 | 49% | 2816 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2670 | 35 | 272 | 49% | 2689 | 29% |
|  |  | E1 | 2680 | 32 | 316 | 52% | 2662 | 32% |
|  |  | T1 | 2697 | 41 | 194 | 50% | 2699 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2206 | 30 | 408 | 50% | 2206 | 19% |
|  |  | T1 | 2384 | 36 | 280 | 45% | 2435 | 24% |
|  |  | P1 | 2280 | 35 | 296 | 54% | 2244 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2813 | 30 | 378 | 46% | 2853 | 31% |
|  |  | T1 | 2832 | 37 | 238 | 50% | 2824 | 30% |
|  |  | P1 | 2811 | 38 | 212 | 47% | 2844 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2728 | 35 | 260 | 50% | 2726 | 33% |
|  |  | P1 | 2673 | 35 | 276 | 47% | 2709 | 27% |
|  |  | E1 | 2701 | 32 | 332 | 47% | 2726 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2365 | 35 | 280 | 50% | 2361 | 25% |
|  |  | P1 | 2257 | 37 | 274 | 46% | 2300 | 18% |
|  |  | E1 | 2218 | 32 | 356 | 42% | 2325 | 21% |