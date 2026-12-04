# Engine: Gilipol

Author: José Carlos Martínez Galán

Home: https://github.com/Lacovipo/Gilipol

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.20 | 2026-11-23 | 2708<sub>(+115) | 3078<sub>(+127) | 3181<sub>(+114) |  |
| 2.00 | 2026-06-06 | 2593<sub>(+94) | 2951<sub>(+69) | 3067<sub>(+77) |  |
| 1.00netbin | 2026-04-13 | 2499 | 2882 | 2990 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.20 | 2026-11-23 | 2696<sub>(+81) | 3067<sub>(+119) | 3194<sub>(+146) |  |
| 2.00 | 2026-06-06 | 2615<sub>(+176) | 2948<sub>(+71) | 3048<sub>(+158) |  |
| 1.00netbin | 2026-04-13 | 2439 | 2877 | 2890 |  |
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

Generated: 2026-12-04 05:38:59

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.00netbin", "2.00", "3.20"]
  y-axis "Elo Rating" 2400 --> 3200
  line "E1: STC (8.0+0.08s)" [2499, 2593, 2708]
  line "E1: LTC (60.0+0.60s)" [2882, 2951, 3078]
  line "E1: VLTC (2m24s+1.12s)" [2990, 3067, 3181]
  line "P1: STC (8.0+0.08s)" [2439, 2615, 2696]
  line "P1: LTC (60.0+0.60s)" [2877, 2948, 3067]
  line "P1: VLTC (2m24s+1.12s)" [2890, 3048, 3194]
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
| 3.20 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3194 | 51 | 108 | 51% | 3181 | 51% |
|  |  | E1 | 3181 | 32 | 272 | 53% | 3160 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3078 | 31 | 280 | 50% | 3071 | 56% |
|  |  | P1 | 3067 | 32 | 268 | 47% | 3089 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2708 | 33 | 288 | 51% | 2693 | 36% |
|  |  | P1 | 2696 | 48 | 132 | 52% | 2681 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.00 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3117 | 24 | 488 | 53% | 3092 | 54% |
|  |  | P1 | 3048 | 32 | 280 | 49% | 3036 | 54% |
|  |  | E1 | 3067 | 26 | 428 | 52% | 3050 | 48% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3006 | 26 | 432 | 52% | 2985 | 46% |
|  |  | P1 | 2948 | 30 | 322 | 52% | 2928 | 47% |
|  |  | E1 | 2951 | 25 | 470 | 53% | 2925 | 44% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2666 | 27 | 436 | 51% | 2655 | 33% |
|  |  | P1 | 2615 | 31 | 330 | 48% | 2623 | 39% |
|  |  | E1 | 2593 | 26 | 488 | 48% | 2615 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.00netbin | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3013 | 28 | 426 | 57% | 2795 | 41% |
|  |  | P1 | 2890 | 68 | 72 | 47% | 2919 | 33% |
|  |  | E1 | 2990 | 55 | 100 | 50% | 2985 | 44% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2877 | 62 | 104 | 67% | 2565 | 31% |
|  |  | E1 | 2882 | 58 | 104 | 52% | 2824 | 33% |
|  |  | T1 | 2871 | 25 | 546 | 59% | 2695 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2439 | 62 | 92 | 54% | 2400 | 25% |
|  |  | E1 | 2499 | 57 | 108 | 47% | 2569 | 29% |
|  |  | T1 | 2550 | 28 | 470 | 55% | 2388 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.00 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 471 | 58 | 176 | 24% | 1060 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 460 | 59 | 148 | 27% | 952 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 400 | 56 | 132 | 34% | 740 | 40% |