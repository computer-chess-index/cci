# Engine: Soomi

Author: Otto Laukkanen

Home: https://github.com/Koma1867/Soomi-V1-Chess-engine-in-golang

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.0B | 2026-04-24 | 1893<sub>(-2) | 2174<sub>(-48) | 2265<sub>(-112) |  |
| 1.2.0 | 2025-12-31 | 1895 | 2222 | 2377 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.0B | 2026-04-24 | 1940<sub>(-13) | 2264<sub>(+31) | 2273<sub>(-54) |  |
| 1.2.0 | 2025-12-31 | 1953 | 2233 | 2327 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.0B | 2026-04-24 | 2033<sub>(-4) | 2245<sub>(-77) | 2388<sub>(-46) |  |
| 1.2.0 | 2025-12-31 | 2037<sub>(+197) | 2322<sub>(+170) | 2434<sub>(+235) |  |
| 1.1.8 | 2025-12-16 | 1840<sub>(-11) | 2152<sub>(+45) | 2199<sub>(+40) |  |
| 1.1.7 | 2025-12-07 | 1851<sub>(+51) | 2107<sub>(-46) | 2159<sub>(-6) |  |
| 1.1.6 | 2025-11-30 | 1800 | 2153 | 2165 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Soomi+<version>&body=###%20Engine%20name%0ASoomi%0A%0A###%20Version%0A1.2.0B" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:58:57

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.2.0", "1.2.0B"]
  y-axis "Elo Rating" 1800 --> 2400
  line "E1: STC (8.0+0.08s)" [1895, 1893]
  line "E1: LTC (60.0+0.60s)" [2222, 2174]
  line "E1: VLTC (2m24s+1.12s)" [2377, 2265]
  line "P1: STC (8.0+0.08s)" [1953, 1940]
  line "P1: LTC (60.0+0.60s)" [2233, 2264]
  line "P1: VLTC (2m24s+1.12s)" [2327, 2273]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.6", "1.1.7", "1.1.8", "1.2.0", "1.2.0B"]
  y-axis "Elo Rating" 1800 --> 2500
  line "T1: STC (8.0+0.08s)" [1800, 1851, 1840, 2037, 2033]
  line "T1: LTC (60.0+0.60s)" [2153, 2107, 2152, 2322, 2245]
  line "T1: VLTC (2m24s+1.12s)" [2165, 2159, 2199, 2434, 2388]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.0B | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2388 | 28 | 448 | 51% | 2379 | 26% |
|  |  | P1 | 2273 | 37 | 282 | 56% | 2183 | 22% |
|  |  | E1 | 2265 | 30 | 392 | 52% | 2215 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2245 | 28 | 468 | 49% | 2249 | 22% |
|  |  | P1 | 2264 | 37 | 256 | 48% | 2306 | 27% |
|  |  | E1 | 2174 | 29 | 440 | 50% | 2182 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2033 | 26 | 524 | 50% | 2021 | 24% |
|  |  | P1 | 1940 | 37 | 264 | 50% | 1931 | 23% |
|  |  | E1 | 1893 | 31 | 370 | 48% | 1912 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2434 | 26 | 516 | 54% | 2400 | 23% |
|  |  | P1 | 2327 | 64 | 90 | 45% | 2398 | 21% |
|  |  | E1 | 2377 | 56 | 112 | 51% | 2381 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2322 | 27 | 460 | 50% | 2325 | 26% |
|  |  | P1 | 2233 | 50 | 148 | 52% | 2211 | 20% |
|  |  | E1 | 2222 | 45 | 176 | 46% | 2267 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2037 | 26 | 502 | 50% | 2037 | 23% |
|  |  | P1 | 1953 | 46 | 174 | 50% | 2002 | 24% |
|  |  | E1 | 1895 | 49 | 156 | 46% | 1976 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.8 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2199 | 45 | 180 | 47% | 2229 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2152 | 42 | 192 | 50% | 2152 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1840 | 47 | 164 | 48% | 1860 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.7 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2159 | 46 | 160 | 52% | 2147 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2107 | 46 | 160 | 53% | 2079 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1851 | 50 | 140 | 55% | 1797 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.6 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2165 | 50 | 152 | 43% | 2252 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2153 | 46 | 168 | 46% | 2195 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1800 | 60 | 104 | 48% | 1832 | 18% |