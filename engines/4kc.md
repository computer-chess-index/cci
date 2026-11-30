# Engine: 4kc

Author: Gediminas Masaitis

Home: https://github.com/GediminasMasaitis/4k-dot-c

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 10.0 | 2026-11-29 | 2576<sub>(+77) | 2979<sub>(+97) | 3039<sub>(+70) |  |
| 9.0 | 2026-06-06 | 2499<sub>(+7) | 2882<sub>(+13) | 2969<sub>(+31) |  |
| 8.0 | 2026-03-10 | 2492 | 2869 | 2938 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 10.0 | 2026-11-29 | 2628<sub>(+144) | 2986<sub>(+152) | 3065<sub>(+129) |  |
| 9.0 | 2026-06-06 | 2484<sub>(+22) | 2834<sub>(+27) | 2936<sub>(+42) |  |
| 8.0 | 2026-03-10 | 2462 | 2807 | 2894 |  |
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

Generated: 2026-11-30 05:35:10

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["8.0", "9.0", "10.0"]
  y-axis "Elo Rating" 2400 --> 3100
  line "E1: STC (8.0+0.08s)" [2492, 2499, 2576]
  line "E1: LTC (60.0+0.60s)" [2869, 2882, 2979]
  line "E1: VLTC (2m24s+1.12s)" [2938, 2969, 3039]
  line "P1: STC (8.0+0.08s)" [2462, 2484, 2628]
  line "P1: LTC (60.0+0.60s)" [2807, 2834, 2986]
  line "P1: VLTC (2m24s+1.12s)" [2894, 2936, 3065]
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
| 10.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3065 | 55 | 100 | 54% | 3031 | 38% |
|  |  | E1 | 3039 | 44 | 148 | 49% | 3047 | 50% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2986 | 54 | 102 | 53% | 2962 | 45% |
|  |  | E1 | 2979 | 34 | 254 | 54% | 2946 | 44% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2576 | 46 | 152 | 51% | 2568 | 32% |
|  |  | P1 | 2628 | 45 | 162 | 51% | 2622 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 9.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2970 | 27 | 436 | 49% | 2984 | 40% |
|  |  | P1 | 2936 | 30 | 348 | 47% | 2957 | 37% |
|  |  | E1 | 2969 | 26 | 466 | 50% | 2962 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2870 | 26 | 450 | 51% | 2858 | 42% |
|  |  | P1 | 2834 | 28 | 428 | 48% | 2828 | 32% |
|  |  | E1 | 2882 | 27 | 456 | 53% | 2824 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2549 | 24 | 562 | 51% | 2545 | 33% |
|  |  | P1 | 2484 | 34 | 286 | 50% | 2477 | 33% |
|  |  | E1 | 2499 | 29 | 412 | 44% | 2574 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 8.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2952 | 28 | 402 | 52% | 2931 | 39% |
|  |  | P1 | 2894 | 71 | 70 | 57% | 2807 | 31% |
|  |  | E1 | 2938 | 45 | 158 | 53% | 2913 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2807 | 60 | 100 | 60% | 2668 | 32% |
|  |  | E1 | 2869 | 44 | 172 | 52% | 2828 | 34% |
|  |  | T1 | 2823 | 29 | 374 | 51% | 2813 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2462 | 59 | 104 | 54% | 2387 | 27% |
|  |  | E1 | 2492 | 51 | 140 | 49% | 2485 | 26% |
|  |  | T1 | 2595 | 27 | 456 | 50% | 2588 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2867 | 32 | 296 | 49% | 2880 | 39% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2796 | 31 | 324 | 48% | 2811 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2488 | 30 | 396 | 51% | 2483 | 25% |