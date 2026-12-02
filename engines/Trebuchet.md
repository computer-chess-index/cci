# Engine: Trebuchet

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/zenith

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2958<sub>(-16) | 3240<sub>(-11) | 3352<sub>(-15) |  |
| 1.0.0 | 2026-11-07 | 2974<sub>(-4) | 3251<sub>(-17) | 3367<sub>(+24) |  |
| 3.0.0 | 2026-10-30 | 2978<sub>(+8) | 3268<sub>(-22) | 3343<sub>(-46) |  |
| 2.0.0 | 2026-10-15 | 2970<sub>(+170) | 3290<sub>(+212) | 3389<sub>(+149) |  |
| 1.2.198 | 2026-08-01 | 2800 | 3078 | 3240 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2979<sub>(-33) | 3291<sub>(+8) | 3353<sub>(+39) |  |
| 1.0.0 | 2026-11-07 | 3012<sub>(+1) | 3283<sub>(+27) | 3314<sub>(+2) |  |
| 3.0.0 | 2026-10-30 | 3011<sub>(+38) | 3256<sub>(-26) | 3312<sub>(-29) |  |
| 2.0.0 | 2026-10-15 | 2973<sub>(+208) | 3282<sub>(+162) | 3341<sub>(+78) |  |
| 1.2.198 | 2026-08-01 | 2765 | 3120 | 3263 |  |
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

Generated: 2026-12-02 05:44:34

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.2.198", "2.0.0", "3.0.0", "1.0.0", "1.1.0"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2800, 2970, 2978, 2974, 2958]
  line "E1: LTC (60.0+0.60s)" [3078, 3290, 3268, 3251, 3240]
  line "E1: VLTC (2m24s+1.12s)" [3240, 3389, 3343, 3367, 3352]
  line "P1: STC (8.0+0.08s)" [2765, 2973, 3011, 3012, 2979]
  line "P1: LTC (60.0+0.60s)" [3120, 3282, 3256, 3283, 3291]
  line "P1: VLTC (2m24s+1.12s)" [3263, 3341, 3312, 3314, 3353]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3353 | 34 | 214 | 49% | 3363 | 72% |
|  |  | E1 | 3352 | 28 | 320 | 49% | 3363 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3291 | 26 | 376 | 46% | 3318 | 65% |
|  |  | E1 | 3240 | 29 | 308 | 50% | 3240 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2958 | 28 | 376 | 51% | 2954 | 47% |
|  |  | P1 | 2979 | 31 | 284 | 47% | 3005 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3314 | 46 | 116 | 50% | 3317 | 75% |
|  |  | E1 | 3367 | 28 | 358 | 56% | 3121 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3283 | 43 | 136 | 52% | 3270 | 71% |
|  |  | E1 | 3251 | 28 | 332 | 49% | 3260 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3012 | 40 | 176 | 47% | 3031 | 51% |
|  |  | E1 | 2974 | 26 | 424 | 47% | 2996 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3312 | 38 | 168 | 51% | 3302 | 77% |
|  |  | E1 | 3343 | 31 | 264 | 51% | 3335 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3268 | 29 | 324 | 54% | 3241 | 63% |
|  |  | P1 | 3256 | 37 | 192 | 52% | 3237 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2978 | 37 | 218 | 50% | 2974 | 43% |
|  |  | P1 | 3011 | 42 | 148 | 48% | 3025 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3341 | 34 | 224 | 51% | 3330 | 70% |
|  |  | E1 | 3389 | 29 | 300 | 49% | 3394 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3282 | 39 | 174 | 53% | 3258 | 66% |
|  |  | E1 | 3290 | 32 | 266 | 52% | 3272 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2973 | 40 | 192 | 53% | 2942 | 44% |
|  |  | E1 | 2970 | 38 | 208 | 53% | 2939 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.198 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3263 | 33 | 252 | 44% | 3303 | 61% |
|  |  | E1 | 3240 | 29 | 326 | 41% | 3312 | 62% |
|  |  | T1 | 3387 | 31 | 272 | 51% | 3363 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3120 | 32 | 288 | 39% | 3205 | 55% |
|  |  | E1 | 3078 | 28 | 370 | 39% | 3171 | 51% |
|  |  | T1 | 3339 | 34 | 236 | 54% | 3266 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2765 | 45 | 180 | 59% | 2672 | 26% |
|  |  | E1 | 2800 | 34 | 308 | 64% | 2672 | 29% |
|  |  | T1 | 3067 | 26 | 424 | 47% | 3067 | 54% |