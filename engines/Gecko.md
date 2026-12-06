# Engine: Gecko

Author: Bingwen Yang

Home: https://github.com/sgtqwq/Gecko

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.40 | 2026-06-11 | 2546<sub>(+1) | 2928<sub>(+48) | 2977<sub>(+4) |  |
| 0.35 | 2026-05-13 | 2545 | 2880 | 2973 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.40 | 2026-06-11 | 2618<sub>(+23) | 2936<sub>(+59) | 3040<sub>(+54) |  |
| 0.35 | 2026-05-13 | 2595 | 2877 | 2986 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.40 | 2026-06-11 | 2676<sub>(+57) | 2988<sub>(+33) | 3058<sub>(+22) |  |
| 0.35 | 2026-05-13 | 2619<sub>(+112) | 2955<sub>(+71) | 3036<sub>(+101) |  |
| 0.30 | 2026-05-01 | 2507<sub>(+18) | 2884<sub>(+121) | 2935<sub>(+93) |  |
| 0.25.1 | 2026-04-12 | 2489<sub>(+89) | 2763<sub>(+97) | 2842<sub>(+116) |  |
| 0.25 | 2026-04-06 | 2400<sub>(+517) | 2666<sub>(+595) | 2726<sub>(+565) |  |
| 0.08 | 2026-02-05 | 1883 | 2071 | 2161 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Gecko+<version>&body=###%20Engine%20name%0AGecko%0A%0A###%20Version%0A0.40" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 08:54:45

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.35", "0.40"]
  y-axis "Elo Rating" 2500 --> 3100
  line "E1: STC (8.0+0.08s)" [2545, 2546]
  line "E1: LTC (60.0+0.60s)" [2880, 2928]
  line "E1: VLTC (2m24s+1.12s)" [2973, 2977]
  line "P1: STC (8.0+0.08s)" [2595, 2618]
  line "P1: LTC (60.0+0.60s)" [2877, 2936]
  line "P1: VLTC (2m24s+1.12s)" [2986, 3040]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.08", "0.25", "0.25.1", "0.30", "0.35", "0.40"]
  y-axis "Elo Rating" 1800 --> 3100
  line "T1: STC (8.0+0.08s)" [1883, 2400, 2489, 2507, 2619, 2676]
  line "T1: LTC (60.0+0.60s)" [2071, 2666, 2763, 2884, 2955, 2988]
  line "T1: VLTC (2m24s+1.12s)" [2161, 2726, 2842, 2935, 3036, 3058]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.40 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3040 | 31 | 328 | 49% | 3043 | 43% |
|  |  | E1 | 2977 | 26 | 482 | 50% | 2943 | 40% |
|  |  | T1 | 3058 | 27 | 394 | 52% | 3043 | 44% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2936 | 27 | 434 | 47% | 2952 | 37% |
|  |  | E1 | 2928 | 24 | 558 | 52% | 2881 | 36% |
|  |  | T1 | 2988 | 27 | 422 | 49% | 2994 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2618 | 30 | 388 | 47% | 2651 | 27% |
|  |  | E1 | 2546 | 27 | 482 | 46% | 2581 | 23% |
|  |  | T1 | 2676 | 26 | 484 | 49% | 2685 | 35% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.35 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3036 | 28 | 388 | 51% | 3027 | 45% |
|  |  | P1 | 2986 | 54 | 114 | 50% | 2977 | 36% |
|  |  | E1 | 2973 | 42 | 176 | 47% | 2989 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2955 | 30 | 324 | 49% | 2965 | 49% |
|  |  | P1 | 2877 | 50 | 120 | 50% | 2877 | 46% |
|  |  | E1 | 2880 | 40 | 206 | 49% | 2888 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2619 | 31 | 340 | 50% | 2620 | 31% |
|  |  | P1 | 2595 | 47 | 148 | 46% | 2645 | 33% |
|  |  | E1 | 2545 | 44 | 180 | 55% | 2465 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.30 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2935 | 32 | 304 | 51% | 2928 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2884 | 30 | 336 | 49% | 2893 | 43% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2507 | 36 | 280 | 50% | 2503 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.25.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2842 | 31 | 328 | 51% | 2836 | 37% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2763 | 32 | 312 | 50% | 2763 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2489 | 31 | 356 | 51% | 2481 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.25 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2726 | 36 | 236 | 55% | 2674 | 45% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2666 | 36 | 228 | 57% | 2603 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2400 | 37 | 236 | 55% | 2354 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.08 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2161 | 28 | 392 | 46% | 2211 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2071 | 29 | 384 | 48% | 2099 | 35% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1883 | 31 | 356 | 48% | 1908 | 31% |