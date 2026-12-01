# Engine: Echekinator

Author: Timothee Fixy

Home: https://github.com/Tym972/Echekinator

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2615<sub>(+375) | 2921<sub>(+396) | 2950<sub>(+358) |  |
| 1.2 | 2026-10-14 | 2240<sub>(+231) | 2525<sub>(+189) | 2592<sub>(+158) |  |
| 1.1 | 2026-09-30 | 2009<sub>(+258) | 2336<sub>(+312) | 2434<sub>(+379) |  |
| 1.0 | 2025-11-25 | 1751 | 2024 | 2055 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2653<sub>(+509) | 2900<sub>(+447) | 2979<sub>(+413) |  |
| 1.2 | 2026-10-14 | 2144<sub>(+84) | 2453<sub>(+134) | 2566<sub>(+226) |  |
| 1.1 | 2026-09-30 | 2060<sub>(+298) | 2319<sub>(+398) | 2340<sub>(+296) |  |
| 1.0 | 2025-11-25 | 1762 | 1921 | 2044 |  |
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

Generated: 2026-12-01 05:38:07

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.1", "1.2", "1.3"]
  y-axis "Elo Rating" 1700 --> 3000
  line "E1: STC (8.0+0.08s)" [1751, 2009, 2240, 2615]
  line "E1: LTC (60.0+0.60s)" [2024, 2336, 2525, 2921]
  line "E1: VLTC (2m24s+1.12s)" [2055, 2434, 2592, 2950]
  line "P1: STC (8.0+0.08s)" [1762, 2060, 2144, 2653]
  line "P1: LTC (60.0+0.60s)" [1921, 2319, 2453, 2900]
  line "P1: VLTC (2m24s+1.12s)" [2044, 2340, 2566, 2979]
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
| 1.3 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2950 | 30 | 340 | 51% | 2936 | 42% |
|  |  | P1 | 2979 | 37 | 210 | 49% | 2989 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2921 | 25 | 468 | 48% | 2936 | 42% |
|  |  | P1 | 2900 | 34 | 258 | 49% | 2894 | 46% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2653 | 41 | 212 | 55% | 2607 | 29% |
|  |  | E1 | 2615 | 30 | 384 | 53% | 2587 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2566 | 44 | 170 | 53% | 2535 | 35% |
|  |  | E1 | 2592 | 34 | 294 | 49% | 2597 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2453 | 42 | 204 | 52% | 2415 | 26% |
|  |  | E1 | 2525 | 33 | 326 | 51% | 2498 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2144 | 42 | 196 | 49% | 2151 | 22% |
|  |  | E1 | 2240 | 33 | 324 | 47% | 2276 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2434 | 34 | 296 | 46% | 2472 | 30% |
|  |  | T1 | 2418 | 43 | 188 | 53% | 2383 | 27% |
|  |  | P1 | 2340 | 65 | 84 | 36% | 2495 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2331 | 42 | 194 | 51% | 2321 | 28% |
|  |  | P1 | 2319 | 50 | 148 | 42% | 2407 | 20% |
|  |  | E1 | 2336 | 41 | 208 | 45% | 2385 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2098 | 37 | 268 | 49% | 2109 | 21% |
|  |  | P1 | 2060 | 47 | 164 | 40% | 2174 | 26% |
|  |  | E1 | 2009 | 37 | 258 | 53% | 1986 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2156 | 26 | 544 | 47% | 2196 | 24% |
|  |  | P1 | 2044 | 51 | 156 | 54% | 1994 | 15% |
|  |  | E1 | 2055 | 42 | 208 | 45% | 2155 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2061 | 23 | 684 | 51% | 2049 | 24% |
|  |  | P1 | 1921 | 46 | 164 | 49% | 1943 | 25% |
|  |  | E1 | 2024 | 40 | 228 | 45% | 2102 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1774 | 22 | 796 | 48% | 1790 | 18% |
|  |  | P1 | 1762 | 40 | 216 | 50% | 1760 | 23% |
|  |  | E1 | 1751 | 42 | 204 | 50% | 1754 | 20% |