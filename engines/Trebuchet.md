# Engine: Trebuchet

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/zenith

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2957<sub>(-18) | 3240<sub>(-12) | 3352<sub>(-16) |  |
| 1.0.0 | 2026-11-07 | 2975<sub>(-4) | 3252<sub>(-18) | 3368<sub>(+25) |  |
| 3.0.0 | 2026-10-30 | 2979<sub>(+9) | 3270<sub>(-20) | 3343<sub>(-47) |  |
| 2.0.0 | 2026-10-15 | 2970<sub>(+169) | 3290<sub>(+211) | 3390<sub>(+150) |  |
| 1.2.198 | 2026-08-01 | 2801 | 3079 | 3240 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2984<sub>(-33) | 3294<sub>(+8) | 3356<sub>(+39) |  |
| 1.0.0 | 2026-11-07 | 3017<sub>(+2) | 3286<sub>(+27) | 3317<sub>(+3) |  |
| 3.0.0 | 2026-10-30 | 3015<sub>(+38) | 3259<sub>(-26) | 3314<sub>(-29) |  |
| 2.0.0 | 2026-10-15 | 2977<sub>(+208) | 3285<sub>(+164) | 3343<sub>(+77) |  |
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

Generated: 2026-12-01 05:44:32

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.2.198", "2.0.0", "3.0.0", "1.0.0", "1.1.0"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2801, 2970, 2979, 2975, 2957]
  line "E1: LTC (60.0+0.60s)" [3079, 3290, 3270, 3252, 3240]
  line "E1: VLTC (2m24s+1.12s)" [3240, 3390, 3343, 3368, 3352]
  line "P1: STC (8.0+0.08s)" [2769, 2977, 3015, 3017, 2984]
  line "P1: LTC (60.0+0.60s)" [3121, 3285, 3259, 3286, 3294]
  line "P1: VLTC (2m24s+1.12s)" [3266, 3343, 3314, 3317, 3356]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3356 | 34 | 214 | 49% | 3367 | 72% |
|  |  | E1 | 3352 | 28 | 316 | 48% | 3363 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3294 | 26 | 376 | 46% | 3321 | 65% |
|  |  | E1 | 3240 | 29 | 308 | 50% | 3240 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2984 | 31 | 284 | 47% | 3008 | 57% |
|  |  | E1 | 2957 | 28 | 372 | 50% | 2954 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3317 | 46 | 116 | 50% | 3320 | 75% |
|  |  | E1 | 3368 | 28 | 358 | 56% | 3121 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3286 | 43 | 132 | 52% | 3271 | 70% |
|  |  | E1 | 3252 | 28 | 332 | 49% | 3262 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3017 | 40 | 176 | 47% | 3035 | 51% |
|  |  | E1 | 2975 | 26 | 424 | 47% | 2997 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3314 | 38 | 168 | 51% | 3303 | 77% |
|  |  | E1 | 3343 | 31 | 264 | 51% | 3336 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3259 | 37 | 192 | 52% | 3240 | 62% |
|  |  | E1 | 3270 | 29 | 324 | 54% | 3241 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2979 | 37 | 218 | 50% | 2974 | 43% |
|  |  | P1 | 3015 | 42 | 148 | 48% | 3028 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3343 | 34 | 224 | 51% | 3333 | 70% |
|  |  | E1 | 3390 | 29 | 300 | 49% | 3395 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3285 | 39 | 174 | 53% | 3260 | 66% |
|  |  | E1 | 3290 | 32 | 266 | 52% | 3272 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2977 | 39 | 192 | 53% | 2946 | 44% |
|  |  | E1 | 2970 | 38 | 208 | 53% | 2940 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.198 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3387 | 31 | 272 | 51% | 3363 | 69% |
|  |  | P1 | 3266 | 33 | 252 | 44% | 3306 | 61% |
|  |  | E1 | 3240 | 29 | 326 | 41% | 3313 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3121 | 32 | 288 | 39% | 3206 | 55% |
|  |  | E1 | 3079 | 28 | 370 | 39% | 3173 | 51% |
|  |  | T1 | 3339 | 34 | 236 | 54% | 3266 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2769 | 45 | 180 | 59% | 2676 | 26% |
|  |  | E1 | 2801 | 34 | 308 | 64% | 2672 | 29% |
|  |  | T1 | 3067 | 26 | 424 | 47% | 3067 | 54% |