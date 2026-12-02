# Engine: Gilipol

Author: José Carlos Martínez Galán

Home: https://github.com/Lacovipo/Gilipol

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.20 | 2026-11-23 | 2716<sub>(+120) | 3085<sub>(+131) | 3187<sub>(+117) |  |
| 2.00 | 2026-06-06 | 2596<sub>(+96) | 2954<sub>(+70) | 3070<sub>(+78) |  |
| 1.00netbin | 2026-04-13 | 2500 | 2884 | 2992 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.20 | 2026-11-23 | 2700<sub>(+89) | 3073<sub>(+129) | 3193<sub>(+147) |  |
| 2.00 | 2026-06-06 | 2611<sub>(+176) | 2944<sub>(+68) | 3046<sub>(+160) |  |
| 1.00netbin | 2026-04-13 | 2435 | 2876 | 2886 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.00 | 2026-06-06 | 2666<sub>(+116) | 3006<sub>(+135) | 3117<sub>(+104) |  |
| 1.00netbin | 2026-04-13 | 2550<sub>(+2150) | 2871<sub>(+2411) | 3013<sub>(+2542) |  |
| 1.00 | 2026-04-12 | 400 | 460 | 471 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Gilipol+<version>&body=###%20Engine%20name%0AGilipol%0A%0A###%20Version%0A2.00" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:38:58

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.00netbin", "2.00", "3.20"]
  y-axis "Elo Rating" 2400 --> 3200
  line "E1: STC (8.0+0.08s)" [2500, 2596, 2716]
  line "E1: LTC (60.0+0.60s)" [2884, 2954, 3085]
  line "E1: VLTC (2m24s+1.12s)" [2992, 3070, 3187]
  line "P1: STC (8.0+0.08s)" [2435, 2611, 2700]
  line "P1: LTC (60.0+0.60s)" [2876, 2944, 3073]
  line "P1: VLTC (2m24s+1.12s)" [2886, 3046, 3193]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.00", "1.00netbin", "2.00"]
  y-axis "Elo Rating" 400 --> 3200
  line "T1: STC (8.0+0.08s)" [400, 2550, 2666]
  line "T1: LTC (60.0+0.60s)" [460, 2871, 3006]
  line "T1: VLTC (2m24s+1.12s)" [471, 3013, 3117]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.20 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3187 | 34 | 240 | 53% | 3163 | 58% |
|  |  | P1 | 3193 | 51 | 108 | 51% | 3179 | 51% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3073 | 34 | 244 | 48% | 3089 | 54% |
|  |  | E1 | 3085 | 32 | 268 | 51% | 3074 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2700 | 49 | 124 | 52% | 2676 | 42% |
|  |  | E1 | 2716 | 33 | 280 | 52% | 2696 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.00 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3117 | 24 | 488 | 53% | 3092 | 54% |
|  |  | P1 | 3046 | 32 | 280 | 49% | 3033 | 54% |
|  |  | E1 | 3070 | 27 | 416 | 52% | 3052 | 48% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3006 | 26 | 432 | 52% | 2985 | 46% |
|  |  | P1 | 2944 | 30 | 322 | 52% | 2924 | 47% |
|  |  | E1 | 2954 | 25 | 470 | 53% | 2927 | 44% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2666 | 27 | 436 | 51% | 2655 | 33% |
|  |  | P1 | 2611 | 31 | 330 | 48% | 2618 | 39% |
|  |  | E1 | 2596 | 26 | 488 | 48% | 2616 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.00netbin | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2886 | 68 | 72 | 47% | 2915 | 33% |
|  |  | E1 | 2992 | 55 | 100 | 50% | 2986 | 44% |
|  |  | T1 | 3013 | 28 | 426 | 57% | 2795 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2884 | 58 | 104 | 52% | 2827 | 33% |
|  |  | T1 | 2871 | 25 | 546 | 59% | 2695 | 39% |
|  |  | P1 | 2876 | 62 | 104 | 67% | 2565 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2500 | 57 | 108 | 47% | 2570 | 29% |
|  |  | T1 | 2550 | 28 | 470 | 55% | 2388 | 28% |
|  |  | P1 | 2435 | 62 | 92 | 54% | 2396 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.00 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 471 | 58 | 176 | 24% | 1060 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 460 | 59 | 148 | 27% | 952 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 400 | 56 | 132 | 34% | 740 | 40% |