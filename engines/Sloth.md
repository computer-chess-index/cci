# Engine: Sloth

Author: William Sjolund

Home: https://github.com/Williamguttn/Sloth

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2871<sub>(+274) | 3159<sub>(+224) | 3295<sub>(+245) |  |
| 2.4 | 2026-10-09 | 2597<sub>(+193) | 2935<sub>(+68) | 3050<sub>(+89) |  |
| 2.3 | 2026-09-22 | 2404<sub>(+67) | 2867<sub>(+106) | 2961<sub>(+79) |  |
| 2.2 | 2026-08-28 | 2337 | 2761 | 2882 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.5 | 2026-11-03 | 2979<sub>(+315) | 3221<sub>(+231) | 3283<sub>(+256) |  |
| 2.4 | 2026-10-09 | 2664<sub>(+90) | 2990<sub>(+8) | 3027<sub>(+6) |  |
| 2.3 | 2026-09-22 | 2574<sub>(+76) | 2982<sub>(+123) | 3021<sub>(+105) |  |
| 2.2 | 2026-08-28 | 2498 | 2859 | 2916 |  |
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

Generated: 2026-12-06 09:57:13

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2", "2.3", "2.4", "2.5"]
  y-axis "Elo Rating" 2300 --> 3300
  line "E1: STC (8.0+0.08s)" [2337, 2404, 2597, 2871]
  line "E1: LTC (60.0+0.60s)" [2761, 2867, 2935, 3159]
  line "E1: VLTC (2m24s+1.12s)" [2882, 2961, 3050, 3295]
  line "P1: STC (8.0+0.08s)" [2498, 2574, 2664, 2979]
  line "P1: LTC (60.0+0.60s)" [2859, 2982, 2990, 3221]
  line "P1: VLTC (2m24s+1.12s)" [2916, 3021, 3027, 3283]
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
|  |  | E1 | 3295 | 29 | 324 | 51% | 3286 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3221 | 33 | 244 | 51% | 3210 | 58% |
|  |  | E1 | 3159 | 28 | 352 | 51% | 3151 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2979 | 34 | 246 | 52% | 2958 | 49% |
|  |  | E1 | 2871 | 31 | 334 | 54% | 2838 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3027 | 37 | 206 | 48% | 3048 | 53% |
|  |  | E1 | 3050 | 31 | 296 | 50% | 3051 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2990 | 37 | 212 | 51% | 2988 | 49% |
|  |  | E1 | 2935 | 32 | 306 | 50% | 2927 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2664 | 35 | 248 | 51% | 2658 | 40% |
|  |  | E1 | 2597 | 32 | 308 | 51% | 2583 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3021 | 38 | 194 | 48% | 3040 | 52% |
|  |  | E1 | 2961 | 29 | 350 | 51% | 2955 | 47% |
|  |  | T1 | 3021 | 36 | 218 | 51% | 3011 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2982 | 36 | 228 | 50% | 2982 | 46% |
|  |  | E1 | 2867 | 33 | 284 | 50% | 2866 | 42% |
|  |  | T1 | 2962 | 37 | 210 | 51% | 2958 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2574 | 44 | 174 | 48% | 2599 | 28% |
|  |  | E1 | 2404 | 38 | 232 | 48% | 2427 | 30% |
|  |  | T1 | 2579 | 42 | 190 | 48% | 2596 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2882 | 33 | 282 | 47% | 2905 | 43% |
|  |  | T1 | 2982 | 33 | 280 | 51% | 2965 | 43% |
|  |  | P1 | 2916 | 38 | 208 | 47% | 2931 | 47% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2761 | 34 | 274 | 46% | 2785 | 39% |
|  |  | T1 | 2881 | 35 | 246 | 53% | 2853 | 46% |
|  |  | P1 | 2859 | 39 | 194 | 49% | 2865 | 46% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2337 | 35 | 280 | 41% | 2425 | 29% |
|  |  | T1 | 2543 | 33 | 304 | 48% | 2560 | 31% |
|  |  | P1 | 2498 | 44 | 180 | 50% | 2495 | 26% |