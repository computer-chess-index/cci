# Engine: Onechess

Author: Julien Orlandini

Home: https://github.com/ovnice-dev/onechess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3083<sub>(+619) | 3399<sub>(+519) | 3521<sub>(+493) |  |
| 1.2 | 2026-11-22 | 2464<sub>(-19) | 2880<sub>(-56) | 3028<sub>(+36) |  |
| 1.0 | 2026-11-15 | 2483 | 2936 | 2992 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3177<sub>(+612) | 3438<sub>(+476) | 3483<sub>(+468) |  |
| 1.2 | 2026-11-22 | 2565<sub>(+57) | 2962<sub>(+50) | 3015<sub>(+4) |  |
| 1.0 | 2026-11-15 | 2508 | 2912 | 3011 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-11-15 | 2508 | 2912 | 3011 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Onechess+<version>&body=###%20Engine%20name%0AOnechess%0A%0A###%20Version%0A1.2.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:41:10

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.2", "1.2.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2483, 2464, 3083]
  line "E1: LTC (60.0+0.60s)" [2936, 2880, 3399]
  line "E1: VLTC (2m24s+1.12s)" [2992, 3028, 3521]
  line "P1: STC (8.0+0.08s)" [2508, 2565, 3177]
  line "P1: LTC (60.0+0.60s)" [2912, 2962, 3438]
  line "P1: VLTC (2m24s+1.12s)" [3011, 3015, 3483]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3483 | 34 | 224 | 56% | 3436 | 63% |
|  |  | E1 | 3521 | 29 | 326 | 57% | 3459 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3438 | 32 | 260 | 55% | 3393 | 60% |
|  |  | E1 | 3399 | 25 | 480 | 59% | 3316 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3177 | 31 | 360 | 60% | 3047 | 33% |
|  |  | E1 | 3083 | 27 | 524 | 62% | 2932 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3028 | 42 | 180 | 54% | 2994 | 38% |
|  |  | P1 | 3015 | 49 | 130 | 47% | 3036 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2880 | 25 | 524 | 57% | 2811 | 30% |
|  |  | P1 | 2962 | 70 | 66 | 50% | 2965 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2565 | 55 | 116 | 51% | 2554 | 20% |
|  |  | E1 | 2464 | 31 | 362 | 57% | 2396 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3011 | 45 | 154 | 50% | 3004 | 40% |
|  |  | E1 | 2992 | 32 | 316 | 46% | 3021 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2912 | 40 | 212 | 49% | 2901 | 31% |
|  |  | E1 | 2936 | 36 | 268 | 51% | 2913 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2508 | 40 | 216 | 48% | 2527 | 21% |
|  |  | E1 | 2483 | 37 | 260 | 50% | 2491 | 19% |