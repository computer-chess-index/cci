# Engine: Gilipol

Author: José Carlos Martínez Galán

Home: https://github.com/Lacovipo/Gilipol

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.20 | 2026-11-23 | 2716<sub>(+120) | 3086<sub>(+134) | 3191<sub>(+122) |  |
| 2.00 | 2026-06-06 | 2596<sub>(+96) | 2952<sub>(+67) | 3069<sub>(+77) |  |
| 1.00netbin | 2026-04-13 | 2500 | 2885 | 2992 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.20 | 2026-11-23 | 2703<sub>(+85) | 3075<sub>(+125) | 3197<sub>(+146) |  |
| 2.00 | 2026-06-06 | 2618<sub>(+180) | 2950<sub>(+70) | 3051<sub>(+159) |  |
| 1.00netbin | 2026-04-13 | 2438 | 2880 | 2892 |  |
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

Generated: 2026-11-30 05:38:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.00netbin", "2.00", "3.20"]
  y-axis "Elo Rating" 2400 --> 3200
  line "E1: STC (8.0+0.08s)" [2500, 2596, 2716]
  line "E1: LTC (60.0+0.60s)" [2885, 2952, 3086]
  line "E1: VLTC (2m24s+1.12s)" [2992, 3069, 3191]
  line "P1: STC (8.0+0.08s)" [2438, 2618, 2703]
  line "P1: LTC (60.0+0.60s)" [2880, 2950, 3075]
  line "P1: VLTC (2m24s+1.12s)" [2892, 3051, 3197]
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
| 3.20 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3191 | 34 | 232 | 54% | 3162 | 59% |
|  |  | P1 | 3197 | 51 | 108 | 51% | 3183 | 51% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3086 | 33 | 256 | 51% | 3073 | 55% |
|  |  | P1 | 3075 | 34 | 236 | 47% | 3094 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2716 | 35 | 260 | 52% | 2695 | 36% |
|  |  | P1 | 2703 | 52 | 112 | 52% | 2680 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.00 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3117 | 24 | 488 | 53% | 3092 | 54% |
|  |  | P1 | 3051 | 32 | 280 | 49% | 3040 | 54% |
|  |  | E1 | 3069 | 27 | 408 | 52% | 3052 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3006 | 26 | 432 | 52% | 2985 | 46% |
|  |  | P1 | 2950 | 31 | 310 | 52% | 2930 | 47% |
|  |  | E1 | 2952 | 26 | 462 | 53% | 2927 | 44% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2666 | 27 | 436 | 51% | 2655 | 33% |
|  |  | P1 | 2618 | 31 | 326 | 49% | 2624 | 38% |
|  |  | E1 | 2596 | 26 | 488 | 48% | 2618 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.00netbin | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2892 | 68 | 72 | 47% | 2919 | 33% |
|  |  | E1 | 2992 | 55 | 100 | 50% | 2988 | 44% |
|  |  | T1 | 3013 | 28 | 426 | 57% | 2795 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2880 | 62 | 104 | 67% | 2569 | 31% |
|  |  | E1 | 2885 | 58 | 104 | 52% | 2828 | 33% |
|  |  | T1 | 2871 | 25 | 546 | 59% | 2695 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2438 | 62 | 92 | 54% | 2399 | 25% |
|  |  | E1 | 2500 | 57 | 108 | 47% | 2570 | 29% |
|  |  | T1 | 2550 | 28 | 470 | 55% | 2388 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.00 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 471 | 58 | 176 | 24% | 1060 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 460 | 59 | 148 | 27% | 952 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 400 | 56 | 132 | 34% | 740 | 40% |