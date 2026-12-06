# Engine: Trebuchet

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/zenith

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2907<sub>(-17) | 3187<sub>(-13) | 3301<sub>(-15) |  |
| 1.0.0 | 2026-11-07 | 2924<sub>(-6) | 3200<sub>(-17) | 3316<sub>(+25) |  |
| 3.0.0 | 2026-10-30 | 2930<sub>(+9) | 3217<sub>(-22) | 3291<sub>(-46) |  |
| 2.0.0 | 2026-10-15 | 2921<sub>(+170) | 3239<sub>(+212) | 3337<sub>(+150) |  |
| 1.2.198 | 2026-08-01 | 2751 | 3027 | 3187 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2984<sub>(-31) | 3293<sub>(+8) | 3352<sub>(+42) |  |
| 1.0.0 | 2026-11-07 | 3015<sub>(+4) | 3285<sub>(+29) | 3310<sub>(0) |  |
| 3.0.0 | 2026-10-30 | 3011<sub>(+38) | 3256<sub>(-25) | 3310<sub>(-29) |  |
| 2.0.0 | 2026-10-15 | 2973<sub>(+207) | 3281<sub>(+162) | 3339<sub>(+76) |  |
| 1.2.198 | 2026-08-01 | 2766 | 3119 | 3263 |  |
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

Generated: 2026-12-06 10:08:32

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.2.198", "2.0.0", "3.0.0", "1.0.0", "1.1.0"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2751, 2921, 2930, 2924, 2907]
  line "E1: LTC (60.0+0.60s)" [3027, 3239, 3217, 3200, 3187]
  line "E1: VLTC (2m24s+1.12s)" [3187, 3337, 3291, 3316, 3301]
  line "P1: STC (8.0+0.08s)" [2766, 2973, 3011, 3015, 2984]
  line "P1: LTC (60.0+0.60s)" [3119, 3281, 3256, 3285, 3293]
  line "P1: VLTC (2m24s+1.12s)" [3263, 3339, 3310, 3310, 3352]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3352 | 33 | 222 | 49% | 3362 | 72% |
|  |  | E1 | 3301 | 27 | 340 | 49% | 3312 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3293 | 25 | 404 | 47% | 3316 | 66% |
|  |  | E1 | 3187 | 28 | 316 | 50% | 3187 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2907 | 28 | 380 | 51% | 2904 | 47% |
|  |  | P1 | 2984 | 30 | 300 | 47% | 3006 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3310 | 46 | 116 | 50% | 3313 | 75% |
|  |  | E1 | 3316 | 27 | 374 | 56% | 3083 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3285 | 43 | 136 | 52% | 3271 | 71% |
|  |  | E1 | 3200 | 28 | 332 | 49% | 3209 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3015 | 40 | 178 | 47% | 3033 | 50% |
|  |  | E1 | 2924 | 26 | 428 | 47% | 2946 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3310 | 38 | 168 | 51% | 3301 | 77% |
|  |  | E1 | 3291 | 31 | 264 | 51% | 3285 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3217 | 29 | 324 | 54% | 3189 | 63% |
|  |  | P1 | 3256 | 37 | 192 | 52% | 3237 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2930 | 37 | 218 | 50% | 2924 | 43% |
|  |  | P1 | 3011 | 42 | 148 | 48% | 3025 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3339 | 34 | 224 | 51% | 3329 | 70% |
|  |  | E1 | 3337 | 29 | 300 | 49% | 3343 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3281 | 39 | 174 | 53% | 3258 | 66% |
|  |  | E1 | 3239 | 32 | 266 | 52% | 3221 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2973 | 39 | 192 | 53% | 2943 | 44% |
|  |  | E1 | 2921 | 38 | 208 | 53% | 2890 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.198 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3263 | 33 | 252 | 44% | 3302 | 61% |
|  |  | E1 | 3187 | 29 | 326 | 41% | 3260 | 62% |
|  |  | T1 | 3387 | 31 | 272 | 51% | 3363 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3119 | 32 | 288 | 39% | 3204 | 55% |
|  |  | E1 | 3027 | 28 | 370 | 39% | 3120 | 51% |
|  |  | T1 | 3339 | 34 | 236 | 54% | 3266 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2766 | 45 | 180 | 59% | 2673 | 26% |
|  |  | E1 | 2751 | 34 | 308 | 64% | 2622 | 29% |
|  |  | T1 | 3067 | 26 | 424 | 47% | 3067 | 54% |