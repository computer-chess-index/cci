# Engine: Echekinator

Author: Timothee Fixy

Home: https://github.com/Tym972/Echekinator

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2610<sub>(+372) | 2919<sub>(+397) | 2951<sub>(+363) |  |
| 1.2 | 2026-10-14 | 2238<sub>(+218) | 2522<sub>(+185) | 2588<sub>(+161) |  |
| 1.1 | 2026-09-30 | 2020<sub>(+268) | 2337<sub>(+315) | 2427<sub>(+374) |  |
| 1.0 | 2025-11-25 | 1752 | 2022 | 2053 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3 | 2026-11-06 | 2661<sub>(+517) | 2901<sub>(+447) | 2981<sub>(+413) |  |
| 1.2 | 2026-10-14 | 2144<sub>(+83) | 2454<sub>(+136) | 2568<sub>(+178) |  |
| 1.1 | 2026-09-30 | 2061<sub>(+301) | 2318<sub>(+396) | 2390<sub>(+345) |  |
| 1.0 | 2025-11-25 | 1760 | 1922 | 2045 |  |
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

Generated: 2026-12-04 05:38:11

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.1", "1.2", "1.3"]
  y-axis "Elo Rating" 1700 --> 3000
  line "E1: STC (8.0+0.08s)" [1752, 2020, 2238, 2610]
  line "E1: LTC (60.0+0.60s)" [2022, 2337, 2522, 2919]
  line "E1: VLTC (2m24s+1.12s)" [2053, 2427, 2588, 2951]
  line "P1: STC (8.0+0.08s)" [1760, 2061, 2144, 2661]
  line "P1: LTC (60.0+0.60s)" [1922, 2318, 2454, 2901]
  line "P1: VLTC (2m24s+1.12s)" [2045, 2390, 2568, 2981]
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
| 1.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2981 | 37 | 214 | 49% | 2989 | 47% |
|  |  | E1 | 2951 | 29 | 352 | 52% | 2934 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2919 | 25 | 472 | 48% | 2934 | 42% |
|  |  | P1 | 2901 | 34 | 262 | 49% | 2893 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2610 | 30 | 388 | 53% | 2584 | 27% |
|  |  | P1 | 2661 | 40 | 224 | 56% | 2608 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2568 | 44 | 170 | 53% | 2538 | 35% |
|  |  | E1 | 2588 | 34 | 294 | 49% | 2595 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2454 | 42 | 204 | 52% | 2417 | 26% |
|  |  | E1 | 2522 | 33 | 326 | 51% | 2495 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2144 | 42 | 196 | 49% | 2151 | 22% |
|  |  | E1 | 2238 | 33 | 324 | 47% | 2275 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2427 | 33 | 312 | 46% | 2468 | 29% |
|  |  | T1 | 2418 | 43 | 188 | 53% | 2383 | 27% |
|  |  | P1 | 2390 | 49 | 140 | 45% | 2452 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2337 | 39 | 220 | 45% | 2381 | 29% |
|  |  | T1 | 2331 | 42 | 194 | 51% | 2321 | 28% |
|  |  | P1 | 2318 | 50 | 148 | 42% | 2407 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2020 | 35 | 302 | 53% | 1993 | 21% |
|  |  | T1 | 2098 | 37 | 268 | 49% | 2109 | 21% |
|  |  | P1 | 2061 | 47 | 168 | 40% | 2171 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2156 | 26 | 544 | 47% | 2196 | 24% |
|  |  | P1 | 2045 | 51 | 156 | 54% | 1994 | 15% |
|  |  | E1 | 2053 | 42 | 208 | 45% | 2153 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2061 | 23 | 684 | 51% | 2049 | 24% |
|  |  | P1 | 1922 | 46 | 164 | 49% | 1944 | 25% |
|  |  | E1 | 2022 | 40 | 228 | 45% | 2101 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1774 | 22 | 796 | 48% | 1790 | 18% |
|  |  | P1 | 1760 | 40 | 216 | 50% | 1759 | 23% |
|  |  | E1 | 1752 | 42 | 204 | 50% | 1755 | 20% |