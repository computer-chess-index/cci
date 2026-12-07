# Engine: 4kc

Author: Gediminas Masaitis

Home: https://github.com/GediminasMasaitis/4k-dot-c

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 10.0 | 2026-11-29 | 2534<sub>(+82) | 2915<sub>(+84) | 3016<sub>(+92) |  |
| 9.0 | 2026-06-06 | 2452<sub>(+10) | 2831<sub>(+11) | 2924<sub>(+32) |  |
| 8.0 | 2026-03-10 | 2442 | 2820 | 2892 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 10.0 | 2026-11-29 | 2635<sub>(+148) | 2990<sub>(+146) | 3047<sub>(+105) |  |
| 9.0 | 2026-06-06 | 2487<sub>(+19) | 2844<sub>(+33) | 2942<sub>(+44) |  |
| 8.0 | 2026-03-10 | 2468 | 2811 | 2898 |  |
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

Generated: 2026-12-07 05:35:18

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["8.0", "9.0", "10.0"]
  y-axis "Elo Rating" 2400 --> 3100
  line "E1: STC (8.0+0.08s)" [2442, 2452, 2534]
  line "E1: LTC (60.0+0.60s)" [2820, 2831, 2915]
  line "E1: VLTC (2m24s+1.12s)" [2892, 2924, 3016]
  line "P1: STC (8.0+0.08s)" [2468, 2487, 2635]
  line "P1: LTC (60.0+0.60s)" [2811, 2844, 2990]
  line "P1: VLTC (2m24s+1.12s)" [2898, 2942, 3047]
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
| 10.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3047 | 41 | 176 | 51% | 3036 | 41% |
|  |  | E1 | 3016 | 31 | 292 | 52% | 3002 | 50% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2990 | 48 | 126 | 52% | 2971 | 49% |
|  |  | E1 | 2915 | 29 | 366 | 51% | 2907 | 43% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2635 | 38 | 214 | 51% | 2627 | 35% |
|  |  | E1 | 2534 | 36 | 252 | 52% | 2519 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2942 | 30 | 348 | 47% | 2961 | 37% |
|  |  | E1 | 2924 | 26 | 470 | 50% | 2915 | 37% |
|  |  | T1 | 2970 | 27 | 436 | 49% | 2984 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2844 | 28 | 436 | 49% | 2832 | 32% |
|  |  | E1 | 2831 | 27 | 468 | 53% | 2778 | 35% |
|  |  | T1 | 2870 | 26 | 450 | 51% | 2858 | 42% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2487 | 34 | 290 | 49% | 2483 | 32% |
|  |  | E1 | 2452 | 29 | 420 | 44% | 2526 | 27% |
|  |  | T1 | 2549 | 24 | 562 | 51% | 2545 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 8.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2952 | 28 | 402 | 52% | 2931 | 39% |
|  |  | P1 | 2898 | 71 | 70 | 57% | 2811 | 31% |
|  |  | E1 | 2892 | 45 | 158 | 53% | 2866 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2823 | 29 | 374 | 51% | 2813 | 40% |
|  |  | P1 | 2811 | 60 | 100 | 60% | 2672 | 32% |
|  |  | E1 | 2820 | 44 | 172 | 52% | 2781 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2595 | 27 | 456 | 50% | 2588 | 33% |
|  |  | P1 | 2468 | 59 | 104 | 54% | 2392 | 27% |
|  |  | E1 | 2442 | 51 | 140 | 49% | 2435 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2867 | 32 | 296 | 49% | 2880 | 39% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2796 | 31 | 324 | 48% | 2811 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2488 | 30 | 396 | 51% | 2483 | 25% |