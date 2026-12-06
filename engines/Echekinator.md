# Engine: Echekinator

Author: Timothee Fixy

Home: https://github.com/Tym972/Echekinator

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2561<sub>(+370) | 2871<sub>(+396) | 2905<sub>(+364) |  |
| 1.2 | 2026-10-14 | 2191<sub>(+220) | 2475<sub>(+195) | 2541<sub>(+161) |  |
| 1.1 | 2026-09-30 | 1971<sub>(+266) | 2280<sub>(+306) | 2380<sub>(+375) |  |
| 1.0 | 2025-11-25 | 1705 | 1974 | 2005 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2660<sub>(+519) | 2898<sub>(+446) | 2978<sub>(+413) |  |
| 1.2 | 2026-10-14 | 2141<sub>(+82) | 2452<sub>(+139) | 2565<sub>(+188) |  |
| 1.1 | 2026-09-30 | 2059<sub>(+301) | 2313<sub>(+396) | 2377<sub>(+336) |  |
| 1.0 | 2025-11-25 | 1758 | 1917 | 2041 |  |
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

Generated: 2026-12-06 05:39:00

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.1", "1.2", "1.3"]
  y-axis "Elo Rating" 1700 --> 3000
  line "E1: STC (8.0+0.08s)" [1705, 1971, 2191, 2561]
  line "E1: LTC (60.0+0.60s)" [1974, 2280, 2475, 2871]
  line "E1: VLTC (2m24s+1.12s)" [2005, 2380, 2541, 2905]
  line "P1: STC (8.0+0.08s)" [1758, 2059, 2141, 2660]
  line "P1: LTC (60.0+0.60s)" [1917, 2313, 2452, 2898]
  line "P1: VLTC (2m24s+1.12s)" [2041, 2377, 2565, 2978]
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
| 1.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2978 | 37 | 214 | 49% | 2986 | 47% |
|  |  | E1 | 2905 | 29 | 356 | 52% | 2886 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2898 | 34 | 262 | 49% | 2890 | 45% |
|  |  | E1 | 2871 | 25 | 476 | 48% | 2886 | 42% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2660 | 39 | 228 | 56% | 2607 | 29% |
|  |  | E1 | 2561 | 30 | 392 | 52% | 2537 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2541 | 34 | 294 | 49% | 2546 | 26% |
|  |  | P1 | 2565 | 44 | 170 | 53% | 2534 | 35% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2475 | 33 | 326 | 51% | 2448 | 23% |
|  |  | P1 | 2452 | 42 | 204 | 52% | 2414 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2141 | 42 | 196 | 49% | 2148 | 22% |
|  |  | E1 | 2191 | 33 | 324 | 47% | 2228 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2418 | 43 | 188 | 53% | 2383 | 27% |
|  |  | P1 | 2377 | 47 | 148 | 44% | 2446 | 34% |
|  |  | E1 | 2380 | 33 | 312 | 46% | 2422 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2331 | 42 | 194 | 51% | 2321 | 28% |
|  |  | P1 | 2313 | 46 | 172 | 43% | 2391 | 22% |
|  |  | E1 | 2280 | 39 | 228 | 45% | 2333 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2098 | 37 | 268 | 49% | 2109 | 21% |
|  |  | P1 | 2059 | 47 | 168 | 40% | 2168 | 27% |
|  |  | E1 | 1971 | 35 | 302 | 53% | 1944 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2041 | 51 | 156 | 54% | 1991 | 15% |
|  |  | E1 | 2005 | 42 | 208 | 45% | 2105 | 24% |
|  |  | T1 | 2156 | 26 | 544 | 47% | 2196 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1974 | 40 | 228 | 45% | 2053 | 23% |
|  |  | T1 | 2061 | 23 | 684 | 51% | 2049 | 24% |
|  |  | P1 | 1917 | 46 | 164 | 49% | 1940 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1705 | 42 | 204 | 50% | 1706 | 20% |
|  |  | T1 | 1774 | 22 | 796 | 48% | 1790 | 18% |
|  |  | P1 | 1758 | 40 | 216 | 50% | 1756 | 23% |