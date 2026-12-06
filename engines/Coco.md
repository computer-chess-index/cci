# Engine: Coco

Author: 

Home: https://github.com/NotKaede-11/Coco-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-11-25 | 2936<sub>(+780) | 3283<sub>(+649) | 3371<sub>(+599) |  |
| 1.5.1 | 2026-09-27 | 2156<sub>(-15) | 2634<sub>(-17) | 2772<sub>(+7) |  |
| 1.5.0 | 2026-09-14 | 2171 | 2651 | 2765 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-11-25 | 2997<sub>(+720) | 3349<sub>(+681) | 3362<sub>(+570) |  |
| 1.5.1 | 2026-09-27 | 2277<sub>(+21) | 2668<sub>(-2) | 2792<sub>(-16) |  |
| 1.5.0 | 2026-09-14 | 2256 | 2670 | 2808 |  |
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

Generated: 2026-12-06 08:36:26

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.5.0", "1.5.1", "2.0.0"]
  y-axis "Elo Rating" 2100 --> 3400
  line "E1: STC (8.0+0.08s)" [2171, 2156, 2936]
  line "E1: LTC (60.0+0.60s)" [2651, 2634, 3283]
  line "E1: VLTC (2m24s+1.12s)" [2765, 2772, 3371]
  line "P1: STC (8.0+0.08s)" [2256, 2277, 2997]
  line "P1: LTC (60.0+0.60s)" [2670, 2668, 3349]
  line "P1: VLTC (2m24s+1.12s)" [2808, 2792, 3362]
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
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3371 | 31 | 272 | 51% | 3349 | 69% |
|  |  | P1 | 3362 | 29 | 284 | 56% | 3317 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3349 | 34 | 220 | 50% | 3337 | 72% |
|  |  | E1 | 3283 | 28 | 348 | 55% | 3231 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2997 | 36 | 224 | 58% | 2912 | 51% |
|  |  | E1 | 2936 | 26 | 458 | 55% | 2882 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2811 | 41 | 190 | 49% | 2816 | 31% |
|  |  | P1 | 2792 | 32 | 330 | 45% | 2815 | 32% |
|  |  | E1 | 2772 | 28 | 414 | 47% | 2800 | 35% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2697 | 41 | 194 | 50% | 2699 | 34% |
|  |  | P1 | 2668 | 35 | 272 | 49% | 2688 | 29% |
|  |  | E1 | 2634 | 31 | 332 | 52% | 2614 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2384 | 36 | 280 | 45% | 2435 | 24% |
|  |  | P1 | 2277 | 35 | 300 | 54% | 2242 | 19% |
|  |  | E1 | 2156 | 30 | 412 | 50% | 2159 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2832 | 37 | 238 | 50% | 2824 | 30% |
|  |  | P1 | 2808 | 38 | 212 | 47% | 2842 | 40% |
|  |  | E1 | 2765 | 30 | 378 | 46% | 2804 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2728 | 35 | 260 | 50% | 2726 | 33% |
|  |  | P1 | 2670 | 35 | 276 | 47% | 2707 | 27% |
|  |  | E1 | 2651 | 32 | 332 | 47% | 2676 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2365 | 35 | 280 | 50% | 2361 | 25% |
|  |  | P1 | 2256 | 37 | 274 | 46% | 2299 | 18% |
|  |  | E1 | 2171 | 32 | 356 | 42% | 2277 | 21% |