# Engine: 4kc

Author: Gediminas Masaitis

Home: https://github.com/GediminasMasaitis/4k-dot-c

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 10.0 | 2026-11-29 | 2576<sub>(+80) | 2969<sub>(+89) | 3038<sub>(+69) |  |
| 9.0 | 2026-06-06 | 2496<sub>(+9) | 2880<sub>(+15) | 2969<sub>(+34) |  |
| 8.0 | 2026-03-10 | 2487 | 2865 | 2935 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 10.0 | 2026-11-29 | 2633<sub>(+152) | 2984<sub>(+148) | 3060<sub>(+125) |  |
| 9.0 | 2026-06-06 | 2481<sub>(+17) | 2836<sub>(+32) | 2935<sub>(+45) |  |
| 8.0 | 2026-03-10 | 2464 | 2804 | 2890 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 9.0 | 2026-06-06 | 2549<sub>(-46) | 2870<sub>(+47) | 2970<sub>(+18) |  |
| 8.0 | 2026-03-10 | 2595<sub>(+107) | 2823<sub>(+27) | 2952<sub>(+85) |  |
| 5.0 | 2025-10-30 | 2488 | 2796 | 2867 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+4kc+<version>&body=###%20Engine%20name%0A4kc%0A%0A###%20Version%0A9.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:35:08

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["8.0", "9.0", "10.0"]
  y-axis "Elo Rating" 2400 --> 3100
  line "E1: STC (8.0+0.08s)" [2487, 2496, 2576]
  line "E1: LTC (60.0+0.60s)" [2865, 2880, 2969]
  line "E1: VLTC (2m24s+1.12s)" [2935, 2969, 3038]
  line "P1: STC (8.0+0.08s)" [2464, 2481, 2633]
  line "P1: LTC (60.0+0.60s)" [2804, 2836, 2984]
  line "P1: VLTC (2m24s+1.12s)" [2890, 2935, 3060]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["5.0", "8.0", "9.0"]
  y-axis "Elo Rating" 2400 --> 3000
  line "T1: STC (8.0+0.08s)" [2488, 2595, 2549]
  line "T1: LTC (60.0+0.60s)" [2796, 2823, 2870]
  line "T1: VLTC (2m24s+1.12s)" [2867, 2952, 2970]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 10.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3060 | 55 | 100 | 54% | 3027 | 38% |
|  |  | E1 | 3038 | 37 | 204 | 49% | 3043 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2984 | 50 | 118 | 53% | 2963 | 47% |
|  |  | E1 | 2969 | 31 | 314 | 52% | 2950 | 44% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2633 | 39 | 210 | 51% | 2623 | 34% |
|  |  | E1 | 2576 | 38 | 228 | 52% | 2561 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 9.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2970 | 27 | 436 | 49% | 2984 | 40% |
|  |  | P1 | 2935 | 30 | 348 | 47% | 2954 | 37% |
|  |  | E1 | 2969 | 26 | 470 | 50% | 2959 | 37% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2870 | 26 | 450 | 51% | 2858 | 42% |
|  |  | P1 | 2836 | 28 | 432 | 48% | 2827 | 31% |
|  |  | E1 | 2880 | 27 | 464 | 53% | 2823 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2549 | 24 | 562 | 51% | 2545 | 33% |
|  |  | P1 | 2481 | 34 | 290 | 49% | 2477 | 32% |
|  |  | E1 | 2496 | 29 | 420 | 44% | 2570 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 8.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2952 | 28 | 402 | 52% | 2931 | 39% |
|  |  | P1 | 2890 | 70 | 70 | 57% | 2804 | 31% |
|  |  | E1 | 2935 | 45 | 158 | 53% | 2911 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2823 | 29 | 374 | 51% | 2813 | 40% |
|  |  | P1 | 2804 | 60 | 100 | 60% | 2665 | 32% |
|  |  | E1 | 2865 | 44 | 172 | 52% | 2826 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2464 | 59 | 104 | 54% | 2385 | 27% |
|  |  | E1 | 2487 | 51 | 140 | 49% | 2480 | 26% |
|  |  | T1 | 2595 | 27 | 456 | 50% | 2588 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2867 | 32 | 296 | 49% | 2880 | 39% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2796 | 31 | 324 | 48% | 2811 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2488 | 30 | 396 | 51% | 2483 | 25% |