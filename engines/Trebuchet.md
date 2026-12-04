# Engine: Trebuchet

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/zenith

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2955<sub>(-16) | 3236<sub>(-11) | 3349<sub>(-15) |  |
| 1.0.0 | 2026-11-07 | 2971<sub>(-6) | 3247<sub>(-17) | 3364<sub>(+24) |  |
| 3.0.0 | 2026-10-30 | 2977<sub>(+10) | 3264<sub>(-22) | 3340<sub>(-44) |  |
| 2.0.0 | 2026-10-15 | 2967<sub>(+168) | 3286<sub>(+211) | 3384<sub>(+148) |  |
| 1.2.198 | 2026-08-01 | 2799 | 3075 | 3236 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2984<sub>(-32) | 3297<sub>(+11) | 3356<sub>(+42) |  |
| 1.0.0 | 2026-11-07 | 3016<sub>(+3) | 3286<sub>(+28) | 3314<sub>(0) |  |
| 3.0.0 | 2026-10-30 | 3013<sub>(+36) | 3258<sub>(-25) | 3314<sub>(-29) |  |
| 2.0.0 | 2026-10-15 | 2977<sub>(+208) | 3283<sub>(+162) | 3343<sub>(+77) |  |
| 1.2.198 | 2026-08-01 | 2769 | 3121 | 3266 |  |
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

Generated: 2026-12-04 05:44:42

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.2.198", "2.0.0", "3.0.0", "1.0.0", "1.1.0"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2799, 2967, 2977, 2971, 2955]
  line "E1: LTC (60.0+0.60s)" [3075, 3286, 3264, 3247, 3236]
  line "E1: VLTC (2m24s+1.12s)" [3236, 3384, 3340, 3364, 3349]
  line "P1: STC (8.0+0.08s)" [2769, 2977, 3013, 3016, 2984]
  line "P1: LTC (60.0+0.60s)" [3121, 3283, 3258, 3286, 3297]
  line "P1: VLTC (2m24s+1.12s)" [3266, 3343, 3314, 3314, 3356]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3356 | 34 | 214 | 49% | 3366 | 72% |
|  |  | E1 | 3349 | 28 | 332 | 49% | 3359 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3297 | 26 | 392 | 47% | 3320 | 65% |
|  |  | E1 | 3236 | 29 | 312 | 50% | 3236 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2984 | 30 | 292 | 47% | 3008 | 58% |
|  |  | E1 | 2955 | 28 | 376 | 51% | 2951 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3314 | 46 | 116 | 50% | 3317 | 75% |
|  |  | E1 | 3364 | 27 | 370 | 56% | 3125 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3286 | 43 | 136 | 52% | 3272 | 71% |
|  |  | E1 | 3247 | 28 | 332 | 49% | 3258 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3016 | 40 | 176 | 47% | 3033 | 51% |
|  |  | E1 | 2971 | 26 | 428 | 47% | 2993 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3314 | 38 | 168 | 51% | 3303 | 77% |
|  |  | E1 | 3340 | 31 | 264 | 51% | 3332 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3258 | 37 | 192 | 52% | 3239 | 62% |
|  |  | E1 | 3264 | 29 | 324 | 54% | 3237 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3013 | 42 | 148 | 48% | 3027 | 60% |
|  |  | E1 | 2977 | 37 | 218 | 50% | 2971 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3343 | 34 | 224 | 51% | 3332 | 70% |
|  |  | E1 | 3384 | 29 | 300 | 49% | 3390 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3283 | 39 | 174 | 53% | 3259 | 66% |
|  |  | E1 | 3286 | 32 | 266 | 52% | 3270 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2977 | 39 | 192 | 53% | 2946 | 44% |
|  |  | E1 | 2967 | 38 | 208 | 53% | 2936 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.198 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3387 | 31 | 272 | 51% | 3363 | 69% |
|  |  | P1 | 3266 | 33 | 252 | 44% | 3305 | 61% |
|  |  | E1 | 3236 | 29 | 326 | 41% | 3308 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3339 | 34 | 236 | 54% | 3266 | 64% |
|  |  | P1 | 3121 | 32 | 288 | 39% | 3206 | 55% |
|  |  | E1 | 3075 | 28 | 370 | 39% | 3167 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3067 | 26 | 424 | 47% | 3067 | 54% |
|  |  | P1 | 2769 | 45 | 180 | 59% | 2676 | 26% |
|  |  | E1 | 2799 | 34 | 308 | 64% | 2669 | 29% |