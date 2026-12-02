# Engine: 4kc

Author: Gediminas Masaitis

Home: https://github.com/GediminasMasaitis/4k-dot-c

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 10.0 | 2026-11-29 | 2573<sub>(+75) | 2979<sub>(+98) | 3047<sub>(+78) |  |
| 9.0 | 2026-06-06 | 2498<sub>(+9) | 2881<sub>(+12) | 2969<sub>(+31) |  |
| 8.0 | 2026-03-10 | 2489 | 2869 | 2938 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 10.0 | 2026-11-29 | 2630<sub>(+153) | 2981<sub>(+151) | 3058<sub>(+127) |  |
| 9.0 | 2026-06-06 | 2477<sub>(+17) | 2830<sub>(+27) | 2931<sub>(+41) |  |
| 8.0 | 2026-03-10 | 2460 | 2803 | 2890 |  |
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

Generated: 2026-12-02 05:35:11

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["8.0", "9.0", "10.0"]
  y-axis "Elo Rating" 2400 --> 3100
  line "E1: STC (8.0+0.08s)" [2489, 2498, 2573]
  line "E1: LTC (60.0+0.60s)" [2869, 2881, 2979]
  line "E1: VLTC (2m24s+1.12s)" [2938, 2969, 3047]
  line "P1: STC (8.0+0.08s)" [2460, 2477, 2630]
  line "P1: LTC (60.0+0.60s)" [2803, 2830, 2981]
  line "P1: VLTC (2m24s+1.12s)" [2890, 2931, 3058]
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
| 10.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3047 | 38 | 192 | 50% | 3048 | 49% |
|  |  | P1 | 3058 | 55 | 100 | 54% | 3024 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2979 | 32 | 286 | 53% | 2950 | 45% |
|  |  | P1 | 2981 | 52 | 106 | 53% | 2958 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2573 | 38 | 224 | 51% | 2564 | 33% |
|  |  | P1 | 2630 | 40 | 202 | 52% | 2618 | 35% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 9.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2970 | 27 | 436 | 49% | 2984 | 40% |
|  |  | P1 | 2931 | 30 | 348 | 47% | 2951 | 37% |
|  |  | E1 | 2969 | 26 | 466 | 50% | 2962 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2870 | 26 | 450 | 51% | 2858 | 42% |
|  |  | P1 | 2830 | 28 | 428 | 48% | 2823 | 32% |
|  |  | E1 | 2881 | 27 | 464 | 53% | 2824 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2549 | 24 | 562 | 51% | 2545 | 33% |
|  |  | P1 | 2477 | 34 | 290 | 49% | 2475 | 32% |
|  |  | E1 | 2498 | 29 | 420 | 44% | 2572 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2890 | 71 | 70 | 57% | 2803 | 31% |
|  |  | E1 | 2938 | 45 | 158 | 53% | 2913 | 41% |
|  |  | T1 | 2952 | 28 | 402 | 52% | 2931 | 39% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2803 | 60 | 100 | 60% | 2664 | 32% |
|  |  | E1 | 2869 | 44 | 172 | 52% | 2828 | 34% |
|  |  | T1 | 2823 | 29 | 374 | 51% | 2813 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2489 | 51 | 140 | 49% | 2483 | 26% |
|  |  | T1 | 2595 | 27 | 456 | 50% | 2588 | 33% |
|  |  | P1 | 2460 | 59 | 104 | 54% | 2381 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2867 | 32 | 296 | 49% | 2880 | 39% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2796 | 31 | 324 | 48% | 2811 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2488 | 30 | 396 | 51% | 2483 | 25% |