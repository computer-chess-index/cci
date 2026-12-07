# Engine: Trebuchet

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/zenith

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2911<sub>(-16) | 3190<sub>(-12) | 3303<sub>(-15) |  |
| 1.0.0 | 2026-11-07 | 2927<sub>(-5) | 3202<sub>(-18) | 3318<sub>(+24) |  |
| 3.0.0 | 2026-10-30 | 2932<sub>(+9) | 3220<sub>(-21) | 3294<sub>(-46) |  |
| 2.0.0 | 2026-10-15 | 2923<sub>(+170) | 3241<sub>(+212) | 3340<sub>(+150) |  |
| 1.2.198 | 2026-08-01 | 2753 | 3029 | 3190 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-08 | 2992<sub>(-32) | 3302<sub>(+5) | 3362<sub>(+44) |  |
| 1.0.0 | 2026-11-07 | 3024<sub>(+4) | 3297<sub>(+33) | 3318<sub>(-2) |  |
| 3.0.0 | 2026-10-30 | 3020<sub>(+38) | 3264<sub>(-26) | 3320<sub>(-27) |  |
| 2.0.0 | 2026-10-15 | 2982<sub>(+208) | 3290<sub>(+163) | 3347<sub>(+76) |  |
| 1.2.198 | 2026-08-01 | 2774 | 3127 | 3271 |  |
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

Generated: 2026-12-07 07:32:43

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.2.198", "2.0.0", "3.0.0", "1.0.0", "1.1.0"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2753, 2923, 2932, 2927, 2911]
  line "E1: LTC (60.0+0.60s)" [3029, 3241, 3220, 3202, 3190]
  line "E1: VLTC (2m24s+1.12s)" [3190, 3340, 3294, 3318, 3303]
  line "P1: STC (8.0+0.08s)" [2774, 2982, 3020, 3024, 2992]
  line "P1: LTC (60.0+0.60s)" [3127, 3290, 3264, 3297, 3302]
  line "P1: VLTC (2m24s+1.12s)" [3271, 3347, 3320, 3318, 3362]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3362 | 33 | 234 | 49% | 3371 | 73% |
|  |  | E1 | 3303 | 27 | 340 | 49% | 3313 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3302 | 25 | 408 | 47% | 3325 | 65% |
|  |  | E1 | 3190 | 28 | 316 | 50% | 3190 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2911 | 28 | 380 | 51% | 2908 | 47% |
|  |  | P1 | 2992 | 30 | 304 | 47% | 3015 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3318 | 45 | 120 | 50% | 3322 | 74% |
|  |  | E1 | 3318 | 27 | 374 | 56% | 3086 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3297 | 41 | 148 | 52% | 3282 | 72% |
|  |  | E1 | 3202 | 28 | 332 | 49% | 3212 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3024 | 40 | 178 | 47% | 3042 | 50% |
|  |  | E1 | 2927 | 26 | 432 | 47% | 2948 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3320 | 38 | 168 | 51% | 3309 | 77% |
|  |  | E1 | 3294 | 31 | 264 | 51% | 3286 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3220 | 29 | 324 | 54% | 3191 | 63% |
|  |  | P1 | 3264 | 37 | 192 | 52% | 3245 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2932 | 37 | 218 | 50% | 2927 | 43% |
|  |  | P1 | 3020 | 42 | 148 | 48% | 3035 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3347 | 34 | 224 | 51% | 3337 | 70% |
|  |  | E1 | 3340 | 29 | 300 | 49% | 3344 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3290 | 39 | 174 | 53% | 3266 | 66% |
|  |  | E1 | 3241 | 32 | 266 | 52% | 3224 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2982 | 40 | 192 | 53% | 2951 | 44% |
|  |  | E1 | 2923 | 38 | 208 | 53% | 2893 | 44% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.198 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3271 | 33 | 252 | 44% | 3312 | 61% |
|  |  | E1 | 3190 | 29 | 326 | 41% | 3262 | 62% |
|  |  | T1 | 3387 | 31 | 272 | 51% | 3363 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3127 | 32 | 288 | 39% | 3212 | 55% |
|  |  | E1 | 3029 | 28 | 370 | 39% | 3121 | 51% |
|  |  | T1 | 3339 | 34 | 236 | 54% | 3266 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2774 | 45 | 180 | 59% | 2681 | 26% |
|  |  | E1 | 2753 | 34 | 308 | 64% | 2623 | 29% |
|  |  | T1 | 3067 | 26 | 424 | 47% | 3067 | 54% |