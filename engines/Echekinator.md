# Engine: Echekinator

Author: Timothee Fixy

Home: https://github.com/Tym972/Echekinator

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2564<sub>(+372) | 2873<sub>(+397) | 2908<sub>(+365) |  |
| 1.2 | 2026-10-14 | 2192<sub>(+218) | 2476<sub>(+189) | 2543<sub>(+160) |  |
| 1.1 | 2026-09-30 | 1974<sub>(+266) | 2287<sub>(+311) | 2383<sub>(+376) |  |
| 1.0 | 2025-11-25 | 1708 | 1976 | 2007 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2664<sub>(+517) | 2904<sub>(+447) | 2984<sub>(+414) |  |
| 1.2 | 2026-10-14 | 2147<sub>(+83) | 2457<sub>(+135) | 2570<sub>(+187) |  |
| 1.1 | 2026-09-30 | 2064<sub>(+301) | 2322<sub>(+398) | 2383<sub>(+335) |  |
| 1.0 | 2025-11-25 | 1763 | 1924 | 2048 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1 | 2026-09-30 | 2098<sub>(+324) | 2331<sub>(+270) | 2418<sub>(+262) |  |
| 1.0 | 2025-11-25 | 1774 | 2061 | 2156 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Echekinator+<version>&body=###%20Engine%20name%0AEchekinator%0A%0A###%20Version%0A1.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 05:38:11

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.1", "1.2", "1.3"]
  y-axis "Elo Rating" 1700 --> 3000
  line "E1: STC (8.0+0.08s)" [1708, 1974, 2192, 2564]
  line "E1: LTC (60.0+0.60s)" [1976, 2287, 2476, 2873]
  line "E1: VLTC (2m24s+1.12s)" [2007, 2383, 2543, 2908]
  line "P1: STC (8.0+0.08s)" [1763, 2064, 2147, 2664]
  line "P1: LTC (60.0+0.60s)" [1924, 2322, 2457, 2904]
  line "P1: VLTC (2m24s+1.12s)" [2048, 2383, 2570, 2984]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.1"]
  y-axis "Elo Rating" 1700 --> 2500
  line "T1: STC (8.0+0.08s)" [1774, 2098]
  line "T1: LTC (60.0+0.60s)" [2061, 2331]
  line "T1: VLTC (2m24s+1.12s)" [2156, 2418]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2984 | 37 | 214 | 49% | 2992 | 47% |
|  |  | E1 | 2908 | 29 | 356 | 52% | 2889 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2904 | 34 | 262 | 49% | 2896 | 45% |
|  |  | E1 | 2873 | 25 | 476 | 48% | 2888 | 42% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2664 | 40 | 224 | 56% | 2612 | 29% |
|  |  | E1 | 2564 | 30 | 388 | 53% | 2538 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2543 | 34 | 294 | 49% | 2549 | 26% |
|  |  | P1 | 2570 | 44 | 170 | 53% | 2541 | 35% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2457 | 42 | 204 | 52% | 2419 | 26% |
|  |  | E1 | 2476 | 33 | 326 | 51% | 2450 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2147 | 42 | 196 | 49% | 2155 | 22% |
|  |  | E1 | 2192 | 33 | 324 | 47% | 2229 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2418 | 43 | 188 | 53% | 2383 | 27% |
|  |  | P1 | 2383 | 47 | 148 | 44% | 2452 | 34% |
|  |  | E1 | 2383 | 33 | 312 | 46% | 2425 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2331 | 42 | 194 | 51% | 2321 | 28% |
|  |  | P1 | 2322 | 50 | 148 | 42% | 2410 | 20% |
|  |  | E1 | 2287 | 39 | 224 | 45% | 2337 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2098 | 37 | 268 | 49% | 2109 | 21% |
|  |  | P1 | 2064 | 47 | 168 | 40% | 2175 | 27% |
|  |  | E1 | 1974 | 35 | 302 | 53% | 1947 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2007 | 42 | 208 | 45% | 2107 | 24% |
|  |  | T1 | 2156 | 26 | 544 | 47% | 2196 | 24% |
|  |  | P1 | 2048 | 51 | 156 | 54% | 1997 | 15% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1976 | 40 | 228 | 45% | 2056 | 23% |
|  |  | T1 | 2061 | 23 | 684 | 51% | 2049 | 24% |
|  |  | P1 | 1924 | 46 | 164 | 49% | 1947 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1708 | 42 | 204 | 50% | 1709 | 20% |
|  |  | T1 | 1774 | 22 | 796 | 48% | 1790 | 18% |
|  |  | P1 | 1763 | 40 | 216 | 50% | 1762 | 23% |