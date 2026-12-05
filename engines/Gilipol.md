# Engine: Gilipol

Author: José Carlos Martínez Galán

Home: https://github.com/Lacovipo/Gilipol

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.20 | 2026-11-23 | 2662<sub>(+115) | 3029<sub>(+124) | 3127<sub>(+106) |  |
| 2.00 | 2026-06-06 | 2547<sub>(+94) | 2905<sub>(+69) | 3021<sub>(+77) |  |
| 1.00netbin | 2026-04-13 | 2453 | 2836 | 2944 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.20 | 2026-11-23 | 2700<sub>(+77) | 3073<sub>(+125) | 3197<sub>(+146) |  |
| 2.00 | 2026-06-06 | 2623<sub>(+181) | 2948<sub>(+68) | 3051<sub>(+158) |  |
| 1.00netbin | 2026-04-13 | 2442 | 2880 | 2893 |  |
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

Generated: 2026-12-05 08:16:20

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.00netbin", "2.00", "3.20"]
  y-axis "Elo Rating" 2400 --> 3200
  line "E1: STC (8.0+0.08s)" [2453, 2547, 2662]
  line "E1: LTC (60.0+0.60s)" [2836, 2905, 3029]
  line "E1: VLTC (2m24s+1.12s)" [2944, 3021, 3127]
  line "P1: STC (8.0+0.08s)" [2442, 2623, 2700]
  line "P1: LTC (60.0+0.60s)" [2880, 2948, 3073]
  line "P1: VLTC (2m24s+1.12s)" [2893, 3051, 3197]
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
| 3.20 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3197 | 51 | 108 | 51% | 3185 | 51% |
|  |  | E1 | 3127 | 31 | 284 | 52% | 3114 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3073 | 32 | 276 | 47% | 3089 | 53% |
|  |  | E1 | 3029 | 31 | 288 | 50% | 3025 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2700 | 48 | 132 | 52% | 2684 | 41% |
|  |  | E1 | 2662 | 33 | 296 | 51% | 2647 | 35% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.00 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3117 | 24 | 488 | 53% | 3092 | 54% |
|  |  | P1 | 3051 | 32 | 280 | 49% | 3040 | 54% |
|  |  | E1 | 3021 | 26 | 428 | 52% | 3004 | 48% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2948 | 30 | 326 | 52% | 2932 | 47% |
|  |  | E1 | 2905 | 25 | 474 | 53% | 2880 | 44% |
|  |  | T1 | 3006 | 26 | 432 | 52% | 2985 | 46% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2623 | 31 | 334 | 49% | 2626 | 39% |
|  |  | E1 | 2547 | 26 | 488 | 48% | 2569 | 32% |
|  |  | T1 | 2666 | 27 | 436 | 51% | 2655 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.00netbin | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2944 | 55 | 100 | 50% | 2939 | 44% |
|  |  | T1 | 3013 | 28 | 426 | 57% | 2795 | 41% |
|  |  | P1 | 2893 | 68 | 72 | 47% | 2921 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2871 | 25 | 546 | 59% | 2695 | 39% |
|  |  | P1 | 2880 | 62 | 104 | 67% | 2569 | 31% |
|  |  | E1 | 2836 | 58 | 104 | 52% | 2778 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2550 | 28 | 470 | 55% | 2388 | 28% |
|  |  | P1 | 2442 | 62 | 92 | 54% | 2403 | 25% |
|  |  | E1 | 2453 | 57 | 108 | 47% | 2523 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.00 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 471 | 58 | 176 | 24% | 1060 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 460 | 59 | 148 | 27% | 952 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 400 | 56 | 132 | 34% | 740 | 40% |