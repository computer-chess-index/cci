# Engine: Gilipol

Author: José Carlos Martínez Galán

Home: https://github.com/Lacovipo/Gilipol

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.20 | 2026-11-23 | 2670<sub>(+123) | 3035<sub>(+130) | 3136<sub>(+116) |  |
| 2.00 | 2026-06-06 | 2547<sub>(+94) | 2905<sub>(+69) | 3020<sub>(+76) |  |
| 1.00netbin | 2026-04-13 | 2453 | 2836 | 2944 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.20 | 2026-11-23 | 2701<sub>(+77) | 3074<sub>(+117) | 3200<sub>(+145) |  |
| 2.00 | 2026-06-06 | 2624<sub>(+180) | 2957<sub>(+75) | 3055<sub>(+159) |  |
| 1.00netbin | 2026-04-13 | 2444 | 2882 | 2896 |  |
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

Generated: 2026-12-07 06:23:23

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.00netbin", "2.00", "3.20"]
  y-axis "Elo Rating" 2400 --> 3200
  line "E1: STC (8.0+0.08s)" [2453, 2547, 2670]
  line "E1: LTC (60.0+0.60s)" [2836, 2905, 3035]
  line "E1: VLTC (2m24s+1.12s)" [2944, 3020, 3136]
  line "P1: STC (8.0+0.08s)" [2444, 2624, 2701]
  line "P1: LTC (60.0+0.60s)" [2882, 2957, 3074]
  line "P1: VLTC (2m24s+1.12s)" [2896, 3055, 3200]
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
| 3.20 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3136 | 29 | 324 | 52% | 3119 | 55% |
|  |  | P1 | 3200 | 51 | 108 | 51% | 3187 | 51% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3074 | 31 | 300 | 47% | 3092 | 53% |
|  |  | E1 | 3035 | 30 | 304 | 51% | 3027 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2701 | 47 | 136 | 51% | 2687 | 40% |
|  |  | E1 | 2670 | 32 | 308 | 52% | 2650 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.00 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3117 | 24 | 488 | 53% | 3092 | 54% |
|  |  | P1 | 3055 | 32 | 280 | 49% | 3044 | 54% |
|  |  | E1 | 3020 | 26 | 432 | 52% | 3005 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3006 | 26 | 432 | 52% | 2985 | 46% |
|  |  | P1 | 2957 | 30 | 334 | 52% | 2936 | 46% |
|  |  | E1 | 2905 | 25 | 482 | 53% | 2881 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2666 | 27 | 436 | 51% | 2655 | 33% |
|  |  | P1 | 2624 | 31 | 334 | 49% | 2628 | 39% |
|  |  | E1 | 2547 | 26 | 488 | 48% | 2569 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.00netbin | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2896 | 68 | 72 | 47% | 2924 | 33% |
|  |  | E1 | 2944 | 55 | 100 | 50% | 2939 | 44% |
|  |  | T1 | 3013 | 28 | 426 | 57% | 2795 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2836 | 58 | 104 | 52% | 2778 | 33% |
|  |  | T1 | 2871 | 25 | 546 | 59% | 2695 | 39% |
|  |  | P1 | 2882 | 62 | 104 | 67% | 2570 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2453 | 57 | 108 | 47% | 2525 | 29% |
|  |  | T1 | 2550 | 28 | 470 | 55% | 2388 | 28% |
|  |  | P1 | 2444 | 62 | 92 | 54% | 2404 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.00 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 471 | 58 | 176 | 24% | 1060 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 460 | 59 | 148 | 27% | 952 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 400 | 56 | 132 | 34% | 740 | 40% |