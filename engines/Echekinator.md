# Engine: Echekinator

Author: Timothee Fixy

Home: https://github.com/Tym972/Echekinator

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2615<sub>(+377) | 2920<sub>(+397) | 2948<sub>(+357) |  |
| 1.2 | 2026-10-14 | 2238<sub>(+231) | 2523<sub>(+185) | 2591<sub>(+164) |  |
| 1.1 | 2026-09-30 | 2007<sub>(+257) | 2338<sub>(+316) | 2427<sub>(+374) |  |
| 1.0 | 2025-11-25 | 1750 | 2022 | 2053 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2651<sub>(+507) | 2898<sub>(+446) | 2979<sub>(+414) |  |
| 1.2 | 2026-10-14 | 2144<sub>(+83) | 2452<sub>(+133) | 2565<sub>(+227) |  |
| 1.1 | 2026-09-30 | 2061<sub>(+298) | 2319<sub>(+398) | 2338<sub>(+293) |  |
| 1.0 | 2025-11-25 | 1763 | 1921 | 2045 |  |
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

Generated: 2026-11-29 05:38:02

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.1", "1.2", "1.3"]
  y-axis "Elo Rating" 1700 --> 3000
  line "E1: STC (8.0+0.08s)" [1750, 2007, 2238, 2615]
  line "E1: LTC (60.0+0.60s)" [2022, 2338, 2523, 2920]
  line "E1: VLTC (2m24s+1.12s)" [2053, 2427, 2591, 2948]
  line "P1: STC (8.0+0.08s)" [1763, 2061, 2144, 2651]
  line "P1: LTC (60.0+0.60s)" [1921, 2319, 2452, 2898]
  line "P1: VLTC (2m24s+1.12s)" [2045, 2338, 2565, 2979]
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
| 1.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2979 | 37 | 210 | 49% | 2988 | 47% |
|  |  | E1 | 2948 | 31 | 324 | 51% | 2934 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2898 | 34 | 258 | 49% | 2893 | 46% |
|  |  | E1 | 2920 | 25 | 468 | 48% | 2935 | 42% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2651 | 41 | 212 | 55% | 2606 | 29% |
|  |  | E1 | 2615 | 30 | 384 | 53% | 2587 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2565 | 44 | 170 | 53% | 2534 | 35% |
|  |  | E1 | 2591 | 34 | 294 | 49% | 2596 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2452 | 42 | 204 | 52% | 2414 | 26% |
|  |  | E1 | 2523 | 33 | 326 | 51% | 2498 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2238 | 33 | 324 | 47% | 2276 | 24% |
|  |  | P1 | 2144 | 42 | 196 | 49% | 2152 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2418 | 43 | 188 | 53% | 2383 | 27% |
|  |  | P1 | 2338 | 65 | 84 | 36% | 2493 | 31% |
|  |  | E1 | 2427 | 34 | 288 | 46% | 2471 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2331 | 42 | 194 | 51% | 2321 | 28% |
|  |  | P1 | 2319 | 52 | 136 | 41% | 2415 | 21% |
|  |  | E1 | 2338 | 45 | 176 | 45% | 2390 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2098 | 37 | 268 | 49% | 2109 | 21% |
|  |  | P1 | 2061 | 47 | 164 | 40% | 2174 | 26% |
|  |  | E1 | 2007 | 38 | 254 | 53% | 1986 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2156 | 26 | 544 | 47% | 2196 | 24% |
|  |  | P1 | 2045 | 51 | 156 | 54% | 1995 | 15% |
|  |  | E1 | 2053 | 42 | 208 | 45% | 2153 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1921 | 46 | 164 | 49% | 1944 | 25% |
|  |  | E1 | 2022 | 40 | 228 | 45% | 2101 | 23% |
|  |  | T1 | 2061 | 23 | 684 | 51% | 2049 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1763 | 40 | 216 | 50% | 1762 | 23% |
|  |  | E1 | 1750 | 42 | 204 | 50% | 1752 | 20% |
|  |  | T1 | 1774 | 22 | 796 | 48% | 1790 | 18% |