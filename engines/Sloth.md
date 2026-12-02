# Engine: Sloth

Author: William Sjolund

Home: https://github.com/Williamguttn/Sloth

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2919<sub>(+270) | 3212<sub>(+228) | 3345<sub>(+244) |  |
| 2.4 | 2026-10-09 | 2649<sub>(+196) | 2984<sub>(+65) | 3101<sub>(+96) |  |
| 2.3 | 2026-09-22 | 2453<sub>(+68) | 2919<sub>(+110) | 3005<sub>(+74) |  |
| 2.2 | 2026-08-28 | 2385 | 2809 | 2931 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2986<sub>(+324) | 3221<sub>(+232) | 3283<sub>(+259) |  |
| 2.4 | 2026-10-09 | 2662<sub>(+88) | 2989<sub>(+19) | 3024<sub>(+1) |  |
| 2.3 | 2026-09-22 | 2574<sub>(+78) | 2970<sub>(+111) | 3023<sub>(+108) |  |
| 2.2 | 2026-08-28 | 2496 | 2859 | 2915 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3 | 2026-09-22 | 2579<sub>(+36) | 2962<sub>(+81) | 3021<sub>(+39) |  |
| 2.2 | 2026-08-28 | 2543 | 2881 | 2982 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Sloth+<version>&body=###%20Engine%20name%0ASloth%0A%0A###%20Version%0A2.3" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:43:38

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2", "2.3", "2.4", "2.5"]
  y-axis "Elo Rating" 2300 --> 3400
  line "E1: STC (8.0+0.08s)" [2385, 2453, 2649, 2919]
  line "E1: LTC (60.0+0.60s)" [2809, 2919, 2984, 3212]
  line "E1: VLTC (2m24s+1.12s)" [2931, 3005, 3101, 3345]
  line "P1: STC (8.0+0.08s)" [2496, 2574, 2662, 2986]
  line "P1: LTC (60.0+0.60s)" [2859, 2970, 2989, 3221]
  line "P1: VLTC (2m24s+1.12s)" [2915, 3023, 3024, 3283]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2", "2.3"]
  y-axis "Elo Rating" 2500 --> 3100
  line "T1: STC (8.0+0.08s)" [2543, 2579]
  line "T1: LTC (60.0+0.60s)" [2881, 2962]
  line "T1: VLTC (2m24s+1.12s)" [2982, 3021]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3283 | 37 | 192 | 52% | 3270 | 66% |
|  |  | E1 | 3345 | 29 | 316 | 51% | 3337 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3221 | 33 | 244 | 51% | 3212 | 58% |
|  |  | E1 | 3212 | 28 | 352 | 51% | 3204 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2919 | 31 | 330 | 53% | 2886 | 39% |
|  |  | P1 | 2986 | 35 | 234 | 54% | 2955 | 49% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3024 | 37 | 206 | 48% | 3046 | 53% |
|  |  | E1 | 3101 | 31 | 296 | 50% | 3102 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2989 | 37 | 212 | 51% | 2986 | 49% |
|  |  | E1 | 2984 | 32 | 306 | 50% | 2975 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2662 | 35 | 248 | 51% | 2655 | 40% |
|  |  | E1 | 2649 | 32 | 308 | 51% | 2633 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3021 | 36 | 218 | 51% | 3011 | 55% |
|  |  | P1 | 3023 | 40 | 182 | 48% | 3040 | 51% |
|  |  | E1 | 3005 | 31 | 306 | 51% | 3002 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2962 | 37 | 210 | 51% | 2958 | 47% |
|  |  | P1 | 2970 | 37 | 210 | 49% | 2982 | 47% |
|  |  | E1 | 2919 | 33 | 272 | 51% | 2915 | 43% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2579 | 42 | 190 | 48% | 2596 | 29% |
|  |  | P1 | 2574 | 48 | 146 | 47% | 2601 | 29% |
|  |  | E1 | 2453 | 39 | 224 | 48% | 2476 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2982 | 33 | 280 | 51% | 2965 | 43% |
|  |  | P1 | 2915 | 38 | 208 | 47% | 2930 | 47% |
|  |  | E1 | 2931 | 33 | 282 | 47% | 2955 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2881 | 35 | 246 | 53% | 2853 | 46% |
|  |  | P1 | 2859 | 39 | 194 | 49% | 2865 | 46% |
|  |  | E1 | 2809 | 34 | 274 | 46% | 2834 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2543 | 33 | 304 | 48% | 2560 | 31% |
|  |  | P1 | 2496 | 44 | 180 | 50% | 2493 | 26% |
|  |  | E1 | 2385 | 35 | 280 | 41% | 2473 | 29% |