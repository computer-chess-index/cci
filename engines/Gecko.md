# Engine: Gecko

Author: Bingwen Yang

Home: https://github.com/sgtqwq/Gecko

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.40 | 2026-06-11 | 2547<sub>(+1) | 2928<sub>(+46) | 2979<sub>(+5) |  |
| 0.35 | 2026-05-13 | 2546 | 2882 | 2974 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.40 | 2026-06-11 | 2626<sub>(+23) | 2944<sub>(+55) | 3050<sub>(+56) |  |
| 0.35 | 2026-05-13 | 2603 | 2889 | 2994 |  |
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

Generated: 2026-12-07 06:22:31

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.35", "0.40"]
  y-axis "Elo Rating" 2500 --> 3100
  line "E1: STC (8.0+0.08s)" [2546, 2547]
  line "E1: LTC (60.0+0.60s)" [2882, 2928]
  line "E1: VLTC (2m24s+1.12s)" [2974, 2979]
  line "P1: STC (8.0+0.08s)" [2603, 2626]
  line "P1: LTC (60.0+0.60s)" [2889, 2944]
  line "P1: VLTC (2m24s+1.12s)" [2994, 3050]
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
| 0.40 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3058 | 27 | 394 | 52% | 3043 | 44% |
|  |  | P1 | 3050 | 31 | 328 | 49% | 3052 | 43% |
|  |  | E1 | 2979 | 26 | 486 | 50% | 2946 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2988 | 27 | 422 | 49% | 2994 | 41% |
|  |  | P1 | 2944 | 27 | 438 | 47% | 2961 | 38% |
|  |  | E1 | 2928 | 24 | 562 | 52% | 2884 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2676 | 26 | 484 | 49% | 2685 | 35% |
|  |  | P1 | 2626 | 30 | 388 | 47% | 2660 | 27% |
|  |  | E1 | 2547 | 27 | 482 | 46% | 2583 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.35 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3036 | 28 | 388 | 51% | 3027 | 45% |
|  |  | P1 | 2994 | 54 | 114 | 50% | 2985 | 36% |
|  |  | E1 | 2974 | 42 | 176 | 47% | 2990 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2955 | 30 | 324 | 49% | 2965 | 49% |
|  |  | P1 | 2889 | 48 | 128 | 51% | 2886 | 45% |
|  |  | E1 | 2882 | 40 | 206 | 49% | 2890 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2619 | 31 | 340 | 50% | 2620 | 31% |
|  |  | P1 | 2603 | 47 | 148 | 46% | 2653 | 33% |
|  |  | E1 | 2546 | 44 | 180 | 55% | 2466 | 25% |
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