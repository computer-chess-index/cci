# Engine: Echekinator

Author: Timothee Fixy

Home: https://github.com/Tym972/Echekinator

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2562<sub>(+370) | 2874<sub>(+398) | 2908<sub>(+366) |  |
| 1.2 | 2026-10-14 | 2192<sub>(+220) | 2476<sub>(+190) | 2542<sub>(+162) |  |
| 1.1 | 2026-09-30 | 1972<sub>(+266) | 2286<sub>(+311) | 2380<sub>(+374) |  |
| 1.0 | 2025-11-25 | 1706 | 1975 | 2006 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2672<sub>(+525) | 2907<sub>(+447) | 2988<sub>(+415) |  |
| 1.2 | 2026-10-14 | 2147<sub>(+77) | 2460<sub>(+149) | 2573<sub>(+196) |  |
| 1.1 | 2026-09-30 | 2070<sub>(+308) | 2311<sub>(+389) | 2377<sub>(+329) |  |
| 1.0 | 2025-11-25 | 1762 | 1922 | 2048 |  |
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

Generated: 2026-12-07 06:13:13

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.1", "1.2", "1.3"]
  y-axis "Elo Rating" 1700 --> 3000
  line "E1: STC (8.0+0.08s)" [1706, 1972, 2192, 2562]
  line "E1: LTC (60.0+0.60s)" [1975, 2286, 2476, 2874]
  line "E1: VLTC (2m24s+1.12s)" [2006, 2380, 2542, 2908]
  line "P1: STC (8.0+0.08s)" [1762, 2070, 2147, 2672]
  line "P1: LTC (60.0+0.60s)" [1922, 2311, 2460, 2907]
  line "P1: VLTC (2m24s+1.12s)" [2048, 2377, 2573, 2988]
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
| 1.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2988 | 37 | 214 | 49% | 2994 | 47% |
|  |  | E1 | 2908 | 29 | 360 | 52% | 2890 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2907 | 34 | 262 | 49% | 2900 | 45% |
|  |  | E1 | 2874 | 25 | 476 | 48% | 2889 | 42% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2672 | 39 | 230 | 56% | 2615 | 29% |
|  |  | E1 | 2562 | 30 | 392 | 52% | 2538 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2542 | 34 | 294 | 49% | 2547 | 26% |
|  |  | P1 | 2573 | 44 | 170 | 53% | 2542 | 35% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2460 | 42 | 204 | 52% | 2422 | 26% |
|  |  | E1 | 2476 | 33 | 326 | 51% | 2450 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2147 | 42 | 196 | 49% | 2155 | 22% |
|  |  | E1 | 2192 | 33 | 324 | 47% | 2229 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2418 | 43 | 188 | 53% | 2383 | 27% |
|  |  | P1 | 2377 | 45 | 172 | 44% | 2442 | 30% |
|  |  | E1 | 2380 | 32 | 324 | 46% | 2422 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2331 | 42 | 194 | 51% | 2321 | 28% |
|  |  | P1 | 2311 | 45 | 180 | 42% | 2394 | 21% |
|  |  | E1 | 2286 | 38 | 236 | 45% | 2333 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2098 | 37 | 268 | 49% | 2109 | 21% |
|  |  | P1 | 2070 | 45 | 180 | 41% | 2167 | 28% |
|  |  | E1 | 1972 | 35 | 302 | 53% | 1945 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2006 | 42 | 208 | 45% | 2106 | 24% |
|  |  | T1 | 2156 | 26 | 544 | 47% | 2196 | 24% |
|  |  | P1 | 2048 | 51 | 156 | 54% | 1998 | 15% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1975 | 40 | 228 | 45% | 2055 | 23% |
|  |  | T1 | 2061 | 23 | 684 | 51% | 2049 | 24% |
|  |  | P1 | 1922 | 46 | 164 | 49% | 1945 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1706 | 42 | 204 | 50% | 1708 | 20% |
|  |  | T1 | 1774 | 22 | 796 | 48% | 1790 | 18% |
|  |  | P1 | 1762 | 40 | 216 | 50% | 1760 | 23% |