# Engine: Rarog

Author: Miloslav Macůrek

Home: https://github.com/maelic13/rarog

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2923<sub>(-4) | 3216<sub>(-13) | 3317<sub>(-5) |  |
| 2.6.0 | 2026-10-22 | 2927<sub>(+122) | 3229<sub>(+139) | 3322<sub>(+122) |  |
| 2.5.0 | 2026-10-05 | 2805<sub>(+352) | 3090<sub>(+266) | 3200<sub>(+231) |  |
| 2.4.0 | 2026-09-11 | 2453 | 2824 | 2969 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7.0 | 2026-11-13 | 2973<sub>(-104) | 3297<sub>(+53) | 3340<sub>(-3) |  |
| 2.6.0 | 2026-10-22 | 3077<sub>(+216) | 3244<sub>(+81) | 3343<sub>(+84) |  |
| 2.5.0 | 2026-10-05 | 2861<sub>(+297) | 3163<sub>(+229) | 3259<sub>(+273) |  |
| 2.4.0 | 2026-09-11 | 2564 | 2934 | 2986 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-09-11 | 2614 | 2930 | 3015 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Rarog+<version>&body=###%20Engine%20name%0ARarog%0A%0A###%20Version%0A2.4.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 07:09:38

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.4.0", "2.5.0", "2.6.0", "2.7.0"]
  y-axis "Elo Rating" 2400 --> 3400
  line "E1: STC (8.0+0.08s)" [2453, 2805, 2927, 2923]
  line "E1: LTC (60.0+0.60s)" [2824, 3090, 3229, 3216]
  line "E1: VLTC (2m24s+1.12s)" [2969, 3200, 3322, 3317]
  line "P1: STC (8.0+0.08s)" [2564, 2861, 3077, 2973]
  line "P1: LTC (60.0+0.60s)" [2934, 3163, 3244, 3297]
  line "P1: VLTC (2m24s+1.12s)" [2986, 3259, 3343, 3340]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3340 | 35 | 216 | 51% | 3333 | 59% |
|  |  | E1 | 3317 | 29 | 298 | 49% | 3322 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3297 | 32 | 252 | 49% | 3303 | 62% |
|  |  | E1 | 3216 | 31 | 290 | 49% | 3225 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2973 | 31 | 322 | 54% | 2938 | 41% |
|  |  | E1 | 2923 | 27 | 414 | 52% | 2905 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3343 | 36 | 204 | 50% | 3343 | 62% |
|  |  | E1 | 3322 | 27 | 370 | 49% | 3328 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3244 | 32 | 266 | 52% | 3225 | 54% |
|  |  | E1 | 3229 | 28 | 360 | 51% | 3218 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3077 | 38 | 206 | 51% | 3073 | 43% |
|  |  | E1 | 2927 | 29 | 352 | 50% | 2923 | 42% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3200 | 29 | 320 | 53% | 3175 | 55% |
|  |  | P1 | 3259 | 36 | 206 | 53% | 3237 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3090 | 32 | 280 | 54% | 3063 | 55% |
|  |  | P1 | 3163 | 35 | 238 | 47% | 3186 | 52% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2861 | 43 | 170 | 50% | 2865 | 41% |
|  |  | E1 | 2805 | 32 | 320 | 55% | 2761 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3015 | 35 | 256 | 53% | 2984 | 40% |
|  |  | P1 | 2986 | 39 | 198 | 51% | 2978 | 42% |
|  |  | E1 | 2969 | 29 | 367 | 52% | 2958 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2930 | 33 | 292 | 57% | 2861 | 38% |
|  |  | P1 | 2934 | 42 | 168 | 53% | 2901 | 43% |
|  |  | E1 | 2824 | 32 | 310 | 47% | 2855 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2614 | 36 | 266 | 52% | 2564 | 29% |
|  |  | P1 | 2564 | 46 | 156 | 46% | 2600 | 31% |
|  |  | E1 | 2453 | 36 | 252 | 41% | 2546 | 33% |