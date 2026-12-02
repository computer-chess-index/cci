# Engine: Echekinator

Author: Timothee Fixy

Home: https://github.com/Tym972/Echekinator

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2611<sub>(+373) | 2920<sub>(+397) | 2952<sub>(+361) |  |
| 1.2 | 2026-10-14 | 2238<sub>(+231) | 2523<sub>(+190) | 2591<sub>(+165) |  |
| 1.1 | 2026-09-30 | 2007<sub>(+257) | 2333<sub>(+311) | 2426<sub>(+373) |  |
| 1.0 | 2025-11-25 | 1750 | 2022 | 2053 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2649<sub>(+508) | 2896<sub>(+446) | 2977<sub>(+415) |  |
| 1.2 | 2026-10-14 | 2141<sub>(+84) | 2450<sub>(+135) | 2562<sub>(+187) |  |
| 1.1 | 2026-09-30 | 2057<sub>(+299) | 2315<sub>(+398) | 2375<sub>(+334) |  |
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

Generated: 2026-12-02 05:38:10

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.1", "1.2", "1.3"]
  y-axis "Elo Rating" 1700 --> 3000
  line "E1: STC (8.0+0.08s)" [1750, 2007, 2238, 2611]
  line "E1: LTC (60.0+0.60s)" [2022, 2333, 2523, 2920]
  line "E1: VLTC (2m24s+1.12s)" [2053, 2426, 2591, 2952]
  line "P1: STC (8.0+0.08s)" [1758, 2057, 2141, 2649]
  line "P1: LTC (60.0+0.60s)" [1917, 2315, 2450, 2896]
  line "P1: VLTC (2m24s+1.12s)" [2041, 2375, 2562, 2977]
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
| 1.3 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2952 | 30 | 348 | 52% | 2936 | 42% |
|  |  | P1 | 2977 | 37 | 214 | 49% | 2985 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2896 | 34 | 258 | 49% | 2890 | 46% |
|  |  | E1 | 2920 | 25 | 468 | 48% | 2936 | 42% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2649 | 41 | 212 | 55% | 2603 | 29% |
|  |  | E1 | 2611 | 30 | 388 | 53% | 2585 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2562 | 44 | 170 | 53% | 2533 | 35% |
|  |  | E1 | 2591 | 34 | 294 | 49% | 2596 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2450 | 42 | 204 | 52% | 2412 | 26% |
|  |  | E1 | 2523 | 33 | 326 | 51% | 2498 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2141 | 42 | 196 | 49% | 2148 | 22% |
|  |  | E1 | 2238 | 33 | 324 | 47% | 2275 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2418 | 43 | 188 | 53% | 2383 | 27% |
|  |  | P1 | 2375 | 59 | 100 | 42% | 2472 | 33% |
|  |  | E1 | 2426 | 33 | 308 | 46% | 2471 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2331 | 42 | 194 | 51% | 2321 | 28% |
|  |  | P1 | 2315 | 50 | 148 | 42% | 2403 | 20% |
|  |  | E1 | 2333 | 41 | 208 | 45% | 2384 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2098 | 37 | 268 | 49% | 2109 | 21% |
|  |  | P1 | 2057 | 47 | 164 | 40% | 2171 | 26% |
|  |  | E1 | 2007 | 37 | 266 | 53% | 1987 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2156 | 26 | 544 | 47% | 2196 | 24% |
|  |  | P1 | 2041 | 51 | 156 | 54% | 1991 | 15% |
|  |  | E1 | 2053 | 42 | 208 | 45% | 2153 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2061 | 23 | 684 | 51% | 2049 | 24% |
|  |  | P1 | 1917 | 46 | 164 | 49% | 1940 | 25% |
|  |  | E1 | 2022 | 40 | 228 | 45% | 2102 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1774 | 22 | 796 | 48% | 1790 | 18% |
|  |  | P1 | 1758 | 40 | 216 | 50% | 1758 | 23% |
|  |  | E1 | 1750 | 42 | 204 | 50% | 1752 | 20% |