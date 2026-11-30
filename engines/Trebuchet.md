# Engine: Trebuchet

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/zenith

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2954<sub>(-20) | 3240<sub>(-9) | 3352<sub>(-15) |  |
| 1.0.0 | 2026-11-07 | 2974<sub>(-5) | 3249<sub>(-19) | 3367<sub>(+24) |  |
| 3.0.0 | 2026-10-30 | 2979<sub>(+9) | 3268<sub>(-22) | 3343<sub>(-46) |  |
| 2.0.0 | 2026-10-15 | 2970<sub>(+169) | 3290<sub>(+211) | 3389<sub>(+149) |  |
| 1.2.198 | 2026-08-01 | 2801 | 3079 | 3240 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2985<sub>(-34) | 3294<sub>(+12) | 3359<sub>(+42) |  |
| 1.0.0 | 2026-11-07 | 3019<sub>(+3) | 3282<sub>(+22) | 3317<sub>(0) |  |
| 3.0.0 | 2026-10-30 | 3016<sub>(+38) | 3260<sub>(-26) | 3317<sub>(-28) |  |
| 2.0.0 | 2026-10-15 | 2978<sub>(+208) | 3286<sub>(+162) | 3345<sub>(+77) |  |
| 1.2.198 | 2026-08-01 | 2770 | 3124 | 3268 |  |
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

Generated: 2026-11-30 05:44:22

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.2.198", "2.0.0", "3.0.0", "1.0.0", "1.1.0"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2801, 2970, 2979, 2974, 2954]
  line "E1: LTC (60.0+0.60s)" [3079, 3290, 3268, 3249, 3240]
  line "E1: VLTC (2m24s+1.12s)" [3240, 3389, 3343, 3367, 3352]
  line "P1: STC (8.0+0.08s)" [2770, 2978, 3016, 3019, 2985]
  line "P1: LTC (60.0+0.60s)" [3124, 3286, 3260, 3282, 3294]
  line "P1: VLTC (2m24s+1.12s)" [3268, 3345, 3317, 3317, 3359]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3359 | 34 | 210 | 49% | 3368 | 71% |
|  |  | E1 | 3352 | 28 | 316 | 48% | 3363 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3294 | 27 | 364 | 46% | 3325 | 65% |
|  |  | E1 | 3240 | 29 | 308 | 50% | 3240 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2985 | 32 | 272 | 47% | 3012 | 58% |
|  |  | E1 | 2954 | 29 | 360 | 50% | 2954 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3317 | 47 | 112 | 50% | 3321 | 74% |
|  |  | E1 | 3367 | 28 | 358 | 56% | 3121 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3282 | 45 | 124 | 51% | 3272 | 70% |
|  |  | E1 | 3249 | 29 | 320 | 49% | 3260 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3019 | 41 | 172 | 47% | 3038 | 51% |
|  |  | E1 | 2974 | 26 | 424 | 47% | 2996 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3317 | 38 | 168 | 51% | 3306 | 77% |
|  |  | E1 | 3343 | 31 | 264 | 51% | 3335 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3260 | 37 | 192 | 52% | 3241 | 62% |
|  |  | E1 | 3268 | 29 | 324 | 54% | 3241 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3016 | 42 | 148 | 48% | 3031 | 60% |
|  |  | E1 | 2979 | 37 | 218 | 50% | 2974 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3345 | 34 | 224 | 51% | 3335 | 70% |
|  |  | E1 | 3389 | 29 | 300 | 49% | 3394 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3286 | 39 | 174 | 53% | 3263 | 66% |
|  |  | E1 | 3290 | 32 | 266 | 52% | 3272 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2978 | 39 | 192 | 53% | 2947 | 44% |
|  |  | E1 | 2970 | 38 | 208 | 53% | 2939 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.198 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3387 | 31 | 272 | 51% | 3363 | 69% |
|  |  | P1 | 3268 | 33 | 252 | 44% | 3309 | 61% |
|  |  | E1 | 3240 | 29 | 326 | 41% | 3312 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3339 | 34 | 236 | 54% | 3266 | 64% |
|  |  | P1 | 3124 | 32 | 288 | 39% | 3209 | 55% |
|  |  | E1 | 3079 | 28 | 370 | 39% | 3171 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2770 | 45 | 180 | 59% | 2678 | 26% |
|  |  | E1 | 2801 | 34 | 308 | 64% | 2672 | 29% |
|  |  | T1 | 3067 | 26 | 424 | 47% | 3067 | 54% |