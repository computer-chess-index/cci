# Engine: Trebuchet

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/zenith

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2954<sub>(-16) | 3237<sub>(-11) | 3348<sub>(-16) |  |
| 1.0.0 | 2026-11-07 | 2970<sub>(-5) | 3248<sub>(-18) | 3364<sub>(+24) |  |
| 3.0.0 | 2026-10-30 | 2975<sub>(+9) | 3266<sub>(-20) | 3340<sub>(-46) |  |
| 2.0.0 | 2026-10-15 | 2966<sub>(+169) | 3286<sub>(+211) | 3386<sub>(+150) |  |
| 1.2.198 | 2026-08-01 | 2797 | 3075 | 3236 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2979<sub>(-36) | 3294<sub>(+9) | 3355<sub>(+41) |  |
| 1.0.0 | 2026-11-07 | 3015<sub>(+3) | 3285<sub>(+27) | 3314<sub>(+1) |  |
| 3.0.0 | 2026-10-30 | 3012<sub>(+38) | 3258<sub>(-24) | 3313<sub>(-28) |  |
| 2.0.0 | 2026-10-15 | 2974<sub>(+206) | 3282<sub>(+162) | 3341<sub>(+77) |  |
| 1.2.198 | 2026-08-01 | 2768 | 3120 | 3264 |  |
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

Generated: 2026-12-03 05:45:23

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.2.198", "2.0.0", "3.0.0", "1.0.0", "1.1.0"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2797, 2966, 2975, 2970, 2954]
  line "E1: LTC (60.0+0.60s)" [3075, 3286, 3266, 3248, 3237]
  line "E1: VLTC (2m24s+1.12s)" [3236, 3386, 3340, 3364, 3348]
  line "P1: STC (8.0+0.08s)" [2768, 2974, 3012, 3015, 2979]
  line "P1: LTC (60.0+0.60s)" [3120, 3282, 3258, 3285, 3294]
  line "P1: VLTC (2m24s+1.12s)" [3264, 3341, 3313, 3314, 3355]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3355 | 34 | 214 | 49% | 3364 | 72% |
|  |  | E1 | 3348 | 28 | 328 | 48% | 3359 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3294 | 26 | 388 | 47% | 3320 | 65% |
|  |  | E1 | 3237 | 29 | 312 | 50% | 3236 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2979 | 31 | 288 | 47% | 3005 | 58% |
|  |  | E1 | 2954 | 28 | 376 | 51% | 2950 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3314 | 46 | 116 | 50% | 3317 | 75% |
|  |  | E1 | 3364 | 27 | 366 | 56% | 3123 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3285 | 43 | 136 | 52% | 3271 | 71% |
|  |  | E1 | 3248 | 28 | 332 | 49% | 3258 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3015 | 40 | 176 | 47% | 3032 | 51% |
|  |  | E1 | 2970 | 26 | 428 | 47% | 2992 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3313 | 38 | 168 | 51% | 3302 | 77% |
|  |  | E1 | 3340 | 31 | 264 | 51% | 3332 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3258 | 37 | 192 | 52% | 3237 | 62% |
|  |  | E1 | 3266 | 29 | 324 | 54% | 3237 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3012 | 42 | 148 | 48% | 3025 | 60% |
|  |  | E1 | 2975 | 37 | 218 | 50% | 2970 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3341 | 34 | 224 | 51% | 3332 | 70% |
|  |  | E1 | 3386 | 29 | 300 | 49% | 3390 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3282 | 39 | 174 | 53% | 3259 | 66% |
|  |  | E1 | 3286 | 32 | 266 | 52% | 3270 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2974 | 39 | 192 | 53% | 2944 | 44% |
|  |  | E1 | 2966 | 38 | 208 | 53% | 2936 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.198 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3387 | 31 | 272 | 51% | 3363 | 69% |
|  |  | P1 | 3264 | 33 | 252 | 44% | 3305 | 61% |
|  |  | E1 | 3236 | 29 | 326 | 41% | 3308 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3339 | 34 | 236 | 54% | 3266 | 64% |
|  |  | P1 | 3120 | 32 | 288 | 39% | 3205 | 55% |
|  |  | E1 | 3075 | 28 | 370 | 39% | 3167 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3067 | 26 | 424 | 47% | 3067 | 54% |
|  |  | P1 | 2768 | 45 | 180 | 59% | 2676 | 26% |
|  |  | E1 | 2797 | 34 | 308 | 64% | 2669 | 29% |