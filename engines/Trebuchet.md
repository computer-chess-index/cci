# Engine: Trebuchet

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/zenith

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2908<sub>(-17) | 3190<sub>(-11) | 3302<sub>(-16) |  |
| 1.0.0 | 2026-11-07 | 2925<sub>(-6) | 3201<sub>(-17) | 3318<sub>(+25) |  |
| 3.0.0 | 2026-10-30 | 2931<sub>(+10) | 3218<sub>(-22) | 3293<sub>(-46) |  |
| 2.0.0 | 2026-10-15 | 2921<sub>(+168) | 3240<sub>(+212) | 3339<sub>(+150) |  |
| 1.2.198 | 2026-08-01 | 2753 | 3028 | 3189 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2985<sub>(-34) | 3298<sub>(+9) | 3359<sub>(+43) |  |
| 1.0.0 | 2026-11-07 | 3019<sub>(+4) | 3289<sub>(+27) | 3316<sub>(0) |  |
| 3.0.0 | 2026-10-30 | 3015<sub>(+37) | 3262<sub>(-24) | 3316<sub>(-28) |  |
| 2.0.0 | 2026-10-15 | 2978<sub>(+206) | 3286<sub>(+162) | 3344<sub>(+76) |  |
| 1.2.198 | 2026-08-01 | 2772 | 3124 | 3268 |  |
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

Generated: 2026-12-05 13:19:38

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.2.198", "2.0.0", "3.0.0", "1.0.0", "1.1.0"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2753, 2921, 2931, 2925, 2908]
  line "E1: LTC (60.0+0.60s)" [3028, 3240, 3218, 3201, 3190]
  line "E1: VLTC (2m24s+1.12s)" [3189, 3339, 3293, 3318, 3302]
  line "P1: STC (8.0+0.08s)" [2772, 2978, 3015, 3019, 2985]
  line "P1: LTC (60.0+0.60s)" [3124, 3286, 3262, 3289, 3298]
  line "P1: VLTC (2m24s+1.12s)" [3268, 3344, 3316, 3316, 3359]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3359 | 34 | 214 | 49% | 3368 | 72% |
|  |  | E1 | 3302 | 28 | 332 | 49% | 3312 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3190 | 29 | 312 | 50% | 3189 | 67% |
|  |  | P1 | 3298 | 25 | 400 | 47% | 3322 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2908 | 28 | 380 | 51% | 2905 | 47% |
|  |  | P1 | 2985 | 30 | 296 | 47% | 3011 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3316 | 46 | 116 | 50% | 3318 | 75% |
|  |  | E1 | 3318 | 27 | 370 | 56% | 3082 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3289 | 43 | 136 | 52% | 3275 | 71% |
|  |  | E1 | 3201 | 28 | 332 | 49% | 3210 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3019 | 40 | 178 | 47% | 3036 | 50% |
|  |  | E1 | 2925 | 26 | 428 | 47% | 2947 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3293 | 31 | 264 | 51% | 3285 | 69% |
|  |  | P1 | 3316 | 38 | 168 | 51% | 3306 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3218 | 29 | 324 | 54% | 3190 | 63% |
|  |  | P1 | 3262 | 37 | 192 | 52% | 3241 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2931 | 37 | 218 | 50% | 2925 | 43% |
|  |  | P1 | 3015 | 42 | 148 | 48% | 3029 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3344 | 34 | 224 | 51% | 3335 | 70% |
|  |  | E1 | 3339 | 29 | 300 | 49% | 3343 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3286 | 39 | 174 | 53% | 3262 | 66% |
|  |  | E1 | 3240 | 32 | 266 | 52% | 3222 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2978 | 39 | 192 | 53% | 2947 | 44% |
|  |  | E1 | 2921 | 38 | 208 | 53% | 2892 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.198 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3268 | 33 | 252 | 44% | 3308 | 61% |
|  |  | E1 | 3189 | 29 | 326 | 41% | 3262 | 62% |
|  |  | T1 | 3387 | 31 | 272 | 51% | 3363 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3124 | 32 | 288 | 39% | 3209 | 55% |
|  |  | E1 | 3028 | 28 | 370 | 39% | 3120 | 51% |
|  |  | T1 | 3339 | 34 | 236 | 54% | 3266 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2753 | 34 | 308 | 64% | 2623 | 29% |
|  |  | T1 | 3067 | 26 | 424 | 47% | 3067 | 54% |
|  |  | P1 | 2772 | 45 | 180 | 59% | 2678 | 26% |