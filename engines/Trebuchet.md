# Engine: Trebuchet

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/zenith

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2952<sub>(-22) | 3241<sub>(-8) | 3349<sub>(-19) |  |
| 1.0.0 | 2026-11-07 | 2974<sub>(-4) | 3249<sub>(-19) | 3368<sub>(+25) |  |
| 3.0.0 | 2026-10-30 | 2978<sub>(+9) | 3268<sub>(-21) | 3343<sub>(-46) |  |
| 2.0.0 | 2026-10-15 | 2969<sub>(+169) | 3289<sub>(+211) | 3389<sub>(+149) |  |
| 1.2.198 | 2026-08-01 | 2800 | 3078 | 3240 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2985<sub>(-30) | 3291<sub>(+13) | 3356<sub>(+42) |  |
| 1.0.0 | 2026-11-07 | 3015<sub>(+3) | 3278<sub>(+20) | 3314<sub>(0) |  |
| 3.0.0 | 2026-10-30 | 3012<sub>(+37) | 3258<sub>(-25) | 3314<sub>(-29) |  |
| 2.0.0 | 2026-10-15 | 2975<sub>(+207) | 3283<sub>(+162) | 3343<sub>(+77) |  |
| 1.2.198 | 2026-08-01 | 2768 | 3121 | 3266 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.198 | 2026-08-01 | 3067 | 3339 | 3387 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Trebuchet+<version>&body=###%20Engine%20name%0ATrebuchet%0A%0A###%20Version%0A1.2.198" target="_blank">Submit new version</a>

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

Generated: 2026-11-29 05:44:06

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.2.198", "2.0.0", "3.0.0", "1.0.0", "1.1.0"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2800, 2969, 2978, 2974, 2952]
  line "E1: LTC (60.0+0.60s)" [3078, 3289, 3268, 3249, 3241]
  line "E1: VLTC (2m24s+1.12s)" [3240, 3389, 3343, 3368, 3349]
  line "P1: STC (8.0+0.08s)" [2768, 2975, 3012, 3015, 2985]
  line "P1: LTC (60.0+0.60s)" [3121, 3283, 3258, 3278, 3291]
  line "P1: VLTC (2m24s+1.12s)" [3266, 3343, 3314, 3314, 3356]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3349 | 29 | 308 | 48% | 3363 | 69% |
|  |  | P1 | 3356 | 35 | 202 | 49% | 3366 | 71% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3241 | 29 | 304 | 50% | 3239 | 67% |
|  |  | P1 | 3291 | 27 | 356 | 46% | 3322 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2952 | 29 | 348 | 50% | 2952 | 47% |
|  |  | P1 | 2985 | 32 | 268 | 47% | 3008 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3314 | 47 | 112 | 50% | 3318 | 74% |
|  |  | E1 | 3368 | 28 | 354 | 57% | 3117 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3278 | 45 | 124 | 51% | 3270 | 70% |
|  |  | E1 | 3249 | 29 | 320 | 49% | 3260 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3015 | 41 | 172 | 47% | 3033 | 51% |
|  |  | E1 | 2974 | 27 | 416 | 47% | 2996 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3343 | 31 | 264 | 51% | 3335 | 69% |
|  |  | P1 | 3314 | 38 | 168 | 51% | 3303 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3268 | 29 | 324 | 54% | 3241 | 63% |
|  |  | P1 | 3258 | 37 | 192 | 52% | 3239 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3012 | 42 | 148 | 48% | 3027 | 60% |
|  |  | E1 | 2978 | 37 | 218 | 50% | 2973 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3343 | 34 | 224 | 51% | 3332 | 70% |
|  |  | E1 | 3389 | 29 | 300 | 49% | 3394 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3283 | 39 | 174 | 53% | 3260 | 66% |
|  |  | E1 | 3289 | 32 | 266 | 52% | 3271 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2975 | 39 | 192 | 53% | 2946 | 44% |
|  |  | E1 | 2969 | 38 | 208 | 53% | 2938 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.198 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3266 | 33 | 252 | 44% | 3305 | 61% |
|  |  | E1 | 3240 | 29 | 326 | 41% | 3312 | 62% |
|  |  | T1 | 3387 | 31 | 272 | 51% | 3363 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3078 | 28 | 370 | 39% | 3170 | 51% |
|  |  | T1 | 3339 | 34 | 236 | 54% | 3266 | 64% |
|  |  | P1 | 3121 | 32 | 288 | 39% | 3206 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2800 | 34 | 308 | 64% | 2670 | 29% |
|  |  | T1 | 3067 | 26 | 424 | 47% | 3067 | 54% |
|  |  | P1 | 2768 | 45 | 180 | 59% | 2674 | 26% |